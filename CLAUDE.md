# musiCpp — Guía para Claude Code

## Por qué existe este proyecto

musiCpp nace de una necesidad personal: componer música sin depender del oído entrenado
(distinguir escala y tonalidad) ni de la coordinación de manos sobre un instrumento.
La idea central es **describir la música con texto y matemáticas** y dejar que la
máquina la haga sonar.

El proyecto empezó como tesis de licenciatura (UNAM, Facultad de Ingeniería) sobre la base
del synth de OneLoneCoder (olcNoiseMaker). Fue creciendo en capas hasta la
**Virtual Music Maker Machine (VMMM → VM3)**.

La visión a largo plazo es un **entorno integral de generación de audio** con:
- un motor que sintetiza en tiempo real a partir de modelos matemáticos de instrumentos;
- un lenguaje **artístico** para componer (notas, acordes, melodías);
- un lenguaje **administrativo** que embebe al artístico y aporta lógica, referencias,
  variables y alteración de valores. Debe invocar a los instrumentos de forma parecida a
  como OpenGL invoca los *shaders*;
- un **afinador gráfico (PyTuner)** que replica o refina instrumentos reales a partir de
  muestras .wav.

Debe poder integrarse en otros proyectos: videojuegos, render de video o un reproductor
independiente.

El dueño del proyecto también lo usa para **aprender a trabajar con agentes de IA**.
Explica brevemente lo que haces, sobre todo cuando uses git.

---

## Prioridades (en este orden)

### 1. Reconstruir VM3: el motor de sonido
Es lo fundamental, y debe diseñarse para que sus entradas sean fáciles de extender.
- **Generador de sonido:** osciladores (seno, cuadrada, triangular, sierra, ruido) con
  LFO y envolvente ADSR.
- **Administración en hilos:** un hilo de audio que nunca se bloquea y uno de control
  que agenda las notas.
- **Mezcla en tiempo real:** suma los valores de todas las notas activas de todos los
  instrumentos, muestra por muestra.
- **Carga de modelos de instrumento** desde XML (formato actual en `VM3/VM3/xml_samples/`).
- **Lectura del formato de 3 bytes por nota, TTT (Tone, Time, sTyle):**
  - `Tone`: semitono relativo (0x00 = silencio; La = 0x01, con desplazamiento de octava).
  - `Time`: duración en flags de bits: `RN 0x80` redonda, `BL 0x40` blanca, `NG 0x20` negra,
    `CH 0x10` corchea, `SH 0x08` semicorchea, `FS 0x04` fusa, `SF 0x02` semifusa,
    `QF 0x01` cuartifusa. Los puntillos se expresan sumando flags.
  - `sTyle`: estado o estilo de la nota (p. ej. bit `0x80` = dentro de un acorde).
  - El terminador de una secuencia es `0x7F`.
  - Hay que documentar y estabilizar esta especificación en `docs/ttt-format.md`
    antes de construir sobre ella.
- **Salidas:** reproducción en tiempo real **y** exportación a `.wav`.
- **Multiplataforma:** el código actual depende de `waveOut` (`windows.h`). Hay que aislar
  el backend de audio detrás de una interfaz; candidato: miniaudio, de un solo encabezado.

**Terminado cuando:** un programa de consola carga un instrumento XML, lee una secuencia TTT
y la reproduce o exporta a .wav en Windows y Linux, con pruebas básicas.

### 2. VitalComp: los compiladores de los lenguajes
- Lenguaje artístico: la sintaxis actual está en `VM3/VM3/melodies/cancion.txt`
  (`MELODY`, `GROUP`, `SCRIPT`, `MAIN_SCRIPT`, `PLAY/PAUSE/STOP`, notas como `Do Re MAY(Mi#5)`).
  Existe un borrador alternativo en `VitalComp/protolenguaje.mpp`. Hay que unificar ambos.
- Lenguaje administrativo, tipo shader: **aún no existe**. Hay que diseñarlo.
- El parser actual (`VM3/VM3/VitalComp.hpp`) usa expresiones regulares y es frágil.
  Hay que reemplazarlo.
- **Decisión abierta:** Flex/Bison (hay intentos en `VitalComp/`) o un parser escrito desde
  cero (descenso recursivo). No decidir sin consultar al dueño.
- La salida del compilador es la secuencia TTT que consume VM3.

### 3. PyTuner: el afinador de instrumentos
GUI en Python (Tkinter + matplotlib) en `PyTuner/`. Analiza muestras `.wav` con Fourier y
genera el XML del instrumento, con retroalimentación gráfica y auditiva. No hay que tocarlo
hasta que VM3 esté estable, salvo para mantener compatible el formato XML.

**Fuera de alcance por ahora:** `Redaccion/` (la tesis en LaTeX). No modificar.

---

## Mapa del repositorio

| Ruta | Contenido |
|---|---|
| `VM3/VM3/` | Motor actual (C++, Visual Studio): `main.cpp`, `NoiseMaker.hpp` (audio Windows), `NoiseMachine.hpp` (orquestación), `VirtualInstrument.hpp` (instrumentos y ADSR), `Oscillador.hpp` (osciladores), `VitalComp.hpp` (compilador regex) |
| `VM3/VM3/xml_lib/` | pugixml (dependencia de terceros, no modificar) |
| `VM3/VM3/xml_samples/` | Instrumentos de ejemplo |
| `VM3/VM3/melodies/` | Partituras de ejemplo en el lenguaje artístico |
| `VitalComp/` | Experimentos con Flex/Bison |
| `PyTuner/` | Afinador gráfico en Python |
| `Redaccion/` | Tesis (fuera de alcance) |

---

## Problemas conocidos (hay que verificarlos antes de corregirlos)

- `Oscillador.hpp`: `#define PI 2.0 * std::acos(0.0)` no lleva paréntesis, así que
  `2.0 / PI` se evalúa mal. Debe usarse una constante `constexpr`.
- `VitalComp.hpp → atomize_tone`: los valores de Mi, Fa y Sol parecen estar desplazados
  (Fa = 0x08, Sol = 0x0A, Mi = 0x0C). Desde La = 0x01 se esperaría Mi = 0x08, Fa = 0x09
  y Sol = 0x0B. Hay que confirmarlo con el dueño.
- Hay `new` sin `delete` en varias clases; preferir RAII y `std::vector`.
- `osc::noise` llama a `srand` en cada muestra.
- Los nombres de `regex_commentBlock` y `regex_commentLine` están invertidos.

---

## Convenciones

- **Idioma:** comentarios, documentación y mensajes de commit en español.
- **C++17** o superior, compilable con CMake en Windows (MSVC) y Linux (g++/clang).
- No reescribir todo de golpe: hacer cambios pequeños y verificables, con un commit por
  cambio lógico.
- Escribir código nuevo en carpetas nuevas (p. ej. `engine/`) y conservar el código
  original como referencia hasta reemplazarlo por completo.
- Antes de cambios grandes o de diseño, proponer un plan y esperar aprobación.
- **Git:** trabajar en la rama `revival` o en ramas derivadas. Nunca hacer `push --force`
  ni borrar ramas sin preguntar. Al usar un comando de git, explicar en una línea qué hace.
- No versionar binarios ni archivos de compilación (ver `.gitignore`).
