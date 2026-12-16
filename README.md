# Luigi's Mansion Native — README

**Please give me credit / Por favor, dejadme créditos** — Strillex https://github.com/StrillexC)

---

# English

## What this is

A standalone Android build of Luigi's Mansion (Nintendo 3DS) recompiled natively with Pocket Native, made to help the Pocket Native community adapt this game upstream. Pocket Native's official compatibility list grades Luigi's Mansion as **Starts** ("The opening plays into the mansion. About 20 fps in the R36S sim, with dips") — nobody had reported the game itself as playable. On a Moto G7 Power (Snapdragon 632, Adreno 506, 3 GB RAM, Android 10) it runs **playable at about 60 fps** in the mansion. I note that Pocket Native only supports Android 11 and up, but I modified the project itself to adapt it to my way of working.

The APK contains **no ROM**. Install it, tap Play, and pick your own decrypted dump once. It accepts JPN `00040000001D1800`, USA `00040000001D1900`, and EUR `00040000001D1A00`. EUR is the version tested on the G7; USA/JPN are accepted but untested, and since the recompiled code comes from EUR they may need their own build.

## Everything I tried to fix the bugs

### 1. Coloured bars/stripes stuck on the bottom screen (main visual bug)
- First diagnosis: while a shader compiled in the background, the draw was painted with a generic stand-in program into the bottom-screen texture, leaving coloured bars/dots stuck on the map.
- Tried turning stand-ins off (`stand_ins = false`): the draw was omitted instead. That was not enough.
- Tried a full "exact visuals" profile (synchronous shader compilation, tile copies, GPU clears/arrays, ETC1, exact events, culling, GPU copies all off): the game **stopped starting, black screen** on Adreno 506. Lesson: do not turn many exact switches off at once.
- Went back to the safe profile that ran at 61 fps: `skip_right_eye = false`, `stand_ins = false`, `background_shaders = true`, `precompile_shaders = false`, `generic_shaders = false`, `generic_lighting = false`, plus cheap safe wins (`half_precision = false`, `plain_math = false`, `skip_bottom = false`, `frame_skip = 0`).
- Root cause found with the detailed log: the top screen redraws fully every frame, but the bottom screen (map) only updates partially, so any omitted or badly painted draw stays there forever as stripes.
- Fix: bottom-screen draws are **never omitted**; that shader loads like any other shader, normal — the draw waits for its own program and paints complete. Only the displayed top screen may be omitted.
- My own hypothesis, also applied: the **old shader-binary cache** kept loading the bad programs. The cache was invalidated (`cache/zakuro/gles` → `gles-v2`, old cache deleted once on open, ROM and save untouched) so shaders recompile fresh without re-importing the ROM.

### 2. Shader compilation lag ("Building shaders" while playing)
- Tried precompiling all shaders before starting (116 known setups, up to 232 programs) with a progress bar, first time only, persistent cache afterwards.
- Then: compile only **half** before starting and the other half in the background while playing, so it feels native. Also: compile shaders during the same process where the ROM is imported/translated.
- Added a menu option **Shaders: Native / Recompile** — Native enters without compiling shaders; Recompile compiles them before playing. Default is Native, straight into the game.
- The background half was causing stutter (37 fps): dispatch spent up to 100 ms per frame and 4 compiler threads fought the game for cores; some programs take **6.5 seconds** to compile/link on Adreno 506 (3952-line vertex shader). Fix: background compilation in a **very small memory/priority lane** — 1 job at a time, low priority (nice 19), at most 2 sources in flight, rest proportional to work, driver limited to 1 thread, no `gl.finish()` in background, dispatch capped at **1 ms per frame**, and compiler threads reduced from 4 to 2 on low-end 8-core phones. A shader a draw needs right now always goes first.
- compilation; faster compilation; fixed a false ETA on the progress bar (it was calculated with the full total, not the half being waited for); restored a `precache.txt` list that one build had lost, which had made shaders rebuild inside the game.

### 3. Save data never worked (File 1 "No Data")
- The detailed log showed `savedata: 0 archivos`. Two causes:
  - The save file was **never formatted**: on console the savedata comes pre-created, and Luigi's Mansion does not format it itself; it read "unformatted" as "no save" and never saved. Fix: the engine creates/formats the savedata on first open with the size the title declares (512 KiB). After that the game writes `GC_S00.bin`, `GC_S01.bin`, `GC_S02.bin` (verified on host with the local ROM, and the phone log then showed 4 savedata files).
  - The real path is `data/user/savedata/<TITLEID>`, not `data/savedata`; the log/export/import were looking in the wrong folder and reported 0. Fixed everywhere.
- Added **autosave every 5 seconds**: every savedata write is synced to disk immediately, and a thread copies the savedata to `data/autosave/` every 5 s only if it changed (fsync + atomic swap); on start, if the savedata is empty/missing and an autosave exists, it restores itself. Honest limit: autosave preserves what the game wrote; you still save in-game first (talk to Toad / game menu).
- Removed Save/Load from the quick menu: **Start/Select open the game's own menu** to save there, like the original.

### 4. The "?" manual icon froze the game
- It is an APT app-jump (`0x002A/0x002B`, PrepareToDoAppJump/DoAppJump) to another application. Unimplemented but returning success made the game wait for a wakeup that never comes: frozen. Fix: refuse the jump cleanly; the game takes its "couldn't open" path and keeps running. Confirmed in the phone log (`apt: app jump 0x002B refused`).

### 5. Detailed log ("Copy log")
- Added a **Copy log** button so errors are no longer blind: version, phone/Android/RAM/storage, shader mode, file counts (ROM, code, savedata, shader cache), the real profile and settings in use, the last two game logs, and error/GPU/shader logcat lines. No ROM, save, or key content is copied. Every fix above was deduced from these logs.

## Honest status
- Playable at about 60 fps on the Moto G7 Power, tested by me on the real phone, Adreno 506 picture).
- The bottom-screen stripes fix (never omit bottom draws + invalidate old shader cache) is in code; final confirmation is the phone test.
- Not claiming "first in the world" — just: playable, 60 fps, low-end phone, and these findings, shared so Pocket Native can polish the details upstream.

**Please give me credit / Por favor, dejadme créditos** — Strillex https://github.com/StrillexC

---

# Español

## Qué es esto

Una versión Android independiente de Luigi's Mansion (Nintendo 3DS) recompilada nativamente con Pocket Native, hecha para ayudar a la comunidad de Pocket Native a adaptar este juego en el proyecto oficial. La lista oficial de compatibilidad de Pocket Native califica Luigi's Mansion como **Starts** ("La apertura se juega hasta la mansión. Unos 20 fps en el simulador R36S, con caídas") — nadie había reportado el juego en sí como jugable. En un Moto G7 Power (Snapdragon 632, Adreno 506, 3 GB de RAM, Android 10) corre **jugable a unos 60 fps** en la mansión. re califico que pocket native admite solo Android 11 en adelante, Pero modifique el propio proyecto para que se adapte a mi método de trabajo.

El APK **no contiene ROM**. Instálalo, toca Jugar y elige tu propio volcado descifrado una vez. Acepta JPN `00040000001D1800`, USA `00040000001D1900` y EUR `00040000001D1A00`. EUR es la versión probada en el G7; USA/JPN se aceptan pero no están probadas, y como el código recompilado viene del EUR podrían necesitar su propia compilación.

## Todo lo que intenté para arreglar los bugs

### 1. Barras/rayas de colores pegadas en la pantalla inferior (bug visual principal)
- Primer diagnóstico: mientras un shader compilaba en segundo plano, el dibujo se pintaba con un programa genérico de reemplazo dentro de la textura de la pantalla inferior, dejando barras/puntos de colores pegados en el mapa.
- Probé apagar los reemplazos (`stand_ins = false`): el dibujo se omitía en su lugar. No bastó.
- Probé un perfil completo de "visuales exactos" (compilación de shaders síncrona, copias de tiles, limpiezas/arrays GPU, ETC1, eventos exactos, culling, copias GPU, todo apagado): el juego **dejó de arrancar, pantalla negra** en la Adreno 506. Lección: no apagar muchos interruptores exactos de golpe.
- Volví al perfil seguro que corría a 61 fps: `skip_right_eye = false`, `stand_ins = false`, `background_shaders = true`, `precompile_shaders = false`, `generic_shaders = false`, `generic_lighting = false`, más mejoras baratas y seguras (`half_precision = false`, `plain_math = false`, `skip_bottom = false`, `frame_skip = 0`).
- Causa raíz encontrada con el registro detallado: la pantalla superior se redibuja entera cada frame, pero la inferior (el mapa) solo se actualiza en parte, así que cualquier dibujo omitido o mal pintado se queda ahí para siempre como rayas.
- Arreglo: los dibujos de la pantalla inferior **nunca se omiten**; ese shader se carga como cualquier otro shader, normal — el dibujo espera su propio programa y pinta completo. Solo la pantalla superior mostrada puede omitirse.
- Mi propia hipótesis, también aplicada: la **caché vieja de binarios de shaders** seguía cargando los programas malos. La caché se invalidó (`cache/zakuro/gles` → `gles-v2`, caché vieja borrada una vez al abrir, sin tocar ROM ni partida) para que los shaders recompilen frescos sin re-importar la ROM.

### 2. Lag por compilación de shaders ("Construyendo shaders" mientras juegas)
- Probé precompilar todos los shaders antes de empezar (116 configuraciones conocidas, hasta 232 programas) con barra de progreso, solo la primera vez, caché persistente después.
- Después: compilar solo la **mitad** antes de empezar y la otra mitad en segundo plano mientras juegas, para que se sienta nativo. También: compilar los shaders en el mismo proceso donde la ROM se importa/traduce.
- Añadí una opción de menú **Shaders: Nativo / Recompilar** — Nativo entra sin compilar shaders; Recompilar los compila antes de jugar. Por defecto es Nativo, directo al juego.
- La mitad en segundo plano causaba tirones (37 fps): el reparto gastaba hasta 100 ms por frame y 4 hilos compiladores peleaban con el juego por los núcleos; algunos programas tardan **6,5 segundos** en compilar/enlazar en la Adreno 506 (shader de vértices de 3952 líneas). Arreglo: compilación en segundo plano en un **carril de memoria/prioridad muy pequeño** — 1 solo trabajo a la vez, prioridad baja (nice 19), máximo 2 fuentes en vuelo, descanso proporcional al trabajo, driver limitado a 1 hilo, sin `gl.finish()` en fondo, reparto limitado a **1 ms por frame**, e hilos compiladores reducidos de 4 a 2 en teléfonos gama baja de 8 núcleos. Un shader que un dibujo necesita ya siempre pasa primero.
- compilación; compilación más rápida; corregí una estimación falsa de tiempo en la barra (se calculaba con el total completo, no con la mitad que se espera); restauré una lista `precache.txt` que una versión había perdido, lo que hacía que los shaders se reconstruyeran dentro del juego.

### 3. El guardado nunca funcionaba (File 1 "No Data")
- El registro detallado mostraba `savedata: 0 archivos`. Dos causas:
  - El archivo de guardado **nunca se formateaba**: en consola el savedata ya viene creado, y Luigi's Mansion no lo formatea él mismo; leía "sin formatear" como "sin guardado" y nunca guardaba. Arreglo: el motor crea/formatea el savedata al primer abrir con el tamaño que declara el título (512 KiB). Después el juego escribe `GC_S00.bin`, `GC_S01.bin`, `GC_S02.bin` (verificado en host con la ROM local, y el registro del teléfono luego mostró 4 archivos de savedata).
  - La ruta real es `data/user/savedata/<TITLEID>`, no `data/savedata`; el registro/exportar/importar miraban la carpeta equivocada y reportaban 0. Corregido en todas partes.
- Añadí **autoguardado cada 5 segundos**: cada escritura del savedata se sincroniza a disco al instante, y un hilo copia el savedata a `data/autosave/` cada 5 s solo si cambió (fsync + cambio atómico); al arrancar, si el savedata está vacío o falta y hay autoguardado, se restaura solo. Límite honesto: el autoguardado preserva lo que el juego escribió; primero guardas en el juego (hablar con Toad / menú del juego).
- Quité Guardar/Cargar del menú rápido: **Start/Select abren el menú del propio juego** para guardar ahí, como el original.

### 4. El icono "?" del manual congelaba el juego
- Es un salto APT a otra aplicación (`0x002A/0x002B`, PrepareToDoAppJump/DoAppJump). Sin implementar pero respondiendo éxito hacía que el juego esperara un despertar que nunca llega: congelado. Arreglo: rechazar el salto limpiamente; el juego toma su ruta de "no se pudo abrir" y sigue corriendo. Confirmado en el registro del teléfono (`apt: app jump 0x002B refused`).

### 5. Registro detallado ("Copiar registro")
- Añadí un botón **Copiar registro** para que los errores ya no sean a ciegas: versión, teléfono/Android/RAM/almacenamiento, modo de shaders, conteos de archivos (ROM, código, savedata, caché de shaders), el perfil y ajustes reales en uso, los dos últimos registros del juego, y líneas de logcat de errores/GPU/shaders. No se copia contenido de ROM, partida ni claves. Cada arreglo de arriba se dedujo de estos registros.

## Estado honesto
- Jugable a unos 60 fps en el Moto G7 Power, probado por mí en el teléfono real, imagen de la Adreno 506).
- El arreglo de las rayas de la pantalla inferior (nunca omitir dibujos inferiores + invalidar la caché vieja de shaders) está en código; la confirmación final es la prueba en el teléfono.
- No afirmo "primeros del mundo" — solo: jugable, 60 fps, teléfono gama baja, y estos descubrimientos, compartidos para que Pocket Native pula los detalles en el proyecto oficial.

**Please give me credit / Por favor, dejadme créditos** — Strillex https://github.com/StrillexC
