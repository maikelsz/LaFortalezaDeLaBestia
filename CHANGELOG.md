# Changelog — La Fortaleza (versión web)

**Última actualización:** 10 de diciembre de 2026 (modo de efectos ligero en tabletas y ajuste final del menú inicial de `I_41`: sin filtros SVG ni animaciones SMIL de fondo, panel de inicio de 422 px y el ojo de la Bestia despejado; playthrough de 139 comandos y 29/29 hitos en cada modo).

Este documento recoge el registro de cambios del proyecto, ordenado de la entrada más reciente a la más antigua. La primera parte reproduce la sección «10. Registro de iteraciones posteriores a este reporte» del antiguo `DOCwork/REPORTE CONTINUACION.md` (iteraciones I_3–I_12). A partir de ahora, **todos los cambios nuevos se anotan aquí**; el informe de continuidad conserva solo el estado, el checklist y las decisiones vigentes.

---

El informe de continuidad se escribió al final de la fase 1. Las iteraciones siguientes (I_3–I_12) introdujeron cambios que **no estaban reflejados** en sus versiones anteriores. Este registro conserva el hilo; las secciones §3.4, §3.5, §3.7, §5.2, §6 y §9 del informe ya están sincronizadas con ellos:

### 69 modo de efectos ligero y ajuste final del inicio (10/12/2026)

**Alcance.**
- `I_41` añade un **modo de efectos ligero** para tabletas y móviles: conserva todas las formas, los objetos, las puertas y la mecánica, pero retira del fondo y del primer plano los filtros SVG, las animaciones SMIL y las capas de grano que solo existían por el filtro. Es la causa de que algunas GPU modestas dejen la escena en blanco o tarden segundos en pintarla.
- La detección es automática. Cualquier UA móvil o de tableta (`Android`, `iPad`, `iPhone`, `iPod`, `Mobile`, `Tablet`) entra en ligero, incluido el iPad en modo escritorio (`MacIntel` con más de un punto táctil). En equipos táctiles genéricos se usa la memoria (`deviceMemory <= 4`) o los núcleos (`<= 4`). `?fx=lite` y `?fx=full` fuerzan el modo; `?fx=full` permite recuperar todos los efectos en un equipo capaz.
- La pantalla inicial se remata: el lema «En las entrañas de la Bestia» pasa debajo del título y desaparecen la tagline y la pista de teclado. El panel baja a **422 px** en escritorio (1440×1000) y **392 px** en móvil (390×844); el ojo de la Bestia queda despejado. No cambian las seis opciones, su orden, la navegación por teclado, el diálogo de modo, la carga, el sonido ni ninguna mecánica.

**Implementación.**
- `FX_LITE` se calcula una sola vez al cargar, antes del primer render, y queda visible en `window.FX_LITE` y en `document.documentElement.dataset.fx` (`lite`/`full`).
- `renderSVG()` envuelve el fondo y el primer plano en `.room-bg` y `.room-fg`, y llama a `simplifyRoomFx()` solo en ligero: elimina `[filter]`, suprime las capas que solo vivían del filtro, retira `animate`/`animateTransform`/`animateMotion` y limpia `mix-blend-mode`. Los objetos interactivos, las puertas y el cuerpo de la sala no se tocan.
- El CSS `.room-svg.fx-lite` desactiva además el fundido de entrada y las animaciones de niebla, hojas y brillo de linterna que no dependen de SMIL.
- Inicio: el lema se mueve bajo el título, se retiran `.start__tagline` y `.start__hint` y se ajustan el padding y las alturas del panel. Los metadatos de las opciones siguen en el DOM para lectores de pantalla y para el estado dinámico.
- `test_start41.js` sube a **69/0** con el nuevo orden título–lema–menú y el panel compacto. `test_fx41.js` (**23/0**) barre las 50 salas en ambos modos y comprueba paridad de objetos y puertas, cero filtros y animaciones en ligero, referencias rotas idénticas, consola limpia y nueve casos de detección.

**Medidas.**
- Archivo: **2 025 890 → 2 027 659 bytes** (+1 769). SHA-256 `F2A69BC7766A2F5E76A4A841D0EBB877521E6B906D45B104486E612428162802`. `I_40` conserva 2 002 229 bytes y `EBFCBA38A88BA4772A4BF1ECD138A16163714F0064C0CE4BC84FE41DE4A0F6D4`.
- Barrido de las 50 salas en los dos modos: 27 salas con filtros en `full` y **0** en `lite`; **78 460 → 76 555 nodos** (−2,4 %); mismos objetos, puertas y referencias rotas; 0 errores de consola y 0 `NaN`/`undefined`.
- Emulador headless a 6× CPU (800×1280, DPR 2): la captura media baja de **2 036,9 a 1 320,3 ms** (−35,2 %); sala 1 de 4 484 a 1 609 ms (−64,1 %), sala 14 de 1 903 a 1 325 ms (−30,4 %) y sala 19 de 2 231 a 1 540 ms (−31,0 %). El coste de `simplifyRoomFx()` es de unos +31 ms en el peor caso a 6×; sin throttling el render medio queda en 44,7 frente a 48,1 ms. La comparación visual de 7 salas da luminancia y desviación casi idénticas, diferencia media por píxel de 0,0–1,4/255 y ningún fondo en blanco.
- Regresión: playthrough **139 comandos y 29/29 hitos en cada modo**, 0 fallos ni regresiones; diálogo **66/0**; saves **67/0**; inicio **69/0**; FX **23/0**; libro **10/0**, ergonomía **57/0**, cadenas **20/0**, símbolos **28/0**, sonido **59/0**, rastros **68/0**, guía **35/0**; barrido dinámico **577/0**; render 50×3 con **0 errores** y los 9 avisos aceptados; smokes **9/0** y **8/0**; 0 errores de consola.

**Documentación y entrega.**
- `README.md`, `DOCwork/MODOS_PRESENTACION_I_41.md` §13 y `DOCwork/REPORTE CONTINUACION.md` recogen el modo ligero y el ajuste final del inicio.
- `Fortaleza_I.html` se actualiza byte a byte desde `I_41`; `I_40` e `I_39` se conservan intactas.

**Siguiente:** modo CRT/mono opcional o estadísticas de partida, sin tocar la aventura.

### 68 menú inicial compacto (10/12/2026)

**Alcance.**
- La pantalla inicial de `I_41` muestra solo el texto principal de sus seis opciones. Los subtextos —descripción de la opción, metadatos del guardado, modo actual y estado del sonido— dejan de ocupar altura.
- El panel baja de **578 a 481 px** en escritorio (1440×1000) y de **557 a 441 px** en móvil (390×844); cada opción pasa de 57 a 40–41 px. El ojo de la Bestia queda visible por encima del panel en ambos tamaños.
- No cambian las opciones, su orden, la navegación por teclado, el diálogo de modo, la carga de partidas, el sonido ni ninguna mecánica.

**Implementación.**
- `.start-option__meta` se oculta con el patrón de texto solo para lectores de pantalla (posición absoluta, 1×1, `clip` y `clip-path`), sin retirarlo del DOM.
- `refreshStartScreen()` y `updateViewControls()` siguen actualizando los metadatos de carga, modo y sonido; el nombre accesible de cada botón conserva esa información. No se toca el HTML ni la lógica de las opciones.
- `test_start41.js` añade una comprobación de opciones compactas y subtextos invisibles, y pasa a **62/0**.

**Verificación.**
- `test_start41.js` **62/0**; `test_views41_dialog.js` **66/0**; `test_views41_saves.js` **67/0**, sin errores de consola; playthrough **139 comandos y 29/29 hitos en cada modo**, 0 fallos, 0 regresiones y victoria; smokes de `I_41` **9/0** y de la copia jugable **8/0**; `node --check` limpio.
- Medido a 1440×1000 y 390×844 sin desbordamiento horizontal; capturas de ambos tamaños con el ojo despejado.
- Archivo: **2 025 800 → 2 025 890 bytes** (+90). SHA-256 `8B7220DED1690D2766B5384D7BB3397303A2159D2E47730566E670E5FD90DF6F`. `I_40` conserva **2 002 229 bytes** y `EBFCBA38A88BA4772A4BF1ECD138A16163714F0064C0CE4BC84FE41DE4A0F6D4`.

**Documentación y entrega.**
- `README.md`, `DOCwork/MODOS_PRESENTACION_I_41.md` §12 y `DOCwork/REPORTE CONTINUACION.md` §5.18 recogen el menú compacto.
- `Fortaleza_I.html` se actualiza byte a byte desde `I_41`; `I_40` e `I_39` se conservan intactas.

**Siguiente:** modo CRT/mono opcional o estadísticas de partida, sin tocar la aventura.

### 67 tres modos de presentación conmutables (9/12/2026)

**Alcance.**
- `Fortaleza_I_41.html` parte de `I_40` y añade tres formas de ver la misma partida: **Clásico** (solo texto), **Gráfico** (escena protagonista, texto a demanda) y **Mixto** (idéntico a `I_40`). No cambian salas, puertas, SVG, parser, sonido, rastros, guardado, textos, guía ni mecánicas.
- **Clásico:** una columna de lectura centrada, sin escena ni panel de pertenencias. El registro ocupa el alto disponible, la barra de comandos queda abajo y el peso se muestra en la barra de estado; `inventario` y `pesar` siguen funcionando por comando.
- **Gráfico:** la escena manda. La descripción de la sala y los chips de acciones quedan en franjas estáticas debajo del SVG; el panel inferior contiene solo la cinta de última respuesta y el campo de comando, siempre visibles. No hay consola desplegable, contador de no leídos ni botón «Ver completo». Las pertenencias ocupan una columna fija a la derecha, siempre visible (estante horizontal en móvil), sin cajón ni botón de bolsa.
- **Mixto:** conserva la rejilla de tres columnas, la geometría y los estilos de `I_40`; los controles gráficos y el peso de la barra de estado quedan ocultos.
- La presentación es una **preferencia global** (`localStorage`, clave `fortaleza_view`), como el sonido; no forma parte del save. Un valor inválido cae en `mixed`.
- Se añade una opción en el inicio («Modo de presentación»), un botón `▦` en la barra superior y el atajo `F3`. Los tres abren un diálogo con tres tarjetas, cambio en caliente y foco devuelto al cerrarse. `Esc` y «Cancelar» cierran sin aplicar.
- **Revisión de layout:** la primera versión del modo gráfico conservaba una consola inferior plegable. Se retiró tras la revisión: las acciones pasaron a una franja estática bajo la escena y debajo solo quedan la cinta y el campo de comando. También se retiraron el contador de no leídos, el botón de registro y el botón «Ver completo». En una segunda revisión, el cajón de pertenencias se sustituyó por una columna fija siempre visible (estante horizontal en móvil).

**Implementación.**
- El modo se aplica con `data-view` en `<html>`. Las reglas nuevas están encapsuladas bajo `html[data-view="text"]` y `html[data-view="graphic"]`; en `mixed` no se altera la vista existente.
- Se reutilizan `#room-viewport`, `#log`, `#cmdbar`, `#inventory-panel`, `#quick-actions` y `#guide-panel`; no se duplica DOM ni se mueve el formulario de comandos.
- `log()` sigue siendo el único punto de entrada de mensajes. Además del registro, alimenta la cinta y la región viva `#view-live`; en gráfico `#log` queda oculto y `aria-live="off"`, la cinta trunca a ~300 caracteres y `#view-live` anuncia el texto completo (máx. 1 200).
- En gráfico el panel de registro usa dos filas: escena flexible arriba y panel `auto` abajo. `#quick-actions` y `.room-desc` son franjas estáticas dentro del panel de sala; `#log` y `.log-dock__head` se ocultan, y `#btn-logdock` no se muestra.
- `renderSVG()` se neutraliza en modo texto, incluida la ruta de victoria, y `showRoom()` limpia el viewport. Al volver a mixto o gráfico se renderiza de nuevo si hace falta.
- Un script inline en `<head>` aplica el modo guardado antes del CSS para evitar el destello de la vista equivocada.
- En gráfico `#inventory-panel` ocupa la segunda columna del tablero y ambas filas, siempre visible y sin `inert`/`aria-hidden`; `#btn-bag` y `#bag-close` se ocultan y `setBagOpen()` solo garantiza que el panel siga visible. En ≤1000 px la columna baja a 168 px; en ≤700 px pasa a un estante horizontal de ítems de 62 px entre la escena y la franja inferior.
- `prefers-reduced-motion` elimina las transiciones del panel inferior y las tarjetas; el diseño se adapta a 390 px sin desbordamiento horizontal.

**Medidas y verificación.**
- Archivo: **2 002 229 → 2 025 800 bytes** (+23 571). SHA-256 `9B4D3DBB3BB47A83AFE944B1330CCEDDB0E6C837157DE1F7B58F20A05F6A8438`. `I_40` conserva `EBFCBA38A88BA4772A4BF1ECD138A16163714F0064C0CE4BC84FE41DE4A0F6D4`.
- `test_views41_playthrough.js`: **139 comandos y 29/29 hitos en cada uno de los tres modos**, 0 fallos, 0 regresiones, 0 errores de consola y victoria en los tres. En gráfico comprueba que las acciones van bajo la escena, la consola no se abre, el campo conserva altura y las pertenencias siguen visibles junto a la escena tras `setBagOpen()`.
- `test_views41_dialog.js` **66/0**: inicio, `F3`, foco, `Esc`, persistencia, cambio en caliente, layout gráfico sin consola, pertenencias permanentes, guía, movimiento reducido y móvil.
- `test_views41_saves.js` **67/0**: saves reales de `I_40` cargan en los tres modos, estado profundo idéntico, roundtrip `I_41`→`I_40` y geometría mixta idéntica a `I_40` a 1440×1000.
- `test_start41.js` **61/0**: seis opciones de inicio, navegación, lector, guardado, mirada, movimiento reducido y móvil.
- Suites adaptadas a `I_41`: libro **10/0**, ergonomía **57/0**, cadenas **20/0**, símbolos **28/0**, sonido **59/0**, rastros **68/0**, guía **35/0**; barrido dinámico **577/0**; render 50×3 con **0 errores** y los 9 avisos estructurales aceptados; smoke de `I_41` **9/0** y de la copia jugable **8/0**; `node --check` limpio en los dos bloques `<script>`.

**Documentación y entrega.**
- `Fortaleza_I.html` se actualiza como copia jugable byte a byte; `I_40` queda congelada como 1.0 oficial e `I_39` se conserva.
- `DOCwork/MODOS_PRESENTACION_I_41.md` recoge diseño, implementación y verificación; `REPORTE CONTINUACION.md` añade §5.18; `README.md` y `TOOLS/room_viewer.html` apuntan a `I_41`.

**Siguiente:** modo CRT/mono opcional o estadísticas de partida, sin tocar la aventura.

### 66 ofuscación de la guía asistida (9/12/2026)

**Alcance.**
- `Fortaleza_I_40.html` parte de `I_39` y oculta en el fuente los textos de la guía: fases, títulos, lugares, notas, pistas y comandos de solución de los 29 hitos, además del mensaje de victoria, los avisos dinámicos y los comandos de armas que se generan fuera de `GUIDE_STEPS`. No cambian salas, puertas, SVG, parser, sonido, rastros, guardado, mecánicas ni la lógica de progreso.
- Se reutiliza el esquema de `I_37`: una tabla `GUIDE_ENCODED` con cada byte desplazado +20, `decodeKeyLine()` como operación inversa y `GT(n)` con caché e índice 1-based. Las contraseñas siguen entrando por `KT(n)`; la tabla solo guarda los fragmentos estáticos, de modo que no se duplican secretos en claro.
- El generador lexa el bloque `GUIDE_STEPS`, separa las plantillas con `${KT(...)}` y sustituye cada texto por `GT(n)`. La tabla final tiene **289 valores únicos** y 8 711 caracteres decodificados.
- Como la codificación de `I_37` solo cubre Latin-1, las 33 flechas `→` de las pistas se sustituyen por `->`; el resto de caracteres se conserva. Es un cambio tipográfico menor, sin efecto en la mecánica.
- La guía sigue siendo ofuscación reversible, no seguridad: al ejecutarse, los textos se decodifican en memoria y quedan visibles en el DOM y en DevTools. `localStorage` continúa guardando solo apertura, pistas, soluciones y progreso, nunca los textos.

**Medidas y verificación.**
- Archivo: **1 973 915 → 2 002 229 bytes** (+28 314). SHA-256 `EBFCBA38A88BA4772A4BF1ECD138A16163714F0064C0CE4BC84FE41DE4A0F6D4`.
- `test_guide40_source.js` **16/0**: tabla presente y solo con escapes `\xNN`, 289 entradas decodificadas, títulos/fases/pistas/comandos conservados, ausencia de spoilers en claro, sin `→` en los textos y consola limpia.
- `test_guide40_fidelity.js` **30/0**: compara los 29 hitos de `I_39` y `I_40` (id, fase, título, lugar, nota, pistas y comandos estáticos) y solo encuentra la sustitución prevista de `→` por `->`.
- `test_guide40.js` **35/0** (misma cobertura que `I_39`: apertura, foco, `aria-*`, progreso real, persistencia, solución dinámica, `Esc`, movimiento reducido y consola); `test_guide40_playthrough.js` **139/0 comandos, 29/29 hitos, 0 regresiones** y modal de victoria.
- Regresión: cadenas **20/0**; smoke **8/8**; `verify_strings` **30/0**; victoria **139/0**; escenarios **81/0** (11 muertes, 7 bloqueos); barrido dinámico **577/0**; símbolos **28/0**; sonido **59/0**; rastros **68/0**; ergonomía **57/0**; inicio **61/0**; render 50×3 con **0 errores** y los 9 avisos aceptados; `node --check` limpio.
- Capturas: `review_i40_guide_closed.png`, `review_i40_guide_open.png`, `review_i40_guide_solution.png` y `review_i40_guide_mobile.png`.

**Documentación y entrega.**
- `Fortaleza_I.html` se actualiza como copia jugable byte a byte; `I_39` queda como copia anterior comprometida.
- `DOCwork/OFUSCACION_GUIA_I_40.md` recoge el esquema, la tabla y la verificación; `REPORTE CONTINUACION.md` añade §5.17; `README.md` y `TOOLS/room_viewer.html` apuntan a `I_40`.

**Siguiente:** modo CRT/mono opcional o estadísticas de partida, sin tocar la aventura.

### 65 modo asistido con guía lateral (9/12/2026)

**Alcance.**
- `Fortaleza_I_39.html` parte de `I_38` y añade un modo asistido **opcional y oculto por defecto**: botón 🧭 en la barra superior y panel lateral no modal con el hito actual, progreso, pistas graduales y solución paso a paso. No cambian salas, puertas, SVG, parser, sonido, rastros, guardado, textos ni mecánicas.
- La guía agrupa la victoria documentada de 139 pasos en **29 hitos y 6 fases**. Los predicados se evalúan sobre `G`/`R`: inventario, salas visitadas, NPC contentos, puertas abiertas y centros destruidos. El progreso se actualiza solo, sin ejecutar comandos.
- Los comandos de solución solo se copian en `#cmd-input` y se enfocan; el jugador debe pulsar `Enter`. Al prepararlos se limpia cualquier verbo armado. Las contraseñas usan `KT(n)`, sin nuevos secretos en claro.

**Interfaz y accesibilidad.**
- Panel `#guide-panel` dentro de `.app`, `role="complementary"` con `aria-labelledby`; botón con `aria-controls`, `aria-expanded` y `aria-label` dinámico. Cerrado queda `inert` y `aria-hidden`; abierto lleva el foco al cierre. `Esc` cierra si el foco está dentro del panel y respeta el desarmado previo cuando hay un verbo armado.
- Barra de progreso `role="progressbar"` con `aria-valuenow`, región viva para el paso y aviso de que nada se ejecuta solo. En escritorio mide `min(392px, 100vw)` entre las barras superior y de estado; en ≤700 px ocupa el ancho útil. Respeta `prefers-reduced-motion`.
- Estado en `localStorage` (`fortaleza_guide`): apertura, pistas reveladas, soluciones desplegadas y el mayor hito alcanzado. `newGame()` reinicia el progreso; cargar una partida lo conserva. Las listas de comandos dinámicas se refrescan al cambiar el inventario aunque el hito no cambie.

**Medidas y verificación.**
- Archivo: **1 936 545 → 1 973 915 bytes** (+37 370). SHA-256 `26C389F8B72B6A5875F27DAAD19B7F223EBFB485C97A2FAFA2BFAEB9271DA8DD`.
- `test_guide39.js` **35/0** (apertura/cierre, foco, `aria-*`, progreso real, persistencia, solución dinámica, `Esc`, movimiento reducido y consola limpia); `test_guide39_playthrough.js` recorre **139/0 comandos, 29/29 hitos, 0 regresiones** y termina con «Guía completada» y el modal de victoria.
- Regresión: cadenas **20/0**; smoke **8/8**; `verify_strings` **30/0**; victoria **139/0**; escenarios **81/0** (11 muertes, 7 bloqueos); barrido dinámico **577/0**; símbolos **28/0**; sonido **59/0**; rastros **68/0**; ergonomía **57/0**; inicio **61/0**; render 50×3 con **0 errores** y los 9 avisos aceptados; `node --check` limpio.
- Capturas: `review_i39_guide_closed.png`, `review_i39_guide_open.png`, `review_i39_guide_solution.png` y `review_i39_guide_mobile.png`.

**Documentación y entrega.**
- `Fortaleza_I.html` se actualiza como copia jugable byte a byte; `I_38` queda como copia anterior comprometida.
- `DOCwork/GUIA_ASISTIDA_I_39.md` recoge diseño, hitos y verificación; `REPORTE CONTINUACION.md` añade §5.16; `README.md` y `TOOLS/room_viewer.html` apuntan a `I_39`.

**Siguiente:** ofuscar el contenido de la guía con el esquema de `I_37` (`I_40`), para evitar spoilers al leer el fuente sin duplicar contraseñas.

### 64 clic seguro del libro de la Biblioteca (9/12/2026)

**Alcance.**
- `Fortaleza_I_38.html` parte de `I_37` y evita que un clic accidental en el libro del atril de la Biblioteca (sala 6) precipite el viaje al Jardín (sala 13), sin cambiar salas, puertas, SVG, parser, sonido, rastros, guardado, textos ni mecánicas.
- Clic sin verbo armado o con `mirar` armado: ejecuta `mirar Libro` y muestra «Es un libro normal.»; la sala no cambia.
- Clic con `ir` armado: el libro se resalta como puerta y ejecuta `ir Libro`, que conduce al Jardín. El comando escrito `ir libro` sigue funcionando.
- Las demás puertas conservan el clic directo. El pozo de la sala 24 ya usaba este mismo criterio.

**Implementación.**
- En el listener de `#room-viewport`, el caso especial `obj.id === 'pozo'` pasa a `obj.id === 'pozo' || obj.id === 'libro'`; la rama de `ARMED` se evalúa antes y permite entrar con `ir`.
- `armCompatibility()` ya trataba el libro como puerta para `ir`, por lo que el resaltado y el anillo no necesitan cambios.
- Dos líneas de condición y un comentario; el resto del archivo es idéntico a `I_37`.

**Medidas y verificación.**
- Archivo: **1 936 419 → 1 936 545 bytes** (+126). SHA-256 `BBD53A019C2D39A7D072A9E87CD35B903B089C6FFF84C77E20165BBD906B335B`.
- `test_book38.js` **10/0**: examen sin verbo, no viaje, resaltado con `ir`, cruce a la 13, puerta normal intacta, `mirar` armado sin viaje y consola limpia.
- Regresión: cadenas **20/0**; smoke **8/8**; `verify_strings` **30/0**; victoria **139/0**; escenarios **81/0** (11 muertes, 7 bloqueos); barrido **577/0**; símbolos **28/0**; sonido **59/0**; rastros **68/0**; ergonomía **57/0**; inicio **61/0**; render 50×3 con **0 errores** y los 9 avisos aceptados; `node --check` limpio.
- Capturas: `review_i38_book_look.png`, `review_i38_book_ir.png` y `review_i38_book_crossed.png`.

**Documentación y entrega.**
- `Fortaleza_I.html` se actualiza como copia jugable byte a byte; `I_37` queda como copia anterior comprometida.
- `DOCwork/CLIC_LIBRO_I_38.md` recoge comportamiento, implementación y verificación; `REPORTE CONTINUACION.md` añade §5.15; `README.md` y `TOOLS/room_viewer.html` apuntan a `I_38`.

**Siguiente:** modo asistido con guía lateral.

### 63 ofuscación de cadenas sensibles (9/12/2026)

**Alcance.**
- `Fortaleza_I_37.html` parte de `I_36` y oculta en el fuente las contraseñas de puertas, respuestas de acertijos, confesiones de guardianes, pistas de NPC, talismanes y herramientas de rotura, sin cambiar salas, puertas, SVG, parser, sonido, rastros, guardado, textos ni mecánicas.
- Se replica el esquema de `FORT1.PAS`: una tabla `KEY_ENCODED` con cada byte desplazado +20, `decodeKeyLine()` con la operación inversa `(b + 236) & 0xff` y `KT(n)` con caché y índices 1-based. Los valores se decodifican al construir `ROOMS`.
- El generador analiza el bloque completo de `ROOMS` —incluidas las salas 31–48 creadas por el bucle del Laberinto y las salas 49–50— y sustituye **83 argumentos** con **69 valores únicos**: 9 claves, 4 respuestas, 8 confesiones, 8 armas letales, 14 regalos, 14 pistas, 7 herramientas de rotura, 8 talismanes y 11 textos posteriores al cruce.
- Los nombres y descripciones de interfaz que no revelan soluciones siguen visibles. La ofuscación es reversible y no pretende ser seguridad; el guardado y la exportación JSON siguen conteniendo el estado ya decodificado.

**Incidente y corrección.**
- La primera pasada cortaba el bloque en `const LAB`, por lo que la respuesta «Seis» de la Puerta de hierro de la sala 50 seguía en claro. Se amplió el límite a `const TOTAL_ROOMS`, se regeneró la tabla (67 → 69 valores; 81 → 83 sustituciones) y se añadió la comprobación de `ph50` a `test_strings37.js`.
- Las únicas apariciones restantes de palabras como `Seis`, `Luz` o `treinta y nueve` son coincidencias en comentarios, identificadores o títulos de películas, nunca valores de juego.

**Medidas.**
- Archivo: **1 928 174 → 1 936 419 bytes** (+8 245). Tabla codificada: **10 105 bytes**, 69 entradas.
- La comprobación de decodificación da **69/69** valores idénticos a los literales de `I_36`.

**Verificación.**
- `test_strings37.js` **20/0**; smoke **8/8**; victoria **139/0**; escenarios **81/0** (11 muertes, 7 bloqueos); barrido dinámico **577/0**; símbolos **28/0** (la animación se repitió sola); sonido **59/0**; rastros **68/0**; ergonomía **57/0**; inicio **61/0**; render 50×3 con **0 errores** y los 9 avisos aceptados; `node --check` limpio.
- Captura de control: `review_i37_biblioteca.png` (sin cambios visuales; el texto se decodifica en tiempo de ejecución).

**Documentación y entrega.**
- `Fortaleza_I.html` se actualiza como copia jugable byte a byte (SHA-256 `EF5EAC707D2AD8947E5D3541F605FC95DF6CD6DA7C521199F104C90343C7EF9A`); `I_36` queda como copia anterior comprometida.
- `DOCwork/OCULTACION_CADENAS_I_37.md` recoge diseño, cobertura, límites y verificación; `CADENAS_SECRETAS.md` añade la nota de ofuscación; `REPORTE CONTINUACION.md` añade §5.14; `README.md` y `TOOLS/room_viewer.html` apuntan a `I_37`.

**Siguiente:** clic del libro de la Biblioteca (`I_38`) y modo asistido con guía lateral.

### 62 catálogo de sprites como `<symbol>` (9/12/2026)

**Alcance.**
- `Fortaleza_I_36.html` parte de `I_35` y migra los **75 sprites** a un catálogo único de `<symbol>` reutilizables, sin cambiar salas, puertas, fondos, posiciones, parser, sonido, rastros, guardado ni mecánicas.
- `initSpriteSymbols()` se ejecuta antes del arranque, construye `#sprite-defs` con 75 símbolos `sp-<clave>` (`overflow="visible"`, `aria-hidden`, sin `display:none`) y sustituye cada entrada de `SPRITES` por un `<use class="sprite-use" data-sprite="…" href="#sp-…"/>`.
- `SPRITE_RAW_BY_FN` conserva el markup original para `spriteBBox()` y para los iconos inline del inventario; `getSprite()` y los renderizadores de puertas no cambian.
- Los **110 SMIL de 29 sprites** quedan una sola vez en el catálogo. `prefers-reduced-motion` mantiene el comportamiento de `I_35`.

**Medidas.**
- 50 salas: **81 546 → 78 360 nodos** (−3 186, −3,9 %); markup SVG **8 397 314 → 8 071 130 caracteres** (−326 184, −3,9 %). Mayor ahorro en la sala 28 (−369 nodos, −39 482 caracteres). Archivo: **1 925 947 → 1 928 174 bytes** (+2 227 por el catálogo).
- La ganancia es modesta porque los fondos dominan el DOM; el valor principal es la definición canónica, la ausencia de IDs/animaciones duplicadas y la base para futuros sprites.

**Fidelidad y verificación.**
- Comparación directa de los 75 sprites inline frente a `<use>` a `t = 0` y `t = 2,345 s`: **75/75 equivalentes**; solo hay diferencias de antialiasing. En los 29 animados, el movimiento coincide con desviaciones inferiores al 0,2 %.
- `test_symbols36.js` **28/0**; `test_start36.js` **61/0**; smoke **8/8**; victoria **139/0**; escenarios **81/0** (11 muertes, 7 bloqueos); cadenas **30/0**; barrido **577/0**; render 50×3 con **0 errores** y los 9 avisos aceptados; sonido **59/0**; rastros **68/0**; ergonomía **57/0**; `node --check` limpio.
- Capturas de revisión: `review_i36_exterior.png`, `review_i36_biblioteca.png`, `review_i36_corazon.png` y `review_i36_cueva.png`.

**Documentación y entrega.**
- `Fortaleza_I.html` se actualiza como copia jugable byte a byte (SHA-256 `12F18C249BF8277A00DE76BEC8AAACDE1A76EE21C3A7CD87559F398A6B2FDE2E`); `I_35` queda como copia anterior comprometida.
- `DOCwork/SPRITES_SIMBOLOS_I_36.md` recoge diseño y verificación; `REPORTE CONTINUACION.md` añade §5.13; `README.md` y `TOOLS/room_viewer.html` apuntan a `I_36`.

**Siguiente:** modo CRT/mono y modo asistido.

### 61 pantalla inicial, ojo interactivo y lectura continua (8/12/2026)

**Alcance.**
- `Fortaleza_I_35.html` parte de `I_34` y añade una pantalla inicial anterior a la introducción, sin cambiar salas, puertas, SVG de habitaciones, parser, sonido, rastros ni mecánicas.
- **Menú inicial**: Nueva partida, Cargar partida, Introducción, Consejos y Sonido, con foco inicial en Nueva partida, navegación ↑/↓/Inicio/Fin y Enter. La interfaz del juego queda `inert` y `aria-hidden` mientras la pantalla está visible.
- **Cargar partida**: muestra sala, fecha y número de salas visitadas; se deshabilita si no hay guardado y distingue un guardado ilegible. Cargar restaura el estado y omite la introducción.
- **Nueva partida**: abre la introducción sobre la pantalla inicial, que permanece inerte detrás; al cerrarla se oculta el menú, arranca la partida y el foco pasa a la caja de comandos.
- **Fondo**: SVG inline original de 1600 × 1000 con el ojo de la Bestia, anillos y runas, constelaciones, torres con ventanas encendidas y estandartes, brasas y grano. Sin guardianes encapuchados ni figuras humanas.
- **Ojo vivo**: pupila con mirada al puntero (±46/±25 unidades SVG, interpolación independiente de la frecuencia), deriva suave tras 2,6 s de reposo y parpadeo cada 3,25–9,25 s (25 % más de intervalo), con un 20 % de doble parpadeo. `prefers-reduced-motion` detiene mirada, parpadeo y animaciones.
- **Lector continuo**: Introducción y Consejos eliminan `READER_PER_PAGE`, la barra Anterior/Siguiente y las funciones de paginación. Todo el texto se muestra en un panel con scroll de `min(64vh, 640px)`, con barra oscura, Esc para cerrar y retorno de foco.
- **Rótulo de sala**: el nombre de la sala en la primera visita pasa de 1,5 s a **3 s** (retirada a 3,2 s), el doble de duración.
- **Interfaz**: se retira el texto «La Fortaleza · versión web…» del pie del menú. A partir de 620 px se ocultan ubicación y contador de visitas y las herramientas pasan a scroll horizontal; el viewport real de 390 px deja de desbordarse a 520 px.

**Fidelidad y UX.**
- Se conservan los textos originales de `INSTR1.PAS` y `ADVIC.PAS`, incluidas las tres sustituciones neutras ya acordadas.
- El guardado mantiene el mismo formato (`version`, `savedAt`, `curr`, `bag`, `visited`, `dead`, `rooms`); la pantalla inicial solo lo lee para mostrar metadatos y lo carga con `cmdLoad()`.
- El fondo es decorativo (`aria-hidden`), no introduce imágenes externas ni dependencias y no contiene guardianes encapuchados.
- El ojo se divide en `.start__eye-inner` (parpadeo) y `.start__gaze` (iris/pupila) con `clipPath` al contorno; los intervalos y la mirada se cancelan al ocultar la pantalla o al reducir el movimiento.
- Los paneles de lectura usan el mismo componente para el menú y el juego, sin reiniciar la partida al cerrar.

**Verificación.**
- `test_start35.js`: **61 comprobaciones, 0 fallos**. Menú y cinco opciones, foco, `inert`, guardado ausente/presente, carga sin introducción, teclado, sonido, mirada izquierda/derecha, parpadeo, rótulo a 1,9 s y 3,4 s, introducción y consejos completos con scroll, ausencia de paginación, retorno de foco, nueva partida, movimiento reducido, móvil de 390 px y consola limpia.
- Regresión contra `I_35`: victoria **139/0**; escenarios **81/0** (11 muertes, 7 bloqueos); cadenas **30/0**; barrido **577/0**; render 50 salas × 3 estados con **0 errores** y los 9 avisos aceptados (7, 11 y 21). Sonido **59/0**; rastros **68/0**; ergonomía **57/0**. `node --check` del bloque `<script>`: limpio.
- Capturas: `review_i35_start_desktop.png`, `review_i35_start_gaze_left.png`, `review_i35_start_gaze_right.png`, `review_i35_start_intro.png`, `review_i35_start_intro_end.png`, `review_i35_start_advice.png` y `review_i35_start_mobile.png`.

**Documentación y entrega.**
- `Fortaleza_I_35.html` es el artefacto de trabajo; `Fortaleza_I.html` se actualiza como copia jugable e `I_34` queda como copia anterior comprometida.
- `DOCwork/PANTALLA_INICIAL_I_35.md` recoge diseño, estados, lecturas y verificación; `DOCwork/REPORTE CONTINUACION.md` añade §5.12.
- `README.md` documenta la pantalla inicial, el lector con scroll y la respuesta móvil; las referencias de artefacto y `TOOLS/room_viewer.html` apuntan a `I_35`.

**Siguiente:** migración de sprites a `<symbol>` reutilizables y modo CRT/asistido.

### 60 indicador de armado y transición de sala (8/12/2026)

**Alcance.**
- `Fortaleza_I_34.html` parte de `I_33` y añade el indicador visual de armado y la transición de sala sin cambiar salas, puertas, SVG, parser, sonido, rastros ni mecánicas.
- **Objetos compatibles**: `armCompatibility()` filtra por verbo y fase (`ir` puertas; `coger` cosas; `dejar` pertenencias; `abrir` puertas y luego objeto de la bolsa; `romper` ocultos y luego arma; `matar`/`interrogar` NPC y luego arma; `dar` regalo y luego Troll). Los objetos de sala reciben `is-arm-target`; los de la bolsa reciben `is-arm-target` en el inventario.
- **Objeto elegido**: al añadir la primera parte a `ARMED.parts`, `updateArmIndicators()` mantiene `is-arm-selected` y dibuja un anillo discontinuo en una capa SVG independiente (`.arm-layer`), copiando la transformación del objeto para que el anillo siga su escala y posición. El inventario marca la pieza con borde ámbar y una insignia ✓.
- **Sincronización**: `updateChipStates()`, `renderSVG()`, `renderInventory()` y las ramas de `clickObject()` que conservan el comando a medias refrescan el indicador. `Esc`, el clic en el fondo, el cambio de verbo, la ejecución y `showRoom()` lo limpian.
- **Transición**: `fadeInRoom` pasa a 0,45 s con curva suave; en cada primera visita se añade un rótulo `#room-toast` centrado con el nombre de la sala que entra y se desvanece en 1,5 s. `moveTo()` calcula `firstVisit` antes de añadir la sala a `G.visited` y llama a `showRoom(firstVisit)`; el rótulo solo se crea cuando `announce` es verdadero. Volver a una sala visitada, recoger, dejar o redibujar no lo muestran.
- **Accesibilidad**: `aria-hidden="true"` en el rótulo y en la capa de anillos; `prefers-reduced-motion` desactiva la animación del rótulo y del fundido, y oculta el rótulo; el rótulo tiene ancho máximo y texto centrado para pantallas estrechas.

**Fidelidad y UX.**
- El parser, las puertas y el estado de la partida no cambian; el indicador es puramente visual y nunca impide hacer clic en un objeto no resaltado.
- La compatibilidad refleja las restricciones reales de `clickObject`/`cmd*`: no se resalta lo que el comando rechazaría (por ejemplo, coger del inventario o usar una puerta como arma).
- El rótulo de sala se apoya en `G.visited`, el mismo estado que alimenta el porcentaje explorado y el guardado; una partida nueva vuelve a anunciar las salas y una carga conserva lo ya visitado.
- No se añaden dependencias ni se toca el formato `.trk`, el sonido o la exportación JSON.

**Verificación.**
- `test_visual34.js`: **58 comprobaciones, 0 fallos**. Estado inicial, capa vacía, `ir` solo puertas, anillo y transformación del objeto elegido, persistencia tras redibujar, `Esc`, clic en el fondo, `dar`/`dejar` con inventario, insignia ✓, primera visita con rótulo, salida y desaparición, salas ya visitadas sin rótulo, NPC/ocultos, `newGame`, movimiento reducido, pantalla estrecha y consola limpia.
- Regresión contra `I_34`: victoria **139/0**; escenarios **81/0** (11 muertes, 7 bloqueos); cadenas **30/0**; barrido **577/0**; render 50 salas × 3 estados con **0 errores** y los 9 avisos aceptados (7, 11 y 21). `node --check` del bloque `<script>`: limpio.

**Documentación y entrega.**
- `Fortaleza_I_34.html` es el artefacto de trabajo; `Fortaleza_I.html` se actualiza como copia jugable e `I_33` queda como copia anterior comprometida.
- `DOCwork/PULIDO_VISUAL_I_34.md` recoge el diseño, los estados y la verificación; `DOCwork/REPORTE CONTINUACION.md` añade §5.11.
- `README.md` documenta el indicador y la transición, marca las dos tareas visuales y conserva pendiente la migración de sprites.
- `TOOLS/room_viewer.html` y las referencias de artefacto apuntan a `I_34`.
- Capturas: `review_i34_arm_doors.png`, `review_i34_arm_selected.png`, `review_i34_arm_bag.png` y `review_i34_transition.png`.

**Siguiente:** migración de sprites a `<symbol>` reutilizables y modo CRT/asistido.

### 59 sonido Web Audio y rastros `.trk` (8/12/2026)

**Alcance.**
- `Fortaleza_I_33.html` parte de `I_32` y añade sonido y rastros sin cambiar salas, puertas, SVG, parser ni mecánicas.
- **Sonido**: motor `SFX` réplica de `SOUNDS.PAS`. `soundSequence()` reproduce las secuencias del original con las mismas frecuencias y duraciones (`laserShoot`, `step`, `ouch`, `miniRap`, `rap`, `funnyMusic`, `pause`, `thunder`, `success`, `defeat`); `renderSoundSamples()` genera una onda cuadrada sintetizada a la frecuencia de cada paso y `playSound()` la sirve mediante `AudioBufferSourceNode` con ganancia maestra 0,16. El `AudioContext` se crea de forma perezosa tras el primer gesto.
- **Conmutación**: `SOUND_ENABLED` se persiste en `localStorage` (`fortaleza_sound`); el botón 🔊 de la barra superior alterna y actualiza icono, tooltip y `aria-pressed`; `sonido [on|off]` y `sonido` sin argumento actúan por texto.
- **Enganches**: `step` al cambiar de sala, `ouch` al golpearse con una puerta cerrada, `defeat` en `die()`, `success` en `win()`, `rap` al matar al Troll, `miniRap` al matar un guardián, `laserShoot` al romper un oculto y `thunder` al comenzar la primera partida.
- **Rastros**: el original usa texto plano (`TStrCollection.Load/Save`): una orden por línea, líneas en blanco ignoradas y comentarios Pascal `{ ... }`. `I_33` añade `trackCommandLines()` (limpia comentarios y blancos) y `trackRawLines()` (conserva comentarios para guardar), decodifica UTF-8 con `TextDecoder` fatal y cae a CP850 manual para los `.trk` del DOS, y guarda UTF-8/CRLF.
- **Editor**: `ejecutar` o el botón 🎞 abren `#modal-track`, con Cargar `.trk`, Guardar `.trk`, Historial, Limpiar, Paso a paso y Ejecutar todo. Carga por `File.arrayBuffer()`, nombre `fortaleza_AAAAMMDD_HHMMSS.trk`, borrador en `localStorage` (`fortaleza_track_draft`) e historial filtrado (omite mirar, inventario, sonido, ayuda, salvar/cargar/exportar, ejecutar, terminar, etc.).
- **Ejecución**: `TRACK_RUN` guarda las líneas, el índice y el modo. En `step` avanza con Siguiente/F8; en `run` usa un `setTimeout` de 320 ms; el HUD `#track-hud` muestra el progreso y el siguiente comando y permite Siguiente/Auto/Detener. Un comando manual (`execute` sin `fromTrack`), un `.modal` abierto, la muerte o el botón Detener cierran la reproducción; los comandos del rastro no entran en `history`.
- **Ayuda**: `cmdHelp` y el modal de ayuda incluyen `ejecutar (rastro .trk) · sonido [on|off]`.

**Fidelidad.**
- Las secuencias siguen literalmente los bucles de `SOUNDS.PAS`: 16 pasos de 3/1 ms en `LaserShoot`, 100 pasos en `Step`, 100 pasos descendentes más el cierre de 20 Hz/200 ms en `Ouch`, y las composiciones de `MiniRap`, `Rap`, `FunnyMusic`, `Pause`, `Thunder`, `SuccessSound` y `DefeatSound`.
- El formato `.trk` conserva la semántica del original: texto, una orden por línea, líneas vacías ignoradas y comentarios entre llaves; no se inventa un formato binario ni se pierden los rastros de DOS.
- El `VerboseExec` original se traduce en el HUD y el registro; la reproducción no altera el historial manual.

**Verificación.**
- `test_sound33.js`: **59 comprobaciones, 0 fallos** (estado inicial, botón, persistencia, verbo `sonido`, catálogo de 10 secuencias, render, `AudioContext` simulado con ganancia/buffer/fuente, los 8 enganches, trueno solo en la primera partida, ayuda y consola limpia).
- `test_track33.js`: **68 comprobaciones, 0 fallos** (apertura por verbo y botón, parser con comentarios/blancos/CRLF/BOM, CP850 y UTF-8, carga de `File`, guardado y descarga con CRLF, historial filtrado, borrador, Escape, editor vacío, paso a paso, `Ctrl+Enter`, `F8`, Auto, Detener, comando manual, modal, muerte y bloqueo con la partida terminada).
- Regresión contra `I_33`: victoria **139/0**; escenarios **81/0** (11 muertes, 7 bloqueos); cadenas **30/0**; barrido **577/0**; render 50 salas × 3 estados con **0 errores** y los 9 avisos aceptados (7, 11 y 21). `node --check` del bloque `<script>`: limpio.

**Documentación y entrega.**
- `Fortaleza_I_33.html` es el artefacto de trabajo; `Fortaleza_I.html` se actualiza como copia jugable e `I_32` queda como copia anterior comprometida.
- `README.md` marca cerrados el sonido y el editor de rastros, y documenta botones, comandos y atajos.
- `DOCwork/SONIDOS_Y_RASTROS_I_33.md` recoge el diseño, el formato, los enganches y la verificación; `DOCwork/REPORTE CONTINUACION.md` añade §5.10.
- `TOOLS/room_viewer.html`, `CADENAS_SECRETAS.md`, `CONDICIONES_MUERTE.md`, `GRAFO_BFS.md`, `PLAYTHROUGH_I_30.md` y `TAREAS_VISUALES.md` apuntan a `I_33`.
- Capturas de sesión: `review_i33_editor.png`, `review_i33_hud.png` y `review_i33_game.png`.

**Siguiente:** pulido visual restante (transiciones, indicador de armado en el objeto, modo CRT/asistido).

### 58 ergonomía, exportación JSON y lectura neutra (8/12/2026)

**Alcance.**
- `Fortaleza_I_32.html` parte de `I_31` y añade la fase de ergonomía sin cambiar salas, puertas, SVG, parser ni mecánicas.
- **Autocompletado con `Tab`/`Shift+Tab`**: completa el verbo en la primera palabra y, después, objetos visibles de la sala, pertenencias, conectores y nombres compuestos. `Tab` cicla hacia delante, `Shift+Tab` hacia atrás; sin coincidencias, la barra de comandos se sacude y conserva el texto. Al completar un comando armado, este se desarma y el texto queda listo para editar o ejecutar.
- **Atajos**: `F1` recupera el último comando en el input (con el cursor al final), `F2` salva en `localStorage`, `F9` ejecuta la línea actual y `Ctrl+L` limpia el registro. Se desactivan mientras hay un modal abierto. La adaptación web sigue la intención ergonómica de `HISTTTY.PAS`; en el original `F1`/`F3` completaban desde plantilla y `F9` ejecutaba `ejecutar`.
- **Exportación JSON**: nuevo `buildSaveData()` compartido por `salvar` y `exportar`, con `version:1`, `savedAt`, `curr`, `bag`, `visited`, `dead` y `rooms`. El botón ⬇ de la barra superior y el comando `exportar` descargan `fortaleza_AAAAMMDD_HHMMSS.json` mediante `Blob`; `cargar` ignora los campos nuevos y sigue siendo compatible.
- **Lector**: en Introducción y Consejos el título sube (padding superior 16 px), la paginación baja (margen superior 22 px) y el área de texto pasa a `min(62vh, 620px)` de alto, con el modal hasta 92 vh. Ambas pestañas comparten el mismo modal y estilo.
- **Lectura neutra**: se sustituyen tres referencias directas al jugador en `INTRO_LINES`: «un hombre común, sumergido» → «una persona común, sumergida»; «Su mujer» → «Su pareja»; «Ahora está solo» → «Ahora está a solas». El resto de `INSTR1.PAS` y los 228 consejos de `ADVIC.PAS` se conservan literalmente.

**Verificación.**
- `test_ergo32.js`: **57 comprobaciones, 0 fallos** (Tab, ciclado, Shift+Tab, nombres compuestos, bolsa, comando armado, F1, F2, F9, Ctrl+L, JSON descargado, exportación con el jugador muerto, ayuda y layout de ambos paneles).
- `test_reader32.js`: **35/0**, con comparación exacta de las 228 líneas de consejos y de las 41 de introducción salvo las tres fórmulas neutras.
- Regresión: **139 pasos de victoria, 0 fallos**; **81/0** escenarios dirigidos (11 muertes, 7 bloqueos); **30/0** cadenas; **577/0** barrido dinámico; render 50 salas × 3 estados con **0 errores** y los 9 avisos aceptados (7, 11 y 21).
- `node --check` del bloque `<script>`: limpio.

**Siguiente:** sonidos con Web Audio y editor de rastro `.trk`.

### 57 introducción y consejos originales con lector paginado (8/12/2026)

**Alcance.**
- `Fortaleza_I_31.html` parte de `I_30` y añade la introducción completa de `INSTR1.PAS` (41 líneas, array `Inst`) y los 228 consejos de `ADVIC.PAS` (array `Advc`), sin cambiar salas, puertas, SVG, parser ni mecánicas.
- Los textos se decodificaron de CP850 a UTF-8 y se conservan literalmente, incluidas las líneas en blanco iniciales y finales y el formato de 80 columnas; no se reescriben ni se refluyen.
- Nuevo lector paginado de 22 líneas por página: introducción en 2 páginas, consejos en 11. Controles: botones Anterior/Siguiente, PgUp/PgDn, flechas ←/→, Inicio/Fin y Esc.
- La introducción se abre al arrancar y el botón «Comenzar» inicia una partida nueva; los consejos se abren con el comando `consejos` o el botón 📖 de la barra superior y se cierran sin reiniciar. `ayuda` sigue siendo el resumen breve de comandos.

**Fidelidad.**
- `showIntro` y `showAdvice` usan `openReader`; el foco va al panel, los botones se desactivan en los extremos y el cierre por Esc restaura el juego.
- Se conservan los textos originales: la carta, la descripción de la Bestia, las reglas del «Gran Método Infalible», los ejemplos de sintaxis, los créditos y las líneas en blanco.
- `Fortaleza_I.html` se actualiza como copia jugable de `I_31`; `I_30` queda como copia anterior comprometida.

**Verificación.**
- Nuevo `test_reader31.js`: **35 comprobaciones, 0 fallos**. Confirma 41/228 líneas exactas contra los arrays de `INSTR1.PAS`/`ADVIC.PAS`, paginación 2/11, navegación completa, foco, cierre y que `consejos` no reinicia la partida.
- Regresión contra `I_31`: playthrough **139 pasos, 0 fallos**; escenarios **81/0** (11 muertes, 7 bloqueos); cadenas **30/0**; barrido dinámico **577/0**; render de 50 salas × 3 estados **0 errores** con los 9 avisos aceptados de las salas 7, 11 y 21. `node --check` limpio.
- Capturas de la introducción y los consejos: `review_i31_intro_p1.png`, `review_i31_intro_p2.png`, `review_i31_advice_p1.png`, `review_i31_advice_p2.png` y `review_i31_game.png` (temporales de sesión).

**Documentación y entrega.**
- `README.md` marca cerradas las dos tareas de contenido y documenta el lector y el comando.
- `DOCwork/CONTENIDO_ORIGINAL_I_31.md` recoge extracción, diseño, controles y verificación.
- `DOCwork/REPORTE CONTINUACION.md` actualiza el artefacto y añade §5.8.
- `TOOLS/room_viewer.html` apunta a `I_31`.

**Siguiente:** ergonomía: autocompletado con `Tab`, atajos `F1`/`F2`/`F9`/`Ctrl+L` y exportación `.json`.

### 56 cadenas originales en la versión web (6/12/2026)

**Alcance.**
- `Fortaleza_I_30.html` parte de `I_29` y restaura las cadenas de la tabla `key` de `FORT1.PAS` en los objetos y puertas que las usan; no cambia salas, puertas, SVG, disposición visual ni el motor de muerte.
- Se restauran `Rumpelstinskin`, `Nombus Rostomelaris`, la pista completa del Trébol, el texto del Escaparate, la pista de la Bruja, la pista del Homúnculo, la confesión de la Arpía, las confesiones de los centros de los Pulmones y del Corazón y la inscripción de la 22 («¿Mataste al Troll?»).
- Se restaura `Treinta y nueve` con mayúscula inicial en el acertijo de la escalera; el parser sigue aceptando `treinta y nueve` porque normaliza el texto.

**Correcciones de texto.**
- `Rumpelstinskin` sustituye a `Rumpelstinsin` en el Llamador de bronce y en la Puerta triangular.
- `Nombus Rostomelaris` sustituye a `Bombus Rostomellaris` en la confesión del Cíclope y en las dos Puertas para gigantes.
- La pista del Trébol recupera «que romperás con un hueso. Ella te dirá dónde está el final de la Bestia.».
- El Escaparate recupera la caída y el mandato en singular («Sea gentil con la doncella, regálele una flor.»).
- La Bruja recupera las comillas y la preposición («la palabra crea a su significado»).
- El Homúnculo recupera «Para atravezar… Y al hacerlo vas a conocer algo importante.».
- La Arpía recupera «Imnus humiscuol rastomislakis!! Con esta esapada…»; los Pulmones recuperan el signo de exclamación y el Corazón recupera «lejos de aquí».

**Verificación.**
- `verify_strings30.js`: **30 comprobaciones, 0 fallos**. Confirma los textos restaurados y la aceptación/rechazo real de las claves: la Puerta de la biblioteca rechaza `Bombus Rostomellaris` y acepta `Nombus Rostomelaris`; la Puerta triangular rechaza `Rumpelstinsin` y acepta `Rumpelstinskin`; la Escalera acepta `treinta y nueve` en minúsculas.
- Playthrough de victoria contra `I_30`: **139 pasos, 0 fallos**, 39 salas, los cuatro Centros y el Troll eliminados, bolsa final `Antorcha:1`, `Martillo:2`, `Antorcha 3:2` (peso 5) y modal de victoria visible. Usa `Nombus Rostomelaris` y `Rumpelstinskin`.
- Escenarios dirigidos: **81 comprobaciones, 0 fallos** (11 muertes y 7 bloqueos). Barrido dinámico: **577 comprobaciones, 0 fallos**. Render de 50 salas × 3 estados: **0 errores**, con los 9 avisos aceptados de las salas 7, 11 y 21. `node --check` limpio.

**Documentación y entrega.**
- `CADENAS_SECRETAS.md` sustituye la sección de variantes por las correcciones de `I_30` y actualiza la verificación con las claves originales.
- `PLAYTHROUGH_I_29.md` pasa a `PLAYTHROUGH_I_30.md` con los comandos `Nombus Rostomelaris` y `Rumpelstinskin`.
- `README.md`, `CONDICIONES_MUERTE.md`, `GRAFO_BFS.md`, `TAREAS_VISUALES.md`, `REPORTE CONTINUACION.md` y `TOOLS/room_viewer.html` apuntan a `I_30`.
- Render de la 50 regenerado desde `I_30` (`ROOMRENDER/50_jardin_falso.png`).

**Siguiente:** mantener `I_30` como artefacto de trabajo y conservar `I_29` como copia anterior de las correcciones de muerte.

### 55 cierre de muerte: correcciones en el motor, playthrough completo y cadenas secretas (6/12/2026)

**Alcance.**
- `Fortaleza_I_29.html` parte de `I_28` y solo cambia el comportamiento de muerte; no toca textos, datos de salas, puertas, SVG ni disposición visual.
- Tres correcciones: `die()` escribe el aviso de muerte en el registro al instante; `execute()` no hace nada si `G.dead`; `cmdGo` comprueba el `dangerlink`/`dangerlink2` **antes** de `moveTo`, de modo que se muere en la sala de origen, como en `DangerLink.Pass` y `DangerLink2.Pass`.
- Se añaden `DOCwork/CONDICIONES_MUERTE.md` (contraste con `FORT1.PAS`/`CASTLES.PAS`), `DOCwork/PLAYTHROUGH_I_29.md` (ruta completa y escenarios límite) y `DOCwork/CADENAS_SECRETAS.md` (las 47 cadenas de la tabla `key`, decodificadas y con su uso).

**Documentación de muerte.**
- Ocho puertas peligrosas verificadas: `p_sec1` (Antorcha→27), `escaparate` (Candelabro→14), `traquea` (Talismán de aire→19), `esofago` (Pastel de cerezas→20), `arteria` (Corazón de unicornio→21), `tunel24` (`nada`→24, muerte segura), `p_sec27` (Antorcha→1) y `puerta27` (`dangerlink2`, mata con `Espada` camino de la 28).
- Muerte voluntaria por `terminar`/`abandonar`, con el modal de confirmación.
- Se documenta que el Troll y el guardia con arma incorrecta no matan al jugador, y que `TDaugther.Die` no interviene porque la Doncella de `FORT1.PAS` es un `PTroll`.
- Las 47 cadenas secretas quedan decodificadas con el desplazamiento −20 y CP850; 41 tienen referencia directa y 6 (19, 21, 28, 36, 45 y 46) existen en la tabla pero el juego usa literales equivalentes.

**Verificación.**
- Escenarios dirigidos: **81 comprobaciones, 0 fallos**, con **11 muertes** y **7 bloqueos**. En todas las muertes el aviso apareció en 1,5–17,2 ms, la sala de origen no cambió y el modal de muerte se mostró a los 600 ms; tras morir, `mirar` no produjo ninguna acción.
- Playthrough de victoria: **139 pasos, 0 fallos**, 39 salas visitadas, los cuatro Centros y el Troll de la 12 eliminados, bolsa final `Antorcha:1`, `Martillo:2`, `Antorcha 3:2` (peso 5) y modal de victoria visible.
- Bloqueos verificados: peso 39+2, Puerta principal, acertijo de la escalera, guardia Cíclope, Troll Llamador, celda 26 sin salida y softlock de la 22 con el Troll vivo.
- Barrido dinámico: **577 comprobaciones, 0 fallos**; render de 50 salas × 3 estados: **0 errores**, con los avisos aceptados de caja/solape de las salas 7, 11 y 21. `node --check` limpio.
- Nuevo artefacto `Fortaleza_I_29.html`; `Fortaleza_I_28.html` conserva el segundo retoque del Jardín falso.

**Siguiente:** regenerar el render de la 50 desde `I_29`, actualizar el visor y cerrar la entrega de la fase de pulido.

### 54 segundo retoque del Jardín falso (50): agua, luna, copa y arbustos (6/12/2026)

**Alcance.**
- Segundo retoque visual de la 50 sobre `Fortaleza_I_27.html`; no cambia `ROOMS[50]`, `POSITIONS[50]`, las puertas ni los textos. `Fortaleza_I_27.html` conserva el primer retoque.
- La variante sigue activándose solo con `roomId === 50`; la 13 mantiene su ruta visual y su render histórico.

**Correcciones de composición.**
- El agua del pilón ya no se dibuja al final, por delante del pedestal: el bloque superpuesto se eliminó y el agua oscura se integra en la elipse principal del pilón (`jar50Water`), con el verdín, las ondas y el reflejo lunar colocados antes de la base.
- La luna se trasladó al extremo izquierdo (`moonX = 168`), con sus cráteres, el halo anómalo, la nube fina y la luz del suelo (`jar50GroundMoon`); la segunda luna reflejada permanece a la derecha como anomalía deliberada.
- La copa del árbol es nueva (`SPRITES.cedro50`): cedro enfermo aparasolado y asimétrico, con ramas maestras desnudas, muñones, líquenes y mechones colgantes, en lugar de los pisos cónicos de la 13.
- La topiaria recortada se sustituyó por matas silvestres (`wildBush`): tallos torcidos, espinas, hojas secas y zarzas; las dos matas centrales conservan dos brillos que parecen ojos. Los arbustos del muro también son matas irregulares.

**Verificación.**
- `node --check` limpio (bloque de script extraído); render de las 50 salas × 3 estados sin errores, IDs duplicados, referencias rotas, `NaN`/`undefined` ni flechas verdes. La 50 ya no sobresale del viewBox.
- Barrido dinámico: **564 comprobaciones, 0 fallos**.
- La 13 conserva su primer plano byte a byte y su fondo idéntico tras normalizar espacios; el render de la 50 se regeneró a 900×600 (348 076 bytes).
- Nuevo artefacto `Fortaleza_I_28.html`; `Fortaleza_I_27.html` conserva el primer retoque y `Fortaleza_I_26.html` la auditoría global.

**Siguiente:** documentar las condiciones de muerte contra `FORT1.PAS`/`CASTLES.PAS` y ejecutar el playthrough completo.

### 53 el Jardín falso (50): variante visual enferma sin cambiar planta ni puertas (6/12/2026)

**Alcance.**
- Retoque leve de la 50 sobre `Fortaleza_I_26.html` para diferenciarla de la 13 sin tocar `ROOMS[50]`, `POSITIONS[50]`, las puertas ni los textos.
- `BACKGROUNDS.jardin` y `FOREGROUNDS.jardin` aceptan `roomId` y activan la variante solo con `roomId === 50`; la 13 conserva su ruta visual y su render histórico.

**Cambios visuales.**
- Lavado oliva y cielo bajo `jar50Sky`, con halo lunar anómalo y una nube fina; mano pálida y regueros de humedad en la sillería.
- Yedra seca y tallos desnudos; topiaria con dos brillos que parecen ojos; flores apagadas y hongos oscuros junto al parterre.
- Raíces del cedro que avanzan hacia el pilón; agua oscura `jar50Water` con una segunda luna reflejada que no está en el cielo; bruma baja y esporas en primer plano.

**Verificación.**
- `node --check` limpio; barrido de render 0 errores y barrido dinámico 564/0, sin cambios de comportamiento.
- La 13 conserva su render histórico y no activa la variante; no hay avisos nuevos de caja o solape en la 50.
- Render `ROOMRENDER/50_jardin_falso.png` regenerado (900×600, 339 329 bytes).
- Nuevo artefacto `Fortaleza_I_27.html`; `Fortaleza_I_26.html` conserva la auditoría global y `Fortaleza_I_25.html` la cueva del Minotauro (29).

**Siguiente:** revisar las condiciones de muerte contra `FORT1.PAS` y `CASTLES.PAS` y documentarlas.

### 52 auditoría global del juego: araña, regalo del trol y grupo de Dédalo (6/12/2026)

**Alcance.**
- Auditoría de diseño y función de las 50 habitaciones sobre `Fortaleza_I_25.html`: 50 salas, 119 puertas, 13 trolls, 8 guardias, 6 objetos ocultos y 49 objetos `thing`.
- Revisión estática de datos y referencias, barrido dinámico de render en tres estados por sala (inicial, puertas abiertas y ocultos revelados) y pruebas de mecánicas en el motor real.
- Contraste con `ORIGINALCODE/FORT1.PAS` y `ORIGINALCODE/CASTLES.PAS` para las condiciones de uso, regalo, combate y muerte.

**Correcciones confirmadas.**
- `ROOMS[27].arana` pide `Hilo de Ariadna`, como el original, en lugar de `Arco`. El texto de la araña no cambia.
- `cmdGive` vuelve a poner `_happy = false` cuando el trol recibe un regalo incorrecto después de uno correcto, igual que `Troll.Acept` (`happy := upper(gift.name) = upper(likeness)`). Antes el trol quedaba feliz para siempre tras el primer acierto.
- `SPRITES.dedalo` cierra el grupo del cabeceo antes del polvo de la base. Faltaba un `</g>`: el foreground de la sala 28 se anidaba dentro del objeto y su caja medía ~1619×1162. Ahora el sprite tiene los grupos equilibrados y su caja real es 128×127.
- No se reescribieron textos aceptados ni se deshizo ninguna decisión visual previa.

**Verificación.**
- Barrido dinámico final: **564 comprobaciones superadas, 0 fallos**. Cubre las 119 puertas (transición, claves, acertijos, `dangerlink`/`dangerlink2`, aperturas y autoaperturas), los 13 trolls (interrogar, regalo incorrecto/correcto/incorrecto y muerte), los 8 guardias (arma incorrecta/correcta), los 6 ocultos (herramienta incorrecta/correcta y cadenas de revelado), los 49 objetos (peso ≤40, coger/dejar y actualización de bolsa/suelo), las referencias de `wants`/`breaker`/`lethalweap`/talismanes y la estructura del render (sin objetos anidados y Dédalo contenido).
- Barrido de render de las 50 salas × 3 estados: 0 errores, 0 IDs duplicados, 0 referencias `url(#…)` rotas, 0 `NaN`/`undefined` y 0 flechas verdes. Los avisos de caja fuera del viewBox y de solapes que permanecen son composiciones aceptadas de las salas 7, 11 y 21 (decoración de pared, puerta grande y arteria) o halos y sombras intencionados.
- `node --check` limpio sobre el bloque de script extraído; 1800 `<g>` abiertos y 1800 cerrados en el archivo.
- Render `ROOMRENDER/28_antesala.png` regenerado (900×600, 410 535 bytes) con Dédalo sentado a escala correcta.
- Nuevo artefacto `Fortaleza_I_26.html`; `Fortaleza_I_25.html` conserva la cueva del Minotauro (29) y `Fortaleza_I_24.html` el Corazón de la Bestia (21).

**Siguiente:** retoque visual leve del Jardín falso (50) para diferenciarlo del Jardín (13), sin cambiar planta ni puertas.

### 51 la cueva del Minotauro (29): gruta rocosa, trono de piedra y minotauro (6/12/2026)

**Fondo dedicado `cueva29`.**
- Gruta orgánica de paredes irregulares: estratos anchos y sinuosos, placas de roca de bordes quebrados, relieves y repisas laterales, grietas, humedad y musgo; techo bajo con estalactitas gruesas y suelo de lajas con grava, grietas, charcos y huesos.
- Siete antorchas de pared con soportes de hierro, hollín y halos cálidos; la central (`ant3`) lleva la marca rascada `III` como pista del número divino. La sexta (`ant6`) queda apagada y sin halo.
- Trono de rocas enorme: respaldo con corona dentada de seis dientes anchos, caras facetadas, vetas y grietas, brazos con calaveras y huesos, cojín granate desgastado y vetas de sangre seca.
- Primer plano `cueva29Foreground` con polvo en suspensión, ascuas animadas sobre las antorchas y viñeta; no tapa la puerta ni el trono.

**Puerta `p29` (`renderCaveDoor29`).**
- Marco de roca irregular con jambas y dintel de piedra, hoja de madera oscura con flejes y remaches de hierro, umbral de piedra y escalones que se hunden en el túnel.
- La hoja queda abierta contra la jamba izquierda (estado `openlink`), sin flecha verde; el hueco se lee por el túnel y los peldaños.

**Minotauro `minotauro` (`SPRITES.minotauro`).**
- Toro humanoide sentado, musculoso y encorvado: cabeza taurina con ojos ámbar estrechos y ceño en V, hocico oscuro con anillo de bronce, melena y barba negras, cuernos gruesos con vetas, orejas y cicatrices.
- Torso con pectorales marcados, pelo en el pecho, cicatrices, brazaletes de bronce, faldón de cuero con tachuelas, puños con dedos y pezuñas; sombra de contacto propia.

**Objetos, posiciones y lógica.**
- `ROOMS[29].svg` pasa de `organ` a `cueva29`; `BACKGROUNDS.cueva29`, `FOREGROUNDS.cueva29`; `renderDoorSprite` engancha `p29`.
- `POSITIONS[29]`: `p29` en `(170,560)` escala 1,5; `ant1` (92,300,1,65), `ant2` (214,226,1,6), `ant3` (356,300,1,75), `ant4` (494,232,1,55), `ant5` (816,280,1,65), `ant6` (846,408,1,55), `ant7` (300,410,1,6); `minotauro` (650,540,2,2). `DROP_FLOOR_Y[29] = 560`.
- `p29` es `openlink` → 47. Las siete `ant1`–`ant7` son `thing`; `ant6` está apagada. `minotauro` es `guard` que solo cae con `Espada`; confesión «¡Me has matado! Coge la antorcha del número divino y rompe la columna de cristal.».
- La retirada de una antorcha apaga su halo de pared (`onWall`), aunque el soporte y la marca `III` permanecen; al soltarla en el suelo tampoco recupera el halo de pared.
- Lógica probada en el motor: 29 → 47; `minotauro` con `Daga` no cae, con `Espada` cae y muestra la confesión; coger/soltar `ant3` actualiza bolsa, suelo y halos.

**Verificación.**
- SVG de 121 420 caracteres, 28 IDs únicos, 85 referencias `url(#…)`, 0 duplicadas/rotas, 0 `NaN`, 0 `undefined`, 0 flechas verdes, viewBox `0 0 900 600`.
- Barrido de las 50 habitaciones en estado inicial y con todas las puertas abiertas: 0 IDs duplicados, 0 referencias rotas, 0 `NaN`, 0 `undefined`, 0 flechas verdes y 0 errores.
- Render `ROOMRENDER/29_cueva_minotauro.png` (486 762 bytes), 900×600.
- Nuevo artefacto `Fortaleza_I_25.html`; `Fortaleza_I_24.html` conserva el cierre de la 21.
- La 29 queda cerrada; el BFS visual de las 50 habitaciones queda completo.

**Siguiente:** revisión global del juego completo y pulido final.

### 50 el Corazón de la Bestia (21): cámara ventricular, arteria aórtica y corazón integrado (6/12/2026)

**Fondo dedicado `interior21`.**
- Cámara ventricular de pared gruesa: haces miocárdicos en capas que envuelven la escena por izquierda, derecha, techo y borde inferior, con sombra ancha, cuerpo medio y brillo húmedo.
- La pared se resolvió con la receta de haces de trazo denso de la 20, no con hojas planas; se eliminaron los puentes y las bandas que terminaban en el aire.
- Ostium de la arteria principal en la pared superior, charco de sangre por capas, gotas, halo pulsante, motas en suspensión y viñeta orgánica.

**Puerta `arteria21` (`renderArtery21`).**
- Ostium aórtico asimétrico con tres valvas retraídas, annulus fibroso, pared elástica con láminas rotas, grasa adventicia, túnel profundo y luz lejana.
- Desgarro intimal, coágulo sobre el labio inferior y hebras colgantes; sin flecha verde.

**Centro `corazon21` (`SPRITES.corazon21`).**
- Masa ventricular en pera inclinada con ápex abajo a la izquierda y lóbulo derecho más oscuro; base auricular única integrada y recortada por la silueta, sin aurículas globosas ni orejuela.
- Aorta y tronco pulmonar salen del encuadre; coronarias LAD, RCA y circunfleja con ramas, venas epicárdicas, grasa en los surcos, haces miocárdicos anchos, fibras, fisuras, moteado y petequias.
- Surco auriculoventricular oscuro; sin costura especular ni brillo plano.

**Objetos, posiciones y lógica.**
- `ROOMS[21].svg` pasa de `organ` a `interior21`; `BACKGROUNDS.interior21` y `FOREGROUNDS.interior21`; helpers `f21`, `h21`, `wobbly21`, `f21d`, `h21d` y `wob21d`.
- `POSITIONS[21]`: `arteria21` en `(300,150)` escala 1,55; `corazon21` en `(520,335)` escala 2,0. `DROP_FLOOR_Y[21] = 560`.
- `renderDoorSprite` engancha `arteria21`; `SPRITES.corazon21` sustituye al centro genérico.
- `arteria21` es un `link` → 18. La puerta inversa de la 18 (`arteria`) es peligrosa: sin `Corazón de unicornio` mata y con él entra en la 21.
- `corazon21` es un `guard` que solo cae con `Daga`; confesión «Usted ha destruido el corazón. Busca el cerebro de la bestia ligero de equipaje. Solo el fuego puede destruirlo.».
- Lógica probada en el motor: 21 → 18 por la arteria; 18 → 21 sin `Corazón de unicornio` mata y con él entra; `corazon21` con `Espada` no cae, con `Daga` cae y muestra la confesión.

**Verificación.**
- SVG de 114 240 caracteres, 38 IDs únicos, 80 referencias `url(#…)`, 0 duplicadas/rotas, 0 `NaN`, 0 `undefined`, 0 flechas verdes, viewBox `0 0 900 600`; consola limpia.
- Barrido de las 50 habitaciones en estado inicial y con todas las puertas abiertas: 0 IDs duplicados, 0 referencias rotas, 0 `NaN`, 0 `undefined`, 0 flechas verdes y 0 errores.
- Render `ROOMRENDER/21_corazon_bestia.png` (582 645 bytes), 900×600.
- Nuevo artefacto `Fortaleza_I_24.html`; `Fortaleza_I_23.html` conserva la limpieza global y el cierre de la 20.
- La 21 queda cerrada; la 29 se cerró en §51.

**Siguiente:** la 29 (la cueva del Minotauro), cerrada en §51.

### 49 Limpieza global: flechas verdes de las puertas (6/12/2026)

**Alcance.**
- Se retiraron las 21 flechas verdes (`fill="#4ade80"` con `→` o `↑`) de todos los renderizadores de puertas: garganta 17, esófago y tráquea de la 18, arteria de la 18, tráquea de la 19, puerta triangular de la 17, espejo de la 14, bronce y postigo de la 27, puertas arqueadas, dorada de la 30, verde de la 12, pasillos del Laberinto, cristal de la 24, cristal y tela de la 25, antesala 28 y puerta genérica.
- Se conservan las flechas de interfaz que no son puertas: el indicador del mapa (`→`/`⇥`) y el aviso de historial (`↑↓`).
- No se movió ninguna hoja, umbral, nicho ni línea de apoyo; solo se eliminaron los nodos de texto de las flechas.

**Artefacto y verificación.**
- Nuevo artefacto `Fortaleza_I_23.html`; `Fortaleza_I_22.html` conserva el cierre de la 20.
- Barrido de las 50 habitaciones en estado inicial y con todas las puertas abiertas: 0 `fill="#4ade80"` y 0 errores de consola.
- Sintaxis del bloque de script validada con `node --check`; 0 `NaN`, 0 `undefined`, sin IDs duplicados ni referencias rotas en las capturas revisadas.
- Renders regenerados: `ROOMRENDER/17_boca_bestia.png`, `ROOMRENDER/18_interior_bestia.png` y `ROOMRENDER/19_pulmones_bestia.png`.

**Siguiente:** la 21 (el Corazón de la Bestia).

### 48 el Estómago de la Bestia (20): rugas gástricas, cardia fruncida y úlcera necrótica (6/12/2026)

**Fondo dedicado `interior20`.**
- Pared gástrica de rugas gruesas y serpenteantes, con sombra ancha, cuerpo medio y brillo húmedo; moteado mucoso, poros, venas y pliegues de conexión para romper la retícula.
- Cardia sin anillo concéntrico: hueco irregular y pliegues que entran en la pared, de modo que la puerta dedicada sea la que se lea como esfínter.
- Píloro decorativo cerrado, gotas gástricas, vapor y vasos de la pared.
- Charco ácido por capas: base luminosa, vetas, reflejos de la pared, espuma en racimos, burbujas animadas, ondas y dos esqueletos sumergidos bajo la superficie, además de los tres principales semihundidos.

**Puerta `esofago20` (`renderEsophagus20`).**
- Cuerpo asimétrico de cardia con pliegues longitudinales que fruncen el orificio; se saltan la parte superior para no formar un iris.
- Lumen oblicuo y desplazado, garganta profunda que se pierde hacia arriba, capucha mucosa oscura, tag de mucosa y hebras internas cortas.
- Sin flecha verde: el paso se lee por el orificio, no por un indicador superpuesto.

**Centro `estomago` (`SPRITES.estomago`).**
- Saco gástrico en J con fundus, cuerpo y antro; cardias cerrado por una cicatriz fruncida, píloro con esfínter y muñón de duodeno, vasos de suspensión.
- Rugas internas irregulares, venas serosas, linfonodos, vetas de grasa, moteado y brillos húmedos.
- Úlcera necrótica ladeada hacia el borde izquierdo, con cráter oscuro, tejido esfacelado, vetas necróticas, dos úlceras satélite sin anillo y un hilo de ácido que rezuma; ya no forma un ojo.

**Objetos, posiciones y lógica.**
- `ROOMS[20].svg` pasa de `organ` a `interior20`; `BACKGROUNDS.interior20` y `FOREGROUNDS.interior20`; helpers `f20`, `h20`, `wobbly20`, `f20d`, `h20d`, `wobble20d`.
- `POSITIONS[20]`: `esofago20` en `(320,150)` escala 1,5; `estomago` en `(480,335)` escala 1,9. `DROP_FLOOR_Y[20] = 560`.
- `renderDoorSprite` engancha `esofago20`; `SPRITES.estomago` sustituye al centro genérico.
- `esofago20` es un `link` → 18. La puerta inversa de la 18 (`esofago`) es peligrosa: sin `Pastel de cerezas` mata y con él entra en la 20.
- `estomago` es un `guard` que solo cae con `Látigo`; confesión «¡Usted ha matado al centro del estómago!».
- Lógica probada en el motor: 20 → 18 por el esófago; 18 → 20 sin pastel mata y con pastel entra; `estomago` con `Daga` no cae, con `Látigo` cae y muestra la confesión.

**Verificación.**
- SVG de 127 601 bytes, 26 IDs únicos, 48 referencias `url(#…)`, 0 duplicadas/rotas, 0 `NaN`, 0 `undefined`, viewBox `0 0 900 600`; consola limpia.
- Render `ROOMRENDER/20_estomago_bestia.png` (530 916 bytes), 900×600.
- La 20 queda cerrada. Quedan pendientes la 21 y la 29.

**Siguiente:** la limpieza global de flechas verdes se completó en §49; después sigue la 21 (el Corazón de la Bestia).

### 47 Pulmones de la Bestia (19): tejido alveolar, tráquea cartilaginosa y racimo de alvéolos (6/12/2026)

**Fondo dedicado `interior19`.**
- Dos pulmones lobulados de silueta asimétrica: el izquierdo alto y estrecho, el derecho más bajo y ancho, con muescas cardíacas y fisuras interlobulares.
- Tejido resuelto con moteado celular procedural, grano fino, venas superficiales, nódulos linfáticos y sombras de fisura anchas, recortadas a la silueta pulmonar (`i19ClipLungs`) y desenfocadas (`i19Fissure`) para que no se lean como bandas duras.
- Árbol bronquial que nace en la base de la tráquea y se abre hacia ambos pulmones con anillos cartilaginosos; diafragma al pie del suelo con corrientes de aire y motas en suspensión; viñeta orgánica.

**Centro alveolar `pulmones`.**
- Racimo irregular de sacos alveolares en tres lóbulos, con sacos grandes en el borde para romper la silueta redonda, bronquios que lo alimentan, halo pulsante, gotas y capilares.
- Sustituye al centro genérico mediante `SPRITES.pulmones`; el sprite conserva su `animateTransform` y no recibe sombra de suelo por estar en `HANGING_OBJ`.

**Puerta traqueal `traquea19`.**
- Tubo vertical cartilaginoso con arcos anidados en perspectiva que se hunden en la luz, refuerzos horizontales en la pared muscular, cilios, pliegues, cicatrices, motas y lumen profundo con brillo cálido.
- Deliberadamente distinta de la boca redonda de la 18: aqui la tráquea se lee como un corte vertical de cartílago, no como otro orificio frontal.

**Objetos, posiciones y lógica.**
- `ROOMS[19].svg` pasa de `organ` a `interior19`; `BACKGROUNDS.interior19` y `FOREGROUNDS.interior19`; helpers `f19`, `h19`, `wobbly19`, `f19d`, `h19d` y `wobble19d`.
- `POSITIONS[19]`: `traquea19` en `(450,126)` escala 1,45; `pulmones` en `(450,345)` escala 2,2. `DROP_FLOOR_Y[19] = 560`.
- `renderDoorSprite` engancha `traquea19` antes de las puertas genéricas; `SPRITES.pulmones` da al centro su racimo alveolar dedicado.
- `traquea19` es un `link` → 18 que se abre al cruzar y queda sincronizado con la tráquea de la 18 por `syncAllDoors()`: en una partida nueva el lado de la 19 ya amanece abierto.
- `pulmones` es un `guard` que solo cae con `Espada`; conserva la confesión «Usted ha destruido los pulmones. Solo con un látigo podrás destruir el estómago.».
- Lógica probada en el motor: 19 → 18 por la tráquea; 18 → 19 sin talismán mata y con `Talismán de aire` entra; `pulmones` con `Daga` no cae, con `Espada` cae y muestra la confesión.

**Verificación.**
- SVG de 463 838 bytes, 26 IDs únicos, 90 referencias `url(#…)`, 0 duplicadas/rotas, 0 `NaN`, 0 `undefined`, viewBox `0 0 900 600`; consola limpia.
- Render `ROOMRENDER/19_pulmones_bestia.png` (472 420 bytes), 900×600.
- La 19 queda cerrada. Quedan pendientes la 20, 21 y 29.

**Siguiente:** la 20 (el Estómago de la Bestia).

### 46 Interior de la Bestia (18): caja torácica orgánica, cuatro bocas y advertencia en el hueso (5/12/2026)

**Fondo dedicado `interior18`.**
- Caja torácica frontal a escala de catedral: columna vertebral central con vértebras y médula, cuatro pares de costillas irregulares que se estrechan hacia el esternón, arcos desiguales y puntas astilladas; columnas de carne detrás de las costillas, diafragma al pie del suelo y bandas musculares laterales.
- Cuatro bocas diferenciadas: garganta cálida arriba a la izquierda, esófago peristáltico abajo a la izquierda, tráquea cartilaginosa con anillos incompletos arriba al centro-derecha y arteria cortada con lumen desplazado y colgajos a la derecha.
- Pleuras y membranas tensas entre costillas, sombras profundas, brillos húmedos, polvo en suspensión y viñeta orgánica; el suelo queda en `y=560`.

**Primer plano `interior18Foreground`.**
- Velo de pleura y diafragma tenue en la parte baja, jirones de tejido en los bordes, partículas y viñeta, sin tapar las cuatro bocas ni la inscripción.

**Puertas dedicadas.**
- `garganta18` reutiliza `renderThroat17`: hueco cálido con anillos y pliegues, `link` → 17.
- `renderEsophagus18` (`esofago`): esfínter con anillo muscular, pliegues radiales, hueco desplazado y brillos; `dangerlink` con `Pastel de cerezas` → 20.
- `renderTrachea18` (`traquea`): tubo cartilaginoso con anillos incompletos, membrana posterior y lumen profundo; `dangerlink` con `Talismán de aire` → 19.
- `renderArtery18` (`arteria`): vaso cortado con pared en capas, lumen desplazado, colgajo de íntima y sangre; `dangerlink` con `Corazón de unicornio` → 21.
- La inscripción `insc18` es una losa de hueso grabada: «No continúe si no está protegido.», peso 10.

**Objetos, posiciones y lógica.**
- `ROOMS[18].svg` pasa de `organ` a `interior18`; `BACKGROUNDS.interior18` y `FOREGROUNDS.interior18`; helpers `f18`, `h18` y `wobbly18`.
- `POSITIONS[18]`: `garganta18` en `(140,390)` escala 1,45; `esofago` en `(320,408)` escala 1,55; `traquea` en `(520,258)` escala 1,55; `arteria` en `(772,358)` escala 1,5; `insc18` en `(450,556)` escala 2,1. `DROP_FLOOR_Y[18] = 560`.
- `SPRITES.insc18` y `OBJ_SHADOWS.insc18`; `renderDoorSprite` engancha las cuatro bocas antes de las puertas genéricas.
- Las tres puertas peligrosas conservan su mecánica original: `_open = true` en `initGame` (se ven abiertas), pero cruzarlas sin el objeto correspondiente mata. `garganta18` va y vuelve de la 17.
- Lógica probada en el motor: esófago sin pastel mata y con pastel → 20; tráquea sin talismán mata y con talismán → 19; arteria sin corazón mata y con corazón → 21; garganta 18 ↔ 17. Las cuatro quedan `_open=true` tras `initGame()`.

**Verificación.**
- SVG de 172 184 bytes, 53 IDs únicos, 52 referencias `url(#…)` (110 usos), 0 duplicadas/rotas, 0 `NaN`, 0 `undefined`, viewBox `0 0 900 600`; consola limpia.
- Render `ROOMRENDER/18_interior_bestia.png` (606 052 bytes), 900×600.
- La 18 queda cerrada. Quedan pendientes la 19, 20, 21 y 29.

**Siguiente:** la 19 (Pulmones de la Bestia).

### 45 Boca de la Bestia (17): boca frontal orgánica, garganta y puerta triangular (5/12/2026)

**Fondo dedicado `boca17`.**
- Boca humana frontal a escala de casa: arcada superior con dientes irregulares (incisivos anchos, colmillos y molares), encías superiores oscuras y labio carnoso; arcada inferior con dientes más pequeños, encía baja y mentón en sombra.
- Paladar resuelto como luz difusa asimétrica: rugas anchas e irregulares, surcos transversales y moteado de mucosa; sin cúpula dura ni bandas paralelas. La úvula cuelga del velo del paladar, separada de la lengua.
- Mejillas con pliegues carnosos, vasos gruesos, manchas de mucosa y luz lateral asimétrica; el fondo se oscurece hacia la garganta para dar profundidad.
- Lengua inferior extensa y texturada, con surco central, papilas suaves y brillos húmedos; el suelo de la sala queda en `y=555`.

**Primer plano `boca17Foreground`.**
- Velo de paladar blando en `(450,244)` y úvula elevada a `translate(450,288) scale(0.74)`, para que la úvula no se lea como una segunda lengua.
- Vaho tenue y viñeta orgánica que oscurecen los bordes sin tapar las puertas; dientes y lengua quedan detrás.

**Puertas dedicadas.**
- `renderThroat17` (`garganta17`): hueco oscuro irregular con dos anillos concéntricos, pliegues radiales gruesos, labios asimétricos, puentes de tejido y brillos húmedos; siempre abierta por ser `openlink` → 18.
- `renderTriangularDoor17` (`p_triang17`): heptágono con silueta de triángulo de siete lados, siete runas, remate estelar y vórtice; collar de encía reducido y cresta de encía sobre el umbral para encajar en el nicho de la mejilla. Cerrada salvo `_open`; `link` sin clave → 25.
- `setDoorOpen` sincroniza la puerta triangular de la 17 con la inversa de la 25 en ambos sentidos; al resolver el acertijo de la 25, la hoja de la 17 amanece abierta y muestra la flecha de salida.

**Objetos, posiciones y lógica.**
- `ROOMS[17].svg` pasa de `organ` a `boca17`; `BACKGROUNDS.boca17` y `FOREGROUNDS.boca17` se añaden con los helpers `f17`, `h17` y `wobbly17`.
- `POSITIONS[17]`: `p_triang17` en `(150,352)` escala 1,4; `garganta17` en `(450,390)` escala 1,3. `DROP_FLOOR_Y[17] = 555`.
- `renderDoorSprite` engancha `p_triang17` y `garganta17` antes de las puertas genéricas.
- Lógica probada en el motor: una respuesta incorrecta mantiene cerrada la triangular y no mueve; `Rumpelstinsin` abre ambas y entra en la 17; la garganta lleva a la 18 y vuelve; la triangular ya abierta vuelve a la 25. Desde la 17, abrir la triangular abre también la de la 25. Sin muertes ni errores.

**Verificación.**
- SVG de 122 133 bytes (cerrada) y 122 410 bytes (abierta), 33 IDs únicos, 31–32 referencias `url(#…)`, 0 duplicadas/rotas, 0 `NaN`, 0 `undefined`, viewBox `0 0 900 600`; consola limpia.
- Renders `ROOMRENDER/17_boca_bestia.png` (513 919 bytes) y `ROOMRENDER/17_boca_bestia_open.png` (519 130 bytes), 900×600; la composición coincide con el arnés `room17_comp_closed_v6.png`.
- La 17 queda cerrada. Quedan pendientes la 18, 19, 20, 21 y 29.

**Siguiente:** la 18 (Interior de la Bestia).

### 44 Salón de cristal (25): tríptico caleidoscópico y bailarina en el escenario (5/12/2026)

**Fondo dedicado `salonCristal25`.**
- Salón caleidoscópico en perspectiva frontal: muro del fondo con tríptico de tres vanos (arco de medio punto, arco apuntado y arco escarzano), rosetón caleidoscópico de 75 px de radio con 16 pétalos exteriores, 12 medios, 8 interiores, radios y lóbulos, y paredes laterales de espejos facetados en tres paneles por lado.
- Techo abovedado con nervios, lámparas de cristal con prismas colgantes, polvo y esquirlas flotantes; suelo de estrella de ocho puntas con reflejos de color.
- Escenario de la bailarina a la izquierda, con balaustrada frontal, estrella en la plataforma, candelabro de cristal, haz de luz animado y motas en suspensión.
- El tríptico deja tres vanos libres para las puertas: `200–350`, `373–527` y `550–700`, con línea de suelo en `y=540` y plinto hasta `556`.

**Tres puertas dedicadas.**
- `renderCrystalDoor25` (`cd25`): hoja de cristal con celosía de rombos, emblema estelar, chispas y hoja plegada al abrirse; vano izquierdo, clave `Agua` → 24.
- `renderFabricDoor25` (`fd25`): puerta de terciopelo con cenefa de borlas, capitoné de rombos, botones dorados, rosetón damasco y cortina recogida con la celda al fondo al abrirse; vano derecho, sin clave → 26.
- `renderTriangularDoor25` (`td25`): heptágono con silueta triangular («triángulo de siete lados»), siete runas y vórtice caleidoscópico; al abrirse el vórtice acelera y aparece la flecha de salida. Vano central, acertijo `Rumpelstinsin` → 17.
- `renderDoorSprite` engancha los tres ID nuevos antes de las puertas genéricas.

**Objetos, posiciones y lógica.**
- `ROOMS[25].svg` pasa de `interior` a `salonCristal25`; la lógica de la sala no cambia.
- `POSITIONS[25]`: `p_cristal25` en `(275,471)` escala 2,0; `p_triang25` en `(450,471)` escala 2,0; `p_tela25` en `(625,471)` escala 2,0; `bailarina` en `(150,500)` escala 2,8.
- `DROP_FLOOR_Y[25] = 590`.
- Bailarina rediseñada: tutú de capas, torso, brazos en corona, moño, puntas y balanceo suave; se eliminó la sombra horneada del sprite y se añadió `OBJ_SHADOWS.bailarina` para que la sombra caiga en la plataforma.
- Lógica conservada y probada en el motor: cristal con `Agua` → 24; tela → 26; triangular con `Rumpelstinsin` → 17; una respuesta incorrecta mantiene la puerta cerrada. La bailarina, antes de recibir la `Máquina del tiempo`, dice «Quiero ser joven para siempre.»; después da la pista «Solo con una daga podrás matar el corazón.» y queda agradecida.

**Verificación.**
- SVG de 104 318 bytes, 46 IDs únicos, 86 referencias `url(#…)`, 0 duplicadas/rotas, 0 `NaN`, 0 `undefined`; consola limpia.
- Render `ROOMRENDER/25_salon_cristal.png` (900×600, 513 326 bytes); también se revisó el estado abierto de las tres puertas.
- La 25 queda cerrada. Quedan pendientes la 17, 18, 19, 20, 21 y 29.

**Siguiente:** la 17 (Boca de la Bestia).

### 43 Cerebro de la Bestia (22): interior orgánico y tarjetero de hueso (4–5/12/2026)

**Fondo dedicado `cerebro22`.**
- Bóveda craneal de hueso con sutura sagital dentada, suturas coronales, moteado, grietas y luz cálida en el borde inferior.
- Muro del fondo de circunvoluciones anchas y redondeadas, con surcos profundos, ramas cortas, vasos sanguíneos y neuronas flotantes; los pliegues laterales se reflejan en perspectiva y llevan fibras y vasos propios.
- Suelo de fibras musculares radiales, tarjetas caídas y sombras húmedas; tres cartas flotantes y dos manos invisibles fantasmales sostienen tarjetas fuera del tarjetero.
- Tarjetero central de hueso: marco con remaches, 56 tarjetas en rejilla (algunas extraídas y giradas), rótulo superior, núcleo palpitante con halo animado y pedestal vertebral con vértebras apiladas.

**Objetos y lógica.**
- `ROOMS[22].svg` pasa de `organ` a `cerebro22`; se conserva la lógica terminal: solo `insc22` y el guardián `cerebro`.
- Nuevo sprite `insc22`: omóplato grabado con glifos, muescas y manchas; sigue mostrando «El cerebro solo teme al fuego.».
- `POSITIONS[22]`: `cerebro` en `(450,300)` escala 2,4 e `insc22` en `(160,430)` escala 1,5; `DROP_FLOOR_Y[22] = 560`.
- La antorcha destruye el `Centro del cerebro` (`matar cerebro con Antorcha`): desaparece el guardián, queda la inscripción y **no** se dispara la victoria mientras sigan vivos los otros tres centros y el Troll de la 12. Probado en el motor, consola limpia.

**Verificación.**
- SVG de 71 090 bytes, 16 IDs únicos, 21 referencias `url(#…)`, 0 duplicadas/rotas, 0 `NaN`, 0 `undefined`; consola limpia.
- Render `ROOMRENDER/22_cerebro_bestia.png` (900×600, 355 884 bytes); revisada la composición, el encaje del núcleo, las manos y la inscripción.
- La 22 es el primer interior de la Bestia con fondo orgánico dedicado; la 17, 18, 19, 20 y 21 siguen pendientes y conservarán el fondo genérico hasta su rediseño.

**Siguiente:** la 25 (Salón de cristal). Quedan pendientes la 17, 18, 19, 20, 21, 25 y 29.

### 42 Salón de los elegidos (30) y 19 pasillos únicos del Laberinto (3–4/12/2026)

**Salón de los elegidos (30).**
- Fondo dedicado `salonElegidos30`: sala noble en perspectiva de un punto de fuga, sillería morada casi negra, techo artesonado con vigas doradas, óculo central con haz cálido y suelo de losas con mosaico.
- Seis estatuas de los elegidos sobre pedestales, tres por paño lateral, escaladas y escalonadas en profundidad (1,0 / 0,82 / 0,66), con variantes de lanza, bastón y corona de laurel.
- Seis lámparas de oro, una sobre cada busto, colgadas de la cornisa y situadas a media altura del paño (`lampY = (wallTop + wallBottom) / 2`), con cadena, halo, cono de luz y sombra cálida sobre la estatua.
- Iluminación general subida con `g30Ambient`, haz del óculo reforzado y viñeta suavizada; dos braseros dorados con llamas animadas.
- Puerta dorada `p_dorada30` en `(450,380)` escala 2,5; acertijo del alfabeto con respuesta `cdfghjklmnopqruvwxyz` → 22. Probada en el motor: abre la hoja y traslada al Cerebro de la Bestia (22).
- Verificación: SVG de 72 808 bytes, 26 IDs únicos, 64 referencias `url(#…)`, 0 duplicadas/rotas, 0 `NaN`, 0 `undefined`; consola limpia. Render `ROOMRENDER/30_salon_elegidos.png` (900×600, 522 372 bytes).

**Pasillos 31–49: 19 temas únicos.**
- Se sustituyen las tres variantes mínimas por un tema propio por pasillo en `THEMES` (`pal`, `floor`, `carvL`, `carvR`, `sigil`, `prop`, `hang`, `light`): ocho paletas de piedra y un repertorio de glifos, motivos de suelo, props, colgantes y luces.
- Props únicos: 31 sin prop (rosetón intacto), 32 derrumbe, 33 pozo, 34 huesos, 35 hongos, 36 derrumbe masivo con boquete, 37 cadenas, 38 charco, 39 altar, 40 ojos, 41 araña, 42 grilletes, 43 estatua caída, 44 raíces, 45 manantial, 46 velas, 47 bloques, 48 cuervos y 49 salida luminosa.
- Cada sala varía además el grabado de muro, el sello de la viga, el motivo del suelo, el colgante y la luz (haz, boquete, farol, velas, bioluminiscencia, antorcha, brillo frío, resplandor de altar, grieta cálida, salida…).
- Se conservan la planta y las tres puertas compartidas; ninguna sala repite el conjunto de detalles de otra.
- Verificación de las 19 salas: 38 IDs y 35–37 referencias por sala, 0 duplicadas/rotas, 0 `NaN`, 0 `undefined`, consola limpia. Renders 900×600 regenerados (`ROOMRENDER/31_pasillo_laberinto.png` … `49_pasillo_laberinto.png`).

**Siguiente:** la 22 (el Cerebro de la Bestia). Quedan pendientes la 17, 18, 19, 20, 21, 22, 25 y 29.

### 41 Sala de armas (11): el sueño del guerrero (2/12/2026)

**Fondo y arquitectura.**
- Nuevo fondo `salaArmas11`: sala en perspectiva de un punto de fuga, con techo artesonado de vigas robustas, paredes laterales de sillería visibles, muro del fondo plano y suelo de losas recortado al trapecio del suelo (`g11FloorClip`).
- El techo refuerza sus vigas principales (16/11 px) y travesaños (14/9 px), con pernos y ménsulas robustas bajo las vigas del muro del fondo; las paredes laterales quedan despejadas hasta el suelo.
- Se eliminan el arco/portón del muro del fondo, el candelabro de pie y la gran bandera roja; el centro lo ocupa una armadura completa sobre basa de piedra y mosaico circular.

**Banderolas y armas.**
- Tres banderolas iguales, con borde dorado y símbolos alegóricos: león (verde), torre con serpiente (carmesí) y testa de toro (azul).
- La espada y la daga cuelgan entre las tres banderolas del fondo; el arco y el látigo, en la pared izquierda; la lanza, en la derecha. Todas a la misma altura relativa, con ganchos minimalistas y escala ajustada a la armadura y a la perspectiva de cada pared.
- `POSITIONS[11]`: `puerta11:(690,55,1.0)`, `espada:(375,335,0.88)`, `daga:(525,345,0.6)`, `arco:(140,327,0.85)`, `latigo:(48,337,0.85)`, `lanza:(810,330,0.92)`, `ariete:(290,470,0.95)`; `DROP_FLOOR_Y[11]=560`.

**Ariete y trampilla.**
- El ariete se apoya sobre caballetes altos y robustos a la izquierda de la armadura, elevado a la altura de la cintura; patas gruesas, travesaños de pata a pata, cruces de refuerzo y sombra de contacto. Sin cadenas.
- La trampilla `puerta11` se dibuja como hueco abierto, sin hoja: marco de piedra inclinado según la perspectiva del techo, pozo rehundido con pared interior visible y abertura luminosa (`g11Hole`), anilla y remaches. La escala de cuerda entra en el hueco y llega hasta el suelo.

**Verificación (2/12/2026).**
- SVG de 121 806 bytes, 11 IDs y 15 referencias `url(#…)` (8 únicas), 0 duplicadas/rotas, 0 `NaN`, 0 `undefined`; consola limpia.
- Los siete objetos de la sala responden al clic: `Puerta`, `Espada`, `Lanza`, `Arco`, `Daga`, `Ariete` y `Látigo`; la puerta devuelve al Cuarto del guerrero (9).
- Render `ROOMRENDER/11_sala_armas.png` (900×600, 320 057 bytes), revisado a tamaño completo.

**Siguiente:** la 30 (Salón de los elegidos). Quedan pendientes la 17, 18, 19, 20, 21, 22, 25, 29 y 30.

### 40 Cuarto del guerrero (9): cama, escudo, candelabro y trampilla (1/12/2026)

**Puerta, armero y escudo.**
- `p_roja9` pasa de escala 1,7 a 2,04 (+20 %) y se recoloca en `(120,396.6)`. La hornacina crece a `niche(120,F,86.4,67.2,302,266)` y el dintel se sube a 258–274; la hoja queda encajada y separada del armero.
- El armero vacío se baja a `(306,276)`: su borde inferior queda en la tercera junta de sillería contada desde el suelo (`y=334`), sin tocar la ventana. Debajo se añade el colgador de armadura en `(306,344)`, con peto de cuero, hombreras, correas y cinturón.
- Nuevo escudo de armas a la derecha de la ventana en `(596,284)`, a la altura del armero: campo de gules, cruz invertida de oro (el travesaño queda bajo y dentro del escudo), cuarteles, refuerzos y una pequeña bestia rampante como alegoría leve; sin cartel ni leyenda.

**Cama y trampilla.**
- `SPRITES.cama` se rehace como cama alargada e invertida: cabecero tallado a la derecha, piecero a la izquierda, postes torneados delanteros, patas traseras, bastidor con travesaños y refuerzos de hierro, colchón de paja, sábana, manta roja, piel de lobo y almohadas. La cama ocupa `x≈544–886` y se apoya en `(714,552)`.
- La trampilla `p_cama9` queda debajo, en `(726,560)`, y se renombra «Trampilla» para evitar el conflicto de clic con la puerta roja. Al romper la cama con el hacha, la cama desaparece y la trampilla se dibuja plana sobre la alfombra, con marco, tablones, flejes y anilla.

**Candelabros, mesa y cofre.**
- Se retiran las dos velas de pared. El candelabro de pie pasa a `(450,500)`, justo bajo la ventana, y crece un 50 % (unos 250 px): base escalonada, fuste con nudos, tres brazos y tres velas. La llama central queda a la altura del alféizar.
- Nuevo candelabro de hierro colgando del techo en `(620,70)`, con cadena, aro y cinco velas.
- La mesita baja se centra en la alfombra ovalada (`468,560`) y los vendajes descansan sobre ella (`468,534`). El cofre mejorado se arrincona en el extremo izquierdo (`90,592`), con tapa curva, flejes, cerradura, asas, piedra de afilar y jarra. Se añade una segunda alfombra ovalada bajo la mesa.

**Fondo y suelo.**
- El suelo de tablones se sustituye por losas de piedra en perspectiva, con juntas, biseles, desconchones y desgaste.
- La ventana conserva la luna y el haz, pero el halo exterior se recorta con `g9WinClip`; ya no se ve luz fuera de la saetera.

**Verificación (1/12/2026).**
- Rotura de la cama con hacha probada en el visor: `Cama` desaparece y queda `Trampilla`; el clic en ella lleva a la Sala de armas (11). Consola limpia.
- SVG de 124 720 bytes, 10 IDs y 13 referencias `url(#…)` (10 únicas), 0 duplicadas/rotas, 0 `NaN`, 0 `undefined`.
- Render `ROOMRENDER/09_cuarto_guerrero.png` (900×600, 209 464 bytes), revisado a tamaño completo y con recortes de ventana, armero y cama.
- El visor pasa a la habitación 11 (Sala de armas) para iniciar su rediseño.

**Siguiente:** la 11 (Sala de armas). Quedan pendientes la 17, 18, 19, 20, 21, 22, 25, 29 y 30.

### 39 Laboratorio de la Bestia (10): puerta mayor, estante y repisa surtida (1/12/2026)

**Puerta y hornacina.**
- `p_prohib10` pasa de escala 1,7 a 2,2 (+29,4 %) y se recoloca en `(120,390.8)`. La hornacina se amplía a `niche(120,F,88,72,296,267)` y la clave se traslada a 267–275.
- La hoja usa `fit9b` (`half=31.8`, `spring=-44`, `apex=-53.5`): base 470, arranque 293,2 y clave 273,1, con un revelado de ~2 px contra la jamba interior y el arco. La puerta queda dentro del nicho, sin invadir la rosca de piedra.

**Estante entre la puerta y el hogar.**
- Se añade un estante estrecho de madera en `x=244–328`, de `y=330` al suelo (470), con tres baldas, listones y nueve frascos pequeños de resinas verde, ámbar y violeta. No tapa la puerta ni el hogar.

**Repisa del hogar.**
- La repisa de piedra (`x=346–678`, `y=304`) se puebla con doce frascos variados: cilíndricos, Erlenmeyer, botellas altas y rectangulares, redondos y un frasco de tres cámaras. Se conservan el fuego animado, las brasas y los leños del hogar.
- La mesa mantiene el tablero en perspectiva, las patas y el cajón; la máquina del tiempo queda a escala 2,0 en `(790,574)`, el homúnculo a la izquierda en `(240,556)` y la piedra filosofal sobre la mesa en `(528,470)`.
- El fondo sigue con `F=470`: no se amplía la habitación.

**Verificación (1/12/2026).**
- SVG serializado de 133 699 bytes, 11 IDs y 10 referencias `url(#…)`; 0 duplicados, 0 referencias rotas, 0 `NaN`, 0 `undefined`; `viewBox="0 0 900 600"`; consola limpia.
- Render `ROOMRENDER/10_laboratorio_bestia.png` (900×600, 265 695 bytes) revisado a tamaño completo: puerta encajada, estante entre puerta y hogar, repisa con frascos variados, fuego visible sobre el borde trasero de la mesa y objetos sin solapes.
- El visor queda en la habitación 10; no se avanza a otra sala. La hab. 9 sigue en curso (falta probar la trampilla tras romper la cama y generar su render).

**Siguiente:** retomar la hab. 9 (Cuarto del guerrero) y, después, la 30 (Salón de los elegidos). Quedan pendientes la 9, 11, 17, 18, 19, 20, 21, 22, 25, 29 y 30.

### 38 Jardín falso (50): gemelo visual de la 13 y trampa de puertas (30/11/2026)

**Reutilización del Jardín verdadero.**
- La habitación 50 deja el fondo genérico `garden` y pasa a `svg:'jardin'`: reutiliza el jardín nocturno amurallado de la 13, con sus cinco hornacinas, fuente, topiaria, hiedra, luna, luciérnagas y primer plano `FOREGROUNDS.jardin`.
- `POSITIONS[50]` copia la disposición de la 13: `pv50` en `(140,410.84)` escala 1.05, `pa50` en `(295,410.84)` escala 1.05, `pam50` en `(450,408.12)` escala 1.12, `ph50` en `(605,410.84)` escala 1.05, `pm50` en `(760,410.84)` escala 1.05; `insc50` en `(245,538)` escala 1.5 y `cedro50` en `(816,585)` escala 2.0. `DROP_FLOOR_Y[50]=520`.
- `renderArchedDoor` reconoce las cinco puertas nuevas; `cedro50` reutiliza `SPRITES.cedro` y su sombra `OBJ_SHADOWS.cedro50`. Así desaparecen la caja genérica del cedro y los objetos flotantes de `autoPos`.

**Trampa conservada.**
- Las cuatro puertas ordinarias siguen llevando a la celda 26, pero pasan de `openlink` a `link` sin clave para que se dibujen cerradas como las de la 13; al cruzar se abren solas. La puerta de hierro mantiene el acertijo «¿Cuántas antorchas iluminan al Minotauro?» → «Seis» → Salón de los elegidos (30).
- La inscripción `insc50` conserva su aviso («¡Cuidado! Este no es el Jardín verdadero.»); es la única diferencia textual visible al examinar la sala.

**Verificación (30/11/2026).**
- SVG serializado de 120 685 bytes, 24 IDs y 24 referencias únicas `url(#…)` (45 usos); 0 duplicados, 0 referencias rotas, 0 `NaN`, 0 `undefined`; consola limpia.
- Render `ROOMRENDER/50_jardin_falso.png` (900×600, 325 218 bytes), revisado a tamaño completo: puertas dentro de las hornacinas, cedro completo, inscripción y fuente en su sitio.
- El visor queda en la habitación 50; no se avanza a otra sala. Siguen pendientes la 32, la 38 y la 30.

### 37 Alcoba de la bruja (8): luna limpia, mesa, caldero y parpadeos (30/11/2026)

**Ventana de la alcoba.**
- Se elimina el disco negro que se veía delante de la luna. El creciente se recorta ahora con `ab8MoonMask` (círculo blanco menos círculo desplazado), de modo que el recorte no pinta nada sobre el cielo.
- El halo plano de `r=34` se sustituye por dos halos con `ab8MoonGlow` (`r=78` y `r=46`), un degradado radial ampliado que envuelve el disco y sobresale de él antes de desvanecerse a transparente; el disco usa `ab8MoonDisc` y conserva cuatro cráteres tenues recortados por la máscara.
- La nube cercana ya no es un contorno cerrado con brillo: pasa a cuatro elipses con `ab8CloudNear`, un degradado radial suave. Las capas lejanas mantienen su deriva SMIL y el `clip-path` de la ventana.

**Mesa, estante y caldero.**
- Los frascos interactivos se apoyan en la tabla: `polvo` en `(298,430.5)` escala 1.25 y `pocion` en `(356,418.8)` escala 1.2, con sombras de contacto elípticas en `OBJ_SHADOWS`. Se retiran el tarro marrón, el frasco oscuro y el mortero pintados; quedan la botella verde, el libro nuevo y la vela pintada.
- Vela nueva en el estante alto derecho, centro `x=782` y base `y=238`, con `animatedFlame` y su halo cálido.
- El caldero incorpora cama de brasas y leños, llamas traseras y delanteras, ampollas que crecen y revientan, ondas superficiales y vapor. Tres ampollas aceleran un 30 % (2.31 s, 2.87 s y 2.1 s); las otras dos conservan 2.8 s y 3.7 s.
- La puerta vieja llena su nicho izquierdo: `p_vieja8` en `(120,428.5)` escala 1.7, con hoja local de 47.06 × 104.7 y sin el marco genérico superpuesto.
- El nicho derecho se ensancha con `scale(1.45,1.25)`; el escaparate pasa a `(786,449)` escala 1.875 y su caja se estrecha con remate aplanado para encajar en el arco de piedra.
- La bruja pierde el pico y el cabello antiguo: lleva mechones largos y caídos, y el sombrero queda asentado sobre la cabeza. La nariz se recoloca centrada entre ambos ojos, con la punta por debajo de la línea de la mirada. El gato y la bruja parpadean con `keyTimes` rápidos (cierre y apertura de ~0.15 s, ciclos de 4.6 s y 4.4 s), no con morphings de varios segundos.

**Verificación (30/11/2026).**
- SVG serializado de 69 654 bytes (el HTML de captura `room08_fix5.html` ocupa 70 646), 17 IDs y 17 referencias únicas `url(#…)` (34 usos); 0 duplicados, 0 referencias rotas, 0 `NaN`, 0 `undefined`; consola limpia.
- Render `ROOMRENDER/08_alcoba_bruja.png` (900×600, 219 346 bytes), revisado a tamaño completo y con recortes de mesa, puerta izquierda, escaparate, ventana, estante, caldero y bruja.
- El visor queda detenido en la habitación 8; no se avanza a otra sala.

**Siguiente:** la alcoba de la bruja (8) y el páramo (24) quedan cerrados; la 50 se cerró después en §10.38. Siguen pendientes la 32, la 38 y la 30 en el BFS. El visor pasó a la 50 al cerrarla.

### 36 Páramo (24): luna, ciénaga, túnel y puertas encajadas (30/11/2026)

**Nuevo artefacto.** El páramo se trabaja en `Fortaleza_I_21.html` (copia de `I_20`); `I_20` conserva el cierre de la 31 y los pasillos 31–49, `I_19` la hab. 7 en cámara baja e `I_18` la cámara alta.

**Fondo dedicado `paramo24`.**
- Cielo abierto con luna, halo, estrellas y nubes animadas por SMIL. La muralla lejana se lee como silueta con almenas y tres torres, sin que la bruma tape las almenas.
- Llanura pantanosa con bandas de ciénaga, hierba rala, juncos, dos charcas de contorno irregular con orilla de barro y reflejos de luna.
- Ruinas laterales con nichos arqueados; el muro derecho se retrasa con `translate(758,490) scale(0.95) translate(-758,-500)`, y su muro lateral y su sombra se ajustan a la nueva base.
- Farallón rocoso con túnel excavado: arco de piedra irregular, base 552 al ras de la roca y sin mancha verde interior.
- Árboles muertos a distintas distancias (`fork`, `crooked`, `young`): se añaden tres, uno lejano entre la bruma en `(430,446)` y dos de primer plano en `(18,596)` y `(470,568)`, junto a los ya existentes en `(52,468)`, `(852,550)` y `(238,512)`; todos con su sombra de contacto. Niebla baja animada con bandas SMIL y primer plano `.fog` con deriva CSS.

**Puertas encajadas en sus marcos.**
- `p_verde24` en `(140,464)`, escala 1. La hoja usa `half=38,3`, `bottom=36`, arranque `-32` y clave `-62,6`: base 500 y revelado de ~0,7 px por lado contra el nicho interior `x=101–179`.
- `p_cristal24` en `(760,455.8)`, escala 0,95, con la misma geometría de hoja; base 490, centro 760 y nicho transformado `x≈722,9–797`, arranque ≈425,4 y clave ≈396. La hoja de cristal llena el vano, con parteluces, reflejos y bisagras.
- Se corrige el encaje que dejaba una franja oscura entre la hoja y el arco; el canto de la hoja queda dentro del revelado, sin tapar la rosca de piedra.

**Pozo, lobo y clic.**
- `renderWell24` sustituye al pozo genérico: brocal troncocónico de sillería, torno, cuerda, manivela, musgo y vaho animado.
- El lobo se simplifica y se dibuja de pie, con las cuatro patas en el suelo, cuerpo bajo, orejas, hocico y cola poblada; se coloca a la izquierda mirando a la derecha y proyecta su sombra hacia la izquierda.
- Un clic suelto sobre el pozo ejecuta `mirar Pozo` (no `ir`); con un verbo armado, como `ir`, se usa el enlace normal.

**Restos del bosque allende las puertas.**
- Tocón astillado con raíces y grietas en `(70,544)`, escala 0,95, a la izquierda de la puerta verde y al pie del árbol del borde.
- Tronco caído con corteza, testa y musgo en `(860,556)`, escala 0,72, a la derecha de la puerta de cristal y al pie del árbol derecho.
- Dos rocas sueltas en `(28,560)` y `(890,570)`, con vetas y sombra de contacto. Ningún resto tapa los vanos ni los umbrales.

**Verificación (30/11/2026).**
- SVG serializado de 63 487 bytes, 19 IDs y 19 referencias únicas `url(#…)` (37 usos); 0 duplicados, 0 referencias rotas, 0 `NaN`, 0 `undefined`; consola limpia.
- Clic suelto del pozo → `mirar Pozo` y «Es muy profundo.»; clic con `ir` armado → habitación 1. Después de la prueba el visor se devuelve a la 24.
- Render `ROOMRENDER/24_paramo.png` (900×600, 260 393 bytes), revisado a tamaño completo y con recortes de ambos extremos: lobo, túnel, puertas, árboles, restos, niebla y sombras.
- El visor queda detenido en la habitación 24; no se avanza a otra sala.

**Siguiente:** la 8 (Alcoba de la bruja) y la 24 quedan cerradas; la 50 se cerró después en §10.38. Siguen pendientes la 32, la 38 y la 30 en el BFS. El visor pasó a la 50 al cerrarla.

### 35 Pasillos del Laberinto 31–49: un corredor compartido con variantes mínimas (29/11/2026)

**Nuevo artefacto.** Se crea `Fortaleza_I_21.html` como copia de trabajo de `I_20`; `I_20` conserva el cierre de la hab. 31, `I_19` la hab. 7 en cámara baja e `I_18` la cámara alta.

**Un solo generador para 19 salas.**
- `labyrinthCorridor(roomId)` sustituye a `labyrinth31` y sirve a los 19 pasillos 31–49. Los 31–48 comparten planta de tres puertas; la 49 usa una única `salida49` en el muro del fondo.
- Se reutilizan `renderLabyrinthDoor31` y `renderLabyrinthSideDoor31` para todas las puertas `p1/p2/p3_r31..48` y `salida49`, con hoja llena, nicho adaptado, 1–2 px de revelado y sin superposiciones.
- `POSITIONS` se genera para 31–48 (`x=74/450/826`, bases 536,3/512/536,3, `hw=52`, `H=275`) y `DROP_FLOOR_Y=560` para 31–49. La 49 coloca `salida49` en `x=450`, base 512, escala 2,1.
- Los enlaces `LAB` quedan intactos: `p1_rN` → `LAB[N][0]`, `p2_rN` → `LAB[N][1]`, `p3_rN` → `LAB[N][2]`; la 49 mantiene `salida49` → 28. Todas las puertas son `openlink` y sin llave.

**Variantes visuales mínimas.**
- Familia 0, piedra seca neutra (31 y el resto por reparto determinista).
- Familia 1, polvo cálido y derrumbe (32): tinte cálido, losa y viga caídas a la izquierda y rosetón desplazado.
- Familia 2, humedad fría (38): tinte verde, charco a la derecha, musgo, goteras y rosetón desplazado.
- El resto de salas recibe una familia determinista; no se duplica geometría ni código y las diferencias se limitan a detalles de material y un elemento caído.

**Verificación (29/11/2026).**
- 31–48: 30 IDs y 33 referencias `url(#…)`; 49: 18 IDs y 19 referencias. 0 duplicados, 0 referencias rotas, 0 `NaN`, 0 `undefined`; sin errores de consola.
- Enlaces `LAB` comprobados uno a uno en las 19 salas; las tres puertas de 31–48 y la salida de la 49 conservan su destino y su tipo `openlink`.
- Renders finales `ROOMRENDER/31_pasillo_laberinto.png` … `ROOMRENDER/49_pasillo_laberinto.png` (900×600). Revisados 31, 32, 35, 38 y 49.

**Siguiente:** los 19 pasillos quedan cerrados. La 26 también queda cerrada en esta misma sesión; el BFS continúa por la 8 (Alcoba de la bruja) y la 24 (páramo), pendientes de confirmación.

### 34 Celda pequeña (26): arco cegado, cadenas, paja y humedad (29/11/2026)

**Fondo dedicado `celda26`.** Celda sin salida, estrecha y baja, con muros de sillería gastada: desconchones con el canto claro, bloques hundidos, grietas, líneas de marea, costras de sal, eflorescencias y moho concentrado al pie del muro. La humedad se dibuja con un filtro propio (`c26DampBlur`) en filtraciones verticales, manchas difusas y regueros; el suelo recibe una charca bajo el haz del respiradero.

**Arco cegado.** Arco central de medio punto con dovelas, jambas y clave; el hueco está tapiado con sillarejo irregular, junta vertical y hiladas visibles. No hay hoja, umbral ni salida: el arco se lee como un vano antiguo clausurado, no como una puerta.

**Cadenas y paja.** Cadenas de argollas y eslabones con grilletes a ambos lados del arco; paja seca en el rincón izquierdo y montón menor a la derecha, con briznas sueltas y marcas de cuenta en el muro. La paja se dibuja por capas y no tapa el arco ni la inscripción.

**Inscripción `insc26`.** Única objeto de la sala. Losa de piedra irregular montada en el tapiado, con texto rascado a punta de clavo, desconchones, musgo y una grieta; el sprite conserva su caja y su tooltip.

**Verificación (29/11/2026).**
- Visor vivo: 97 065 bytes, 10 IDs y 10 referencias `url(#…)`; 0 duplicados, 0 referencias rotas, 0 `NaN`, 0 `undefined`; sin errores de consola.
- Render `ROOMRENDER/26_celda.png` (900×600, 221 066 bytes), revisado a tamaño completo.

**Siguiente:** la 26 queda cerrada. Se continúa con los pasillos 31–49 en la misma sesión.

### 33 Pasillo del Laberinto: tres puertas, piedra rota y grabados rupestres (28/11/2026)

**Nuevo artefacto.** Se crea `Fortaleza_I_20.html` como copia limpia de `I_19`; `I_18` conserva la hab. 7 en cámara alta e `I_19` la cámara baja. La 31 usa un fondo y un primer plano dedicados (`labyrinth31`), de modo que las demás salas con el fondo genérico `labyrinth` —incluida la 49— no cambian.

**Pasillo del Laberinto (hab. 31).**
- Tres puertas idénticas, una por muro: `p1_r31` en el muro izquierdo → 32, `p2_r31` en el muro del fondo → 28 y `p3_r31` en el muro derecho → 38. Las tres son `openlink`, sin llave.
- Puerta del fondo: `x=450`, base 512, escala 2,1; hoja de arco apuntado con clave en `y=410`. Las laterales van en `x=74` y `x=826`, base 536,3, `hw=52`, `H=275`, con proyección de un punto al VP `(450,430)`: jambas verticales, bases y arcos convergentes, herrajes y umbral proyectados. Nicho y hoja comparten la misma proyección; hoja llena el marco con 1–2 px de revelado y sin superposiciones. Se añade el `clipPath` `frameClip` que faltaba en el recorte del vano lateral.
- Techo bajo y en penumbra, sin foco cenital: se eliminan el haz vertical, el charco de luz, el resplandor del muro del fondo, el brillo de la grieta del dintel, el polvo iluminado y los anillos verdes del suelo. Solo queda el resplandor bajo cada puerta.
- Muros de sillería rocosa: 9 hiladas con paleta más oscura, bloques irregulares, esquinas desconchadas, faltantes y cavidades, grietas y musgo. Suelo de 4 franjas de losas irregulares con cantos rotos, grietas, losas hundidas, cascotes, guijarros y musgo.
- Grabados rupestres muy gastados, alegóricos al Laberinto: espiral laberíntica con rostro astado y entrada en el muro del fondo a la izquierda; greca y espiral menor a la derecha; grecas en el dintel; roseta laberíntica concéntrica con máscara astada y muros radiales en el suelo. Trazo inciso oscuro, canto claro apenas perceptible, líneas discontinuas y parches desgastados con musgo.

**Verificación (28/11/2026).**
- Visor vivo: 199 073 bytes, 30 IDs y 29 referencias `url(#…)`; 0 duplicados, 0 referencias rotas, 0 `NaN`, 0 `undefined`; `viewBox="0 0 900 600"`; sin errores de consola.
- Enlaces comprobados: `LAB[31]=[32,28,38]` y las tres puertas generadas con `OL(...)` como `openlink` sin clave.
- Render `ROOMRENDER/31_pasillo_laberinto.png` (900×600, 257 982 bytes), revisado a tamaño completo.

**Siguiente:** la 31 queda cerrada. El BFS continúa por la 32 (un pasillo del Laberinto); no se inicia hasta confirmación.

### 32 Pasillo bajo: antorchas apagadas junto a la primera y la tercera puerta (28/11/2026)

- Se añaden dos antorchas de pared apagadas en el muro izquierdo: a la derecha de `p_prohib7` (x=220, y=440,3, escala 1,587) y a la derecha de `p_vieja7` (x=530, y=464,9, escala 0,603). Usan el soporte del pasillo sin halo y el sprite `antorchaApagada` (sin llama).
- La antorcha central (x=405, y=455) conserva el objeto `antorcha` con fuego y su halo; solo ella ilumina.
- Verificación: 2 207 nodos, 29 animaciones SMIL, 33 IDs y 32 referencias `url(#…)`; 0 duplicados, 0 `NaN`, 0 `undefined`, 0 referencias rotas; sin errores de consola. Render `ROOMRENDER/07_pasillo_baja.png` (900×600, 438 975 bytes).
- La 7 baja sigue cerrada; la 31 permanece en pausa hasta confirmación.

### 31 Pasillo bajo: cámara a ras de suelo, sin ventana y arco centrado en la puerta gigante (27/11/2026)

**Nuevo artefacto.** Se crea `Fortaleza_I_19.html` como copia limpia de `I_18`; `I_18` conserva la versión de cámara alta/oblicua de la hab. 7 e `I_16`/`I_17` quedan intactos. Se corrige en `I_18` e `I_19` la coma final del bloque `labyrinth` de `BACKGROUNDS`, que impedía validar el script; `node --check` pasa en ambos.

**Pasillo (hab. 7), cámara baja.**
- Nuevo fondo `pasillo` con VP (720,480): el suelo se reduce a la franja `y=510–600`, el muro izquierdo llega a `x=560` y sale por arriba del encuadre; el muro del fondo ocupa 560–980. El corredor se alarga respecto al primer montaje (de `x=540` a `x=560`, ratio de profundidad 4,5). Sillería de 96 px por hilada en primer plano y 24 px al fondo (tercera línea del fondo en `y=438`), zócalo de madera, losas en fuga, alfombra, antorcha, placa y telarañas.
- La sillería del muro izquierdo se subdivide en 14–16 bloques por hilada, con juntas verticales oscuras y su brillo tenue, para que las losas dejen de leerse como bandas largas y se parezcan a las del muro del fondo.
- La ventana alta sobre la puerta gigante se elimina por completo: geometría, `pasWindow`, `pasWindowGlow`, `pasMoon`, el resplandor localizado y el haz lunar en primer plano. Solo queda un lavado frío ambiental muy tenue (opacidad 0,10) sobre el muro del fondo.
- Las cinco puertas conservan destinos y claves. `PASILLO7`: `puerta7` x=760/base=510/escala 2,05; `p_vieja7` x=470/524,464/0,810; `p_roja7` x=320/548,571/1,290; `p_prohib7` x=110/582,321/1,980; `p_gris7` x=600/510/0,590.
- `renderPasilloDoor7` usa `VPX=720` y `SLOPE=9/56` (0,160714); las tres laterales se proyectan con jambas verticales y base sobre la línea del suelo `y=600−(9/56)x`. Las cuatro puertas normales quedan por debajo de la tercera hilada de su muro; la gigante queda exenta.
- El arco ciego se centra explícitamente en `x=760`: arranques en `x=560` y `x=960`, clave en `760` (sin traslación adicional), cadenas en `672`/`848` y bloques de arranque en `550`/`950`. La antorcha se mantiene en `(405,455)`.
- Se mantienen hoja llena, 2 px de revelado, nicho adaptado a la forma real, plintos y umbrales; sin superposiciones.

**Verificación (27/11/2026).**
- Visor vivo: 2 177 nodos, 25 animaciones SMIL, 33 IDs y 32 referencias `url(#…)`; 0 duplicados, 0 `NaN`, 0 `undefined`, 0 referencias rotas; sin errores de consola.
- Cinco puertas y antorcha presentes; la gigante mide 142 × 207,7 px y la gris 40,9 × 59,8 px en pantalla. Las bases laterales caen sobre la línea de fuga `y=600−(9/56)x`: 524,464 / 548,571 / 582,321 en x=470/320/110.
- Render `ROOMRENDER/07_pasillo_baja.png` (900×600, 437 892 bytes) con la ventana eliminada, el corredor alargado y el arco centrado en la puerta gigante.

**Siguiente:** la 7 queda cerrada en sus dos cámaras (alta I_18, baja I_19). La 31 (un pasillo del Laberinto) queda en pausa hasta confirmación.

### 30 Pasillo: corredor largo en fuga, cinco puertas y proyección oblicua (25/11/2026)

**Nuevo artefacto.** Se crea `Fortaleza_I_18.html` como copia de trabajo de `I_17`; `I_16` e `I_17` se conservan intactos.

**Pasillo (hab. 7).**
- Fondo dedicado `pasillo`: corredor largo con fuga asimétrica (VP en 760,300), muro izquierdo de 0 a 540 y muro del fondo de 540 a 980 (213,2–386,8). Techo con vigas, sillería en fuga, zócalo de madera, suelo de losas, alfombra, antorcha, placa y telarañas. Se añaden los degradados `pasHaze` y `pasVig`, que faltaban.
- Cinco puertas: `puerta7` → 6 (llave Bombus Rostomellaris), `p_vieja7` → 8, `p_roja7` → 9, `p_prohib7` → 10 (llave Luz) y `p_gris7` → 15.
- La puerta gigante y la gris van en el muro del fondo; las tres laterales se adosan al muro izquierdo en x=80, 300 y 490.
- `renderPasilloDoor7`: proyección oblicua real para las tres laterales. La altura es proporcional a `(760−x)`, la jamba lejana se acorta, el arco se estrecha hacia la fuga y el nicho se genera con la misma proyección que la hoja. Las jambas quedan verticales y el umbral sigue la línea del suelo (desviación ≤0,05 px).
- Escala derivada de la sillería: la clave de las cuatro puertas normales queda 0,8–1,9 px por debajo de la tercera línea separadora contada desde el suelo (x=80, 300 y 490; la gris en el muro del fondo). La puerta gigante se reduce a 1,34 para no invadir la moldura superior.
- Hoja y nicho comparten proyección: 2 px de revelado lateral y superior, 1,6 px abajo; plintos, bloques de arranque, clave y umbral escalonado; sombra exterior reducida para que el vano se lea embutido en el muro.
- Antorcha reducida a escala 1,0 y soporte a 0,95.

**Verificación (25/11/2026).**
- Visor vivo: 1 091 nodos y 25 animaciones SMIL; 0 errores de consola, 0 `NaN`, 0 `undefined`, 0 IDs duplicados y 0 referencias `url(#…)` rotas.
- Claves a 420,0 / 381,3 / 347,7 frente a la tercera hilada en 418,11 / 379,89 / 346,89 (x=80/300/490).
- Render `ROOMRENDER/07_pasillo.png` (900×600, 407 038 bytes).

**Siguiente:** la 7 queda cerrada. Se sigue el BFS con la hab. 31 (un pasillo del Laberinto).

### 29 Antesala del Laberinto: hogar, puertas encadenadas y Dédalo sentado (24/11/2026)

**Nuevo artefacto.** Se crea `Fortaleza_I_17.html` como copia de trabajo de `I_16`; `I_16` se conserva intacto.

**Antesala del Laberinto (hab. 28).**
- Fondo dedicado `antesala`: bóveda de cañón, hogar de sillería, alfombra laberíntica, tapices, candil, sillón, velador y tres nichos; el nicho derecho, más pequeño, oculta las puertas de madera y negra.
- Hogar: fuego con tres lenguas traseras, tres medias, tres corazones y núcleo; morphing de `d`, brasas, chispas y humo; conjunto escalado al 70 %, duraciones acortadas un 25–30 % y parpadeo de conjunto de 0,85 s.
- Puerta verde: vano abierto con corredor en penumbra, arco lejano, suelo en fuga, emblema, bisagras y tirador; la hoja estrecha se pliega contra la jamba izquierda siguiendo el arco del nicho, con 2 px de revelado.
- Columna de Cristal: basa escalonada, fuste facetado y corona de tres astillas; al romperla con `Antorcha 3` revela `p_madera28`; esta se rompe con `Martillo` y revela `p_negra28`, que conduce a la hab. 50. La puerta verde lleva a la 31 y la puerta a la 27. Las tres puntas emiten destellos de cuatro rayos con intervalos irregulares de 5–20 s.
- Sillón con capitoné, alas, brazos, tachuelas, patas y manta con laberinto; candil colgado más bajo (aro a `y=150`), con anclaje al techo, cadenas alargadas, aro calado con volutas, pinjantes y cinco velas animadas.
- Crunch: troll pálido y rechoncho, casi todo boca; orejas desgarradas, ojos saltones con parpadeo, hocico ancho con anilla dorada, dientes irregulares, lengua sacada que cubre los dientes inferiores y centrales (los superiores quedan por delante), baba animada y grillete. La boca se cierra y abre con pausas aleatorias de 10–60 s entre ciclos.
- Dédalo: sentado en el suelo, sin plano y sin vendajes; chiton griego claro con greca, himation azul del hombro izquierdo al regazo, fíbula dorada, mano izquierda en el regazo y derecha sujetando la herida; desgarro abierto en el costado con sangre en el chiton y en el suelo. Cabecea con intervalos aleatorios de 6–25 s (ciclo de 90 s) y un reguero de gotas de sangre llega desde el umbral de la puerta verde hasta él.

**Verificación (24/11/2026).**
- Visor vivo: 1 753 nodos y 83 animaciones SMIL; 0 errores de consola, 0 `NaN`, 0 `undefined`, 0 IDs duplicados y 0 referencias `url(#…)` rotas. Cabeceo con 22 valores/22 `keyTimes`; boca con 26/26 y pausas de 17, 16, 45, 26, 45 y 31 s (dentro de 10–60 s); tres destellos de punta con 32/32 y fases de −7, −31 y −58 s.
- Cadena probada en el iframe: columna → madera → negra → hab. 50; verde → 31; puerta → 27.
- Render `ROOMRENDER/28_antesala.png` (900×600, 301 699 bytes).

**Siguiente:** la 28 queda cerrada. Se sigue el BFS con la hab. 7 (Pasillo).

### 28 Rediseño de interfaz y objetos dejados en el suelo (22/11/2026)

**Nuevo artefacto.** Se crea `Fortaleza_I_16.html` como copia de trabajo de `I_15`; `I_15` se conserva intacto.

**Panel de la sala.**
- Se elimina la cabecera con el nombre de la habitación: la imagen sube y ocupa ese espacio.
- El pie crece (`min-height:96px`, `max-height:160px`; 96/130 en pantallas estrechas) y muestra primero «Usted se encuentra en …» en negrita, con el mismo registro que el diario, y debajo la descripción de la sala. Si desborda, tiene barra de desplazamiento fina.
- La botonera de acciones (`mirar`, `ir`, `coger`, `dejar`, etc.) se traslada del pie del diario al pie del panel de la sala, justo debajo de la descripción. La entrada de texto queda como único control bajo el diario.

**Pertenencias.**
- El inventario muestra únicamente los objetos que lleva el jugador (`G.bag`), nunca todos los objetos de la sala.
- Un objeto por fila; cada pertenencia se dibuja con su sprite SVG real a 88 px (84 px en diseño estrecho), ajustado a su caja `getBBox()` y con los identificadores locales aislados para evitar colisiones.
- Hover/foco: borde ámbar, brillo y tooltip con el nombre; clic: registra la descripción del objeto en el diario; Enter/Espacio también lo examinan.
- Barra de desplazamiento vertical cuando hay más pertenencias de las que caben y estado vacío «Vacío».

**Objetos dejados en el suelo.**
- `cmdTake` borra la posición de caída y `cmdDrop` calcula una nueva antes de devolver el objeto a la sala.
- Cada objeto recibe `_dropPos`, que `getPos()` prioriza sobre `POSITIONS` y `autoPos()`.
- La posición se calcula con la caja real del sprite, una línea de suelo por habitación (`DROP_FLOOR_Y`) y una búsqueda de hueco con separación mínima; si el lote no cabe, se reduce la escala del conjunto y se reintenta, de modo que `dejar todo` tampoco apila objetos.
- Los objetos dejados proyectan sombra de contacto calculada desde su propia caja y apoyan el borde inferior en la línea del suelo.
- `_dropPos` se serializa con la partida: guardar/cargar conserva la colocación.

**Diseño adaptable.** Los breakpoints usan `minmax(0,3fr) minmax(0,1fr)` para que el inventario no colapse el panel de la sala; en pantallas estrechas la sala conserva su altura y el inventario mantiene una sola columna con scroll.

**Documentación.** `CHANGELOG.md` queda ordenado de la entrada más reciente a la más antigua (10.28 → 10.1); README, informe de continuidad y guía de diseño apuntan a `Fortaleza_I_16.html`.

**Verificación (22/11/2026):**
- Barrido de las 50 habitaciones: 0 errores de consola, 0 `NaN`/`undefined`, 0 IDs duplicados y 984 animaciones SMIL; única referencia preexistente rota `woodGrad` en la hab. 11.
- Inventario con las 49 cosas recogibles del juego: 49 iconos con tamaño, 0 cajas vacías, 0 IDs duplicados y 0 animaciones SMIL dentro de los iconos; desbordamiento con barra vertical.
- Dejar objetos en las habs. 1, 2, 5, 12 y 27: todos con el borde inferior sobre la línea del suelo, sin solapes entre sí ni con los objetos de la sala.
- `dejar todo` con las 49 cosas del juego en la hab. 1: 0 solapes; el lote se reduce de escala de forma global para caber.
- Guardar, recoger, volver a dejar y cargar: `_dropPos` se conserva y `POSITIONS[1].maza` no pisa la posición de caída.

### 27 Cuarto de espejos: damero en fuga, tres candelabros y portal del espejo (22/11/2026)

**Cuarto de espejos (hab. 5).**
- Fondo y primer plano dedicados `espejos`: paneles de espejo con marcos, reflejos, grietas, arco de la escalera tras cristal, gran marco del espejo opaco, mesa auxiliar, candelabros de pie, polvo, brillos y viñeta.
- Damero central en perspectiva: borde lejano `x=377–523` en `y=470`, alineado con el vano de la escalera (`378,6–521,4`); borde cercano `x=18–882` en `y=600`; seis filas y 12 columnas en fuga. Se elimina el patrón comprimido que convergía en un punto y las elipses de reflejo que oscurecían las baldosas.
- Tres candelabros colgantes equidistantes en `x=225`, `450` y `675`, a la misma altura (`cy=132`), con cinco llamas animadas cada uno (15 llamas) y roseta de techo luminosa: la central mantiene el óvalo grande (88×26) y las dos de los extremos repiten el modelo a escala algo menor (78×24, anillos 60×16 y 52×12), de modo que las tres iluminan el techo.
- Reflejos de los espejos laterales en el suelo: cada haz nace en el pie del espejo y se abre hacia el lado, en ángulo desde el candelabro de techo más próximo; ya no caen verticales.
- Escalera tras cristal: `escalera5` en `x=450`, `y=354.5`, escala 2,1; base en `y=470`, ancho 378,6–521,4 y 1,6 px de revelado a cada lado.
- Espejo opaco con silueta, grietas y reflejos; al romperlo con el Hueso de gato aparece `p_oculta5` en el marco, que conduce a la hab. 14 y sincroniza `p_oculta14`.
- Hueso de gato rediseñado sobre la mesa auxiliar del fondo, centrado en `x=612`, `y≈494,7`.

**Verificación.** 986 nodos y 134 animaciones SMIL en el render final; 0 errores de consola, 0 `NaN`, 0 `undefined`, 0 IDs duplicados y 0 referencias `url(#…)` rotas. Pruebas reales en el visor: parser (`ir escalera` cerrada → OUCH; `abrir escalera respondiendo treinta y nueve` abre la escalera y la inversa de la hab. 3; `coger hueso de gato`; `romper espejo con hueso de gato`; `mirar espejo`), guardado/carga desde estado limpio y desde estado avanzado (restaura inventario, objetos, puertas y sala), clic en `p_oculta5` (cambia a la hab. 14 y abre `p_oculta14`) y timeline SMIL (la opacidad de una llama pasa de 0,55 a 0,797 al avanzar 1,7 s). Geometría comprobada: damero 377–523 en `y=470` (12 baldosas), puerta 378,6–521,4 con base en 470 y rosetas en 225/450/675. Render `ROOMRENDER/05_espejos.png` (420 159 bytes, 900×600).

**Siguiente:** la habitación 5 queda cerrada. La 28 sigue aparcada; confirmar la próxima sala antes de abrirla.

### 26 Cierre visual del Puente de mármol: profundidad, desgaste y capas (22/11/2026)

**Puente de mármol (hab. 27).**
- Acceso fortificado: casa de guardia, puerta de bronce ajustada a su vano, posternín secreto y nicho de la puerta oculta; los umbrales de la puerta secreta y de la de bronce apoyan sobre el primer escalón (546 y 342), sin fondo oscuro sobresaliente.
- Tablero y delantal de mármol en perspectiva, con rosa de los vientos, juntas, reflejos y un desgaste visible: grietas, esquinas desconchadas, manchas, roces y polvo. El desgaste queda recortado por `brgDeckClip` y `brgApronClip`, de modo que no invade balaustres, escalones ni rocas.
- Nubes animadas con la misma deriva parallax que la habitación 1 (4 lejanas + 5 cercanas) y niebla en los laterales y bajo el puente.
- Acantilado lejano a todo el ancho tras el puente, con gradiente `brgFarCliff`. La oscuridad crece con la distancia: el suelo cercano conserva su tono, las laderas laterales son más oscuras, la pared rocosa opuesta es más oscura todavía y las montañas lejanas quedan casi negras (`#040207`) como siluetas contra el cielo.
- Se rebaja la niebla lateral para que no aclare la pared lejana y se añade roca de cimentación a ambos lados de los escalones, cerrando los huecos negros bajo la puerta.
- El pilar roto que ancla la telaraña se dibuja en el grupo de primer plano, después del tablero, el delantal y las rocas de cimentación: queda por delante de las rocas bajo la puerta, no por detrás.

**Verificación.** 1288 nodos y 64 animaciones SMIL en la captura final; 0 errores de consola, 0 `NaN`, 0 `undefined`, 0 IDs duplicados y 0 referencias `url(#…)` rotas. Pruebas reales en el visor: parser (`ir`, `coger`, `mirar`), guardado/carga con inventario y sala visitada, clic sobre la puerta de bronce (abre, cambia a la 28 y sincroniza la puerta inversa `p28`), clic sobre el posternín con antorcha (abre y cambia a la 1 sin morir) y timeline SMIL (la nube se desplaza de `cx=450` a `cx=517,33` al avanzar 10 s). Render `ROOMRENDER/27_puente.png` (461 926 bytes, 900×600).

**Siguiente:** la habitación 27 queda cerrada. La 28 sigue aparcada; confirmar la próxima sala antes de abrirla.

### 25 Puertas en el Patio, nueva regla de nichos en los Baños y guía de diseño (20/11/2026)

**Patio interior (hab. 4): puertas y umbrales.**
- La base del marco de las puertas azul y verde baja de 459,5 a **472**, la cota de la sillería y los plintos del patio; jambas, sombras y plintos se prolongan hasta la nueva base.
- Las puertas se mueven a `y=405.36` (base 472) y el umbral de piedra queda **dentro** de cada hornacina, de 468 a 472 (`x=112–218` y `x=682–788`).
- Se eliminan las losas de umbral del primer plano que se sumaban al umbral del sprite y tapaban la hoja.
- Verificación: 657 nodos, 11 animaciones SMIL, 0 errores, 0 `NaN`, 0 IDs duplicados y 0 referencias rotas; hoja hasta 467,58, umbral 467,58–472 y base 472. Render `ROOMRENDER/04_patio_interior.png` (473 697 bytes).

**Baños de la Bestia (hab. 12): primera aplicación de la regla de hoja y nicho.**
- Nueva regla: la hoja llena el marco, el nicho se adapta a su tamaño y forma y no hay superposiciones; el umbral queda dentro del vano y su canto inferior en la línea de apoyo.
- Se sustituye el marco rectangular del sprite (que cruzaba el arco de piedra y dejaba franjas oscuras) por una **hoja arqueada propia** (`renderGreenDoor12`): semiancho local 29,03, base 36,65, arranque −22,71 y clave −39,48.
- El nicho se reconstruye como **vano arqueado a medida**: hueco `x=52–144`, arco 326–354, base 450; jambas fuera (`40–52` y `144–156`), arco exterior 302–354 y clave 300–312.
- Umbral de piedra dentro del hueco, 446–450; hoja de 328 a 446; revelado de 1 px a los lados y 2 px en la clave. Se retiran la línea interior del arco, la clave dentro del vano y los peldaños bajo el suelo.
- Verificación: 1179 nodos, 148 animaciones SMIL, 0 errores, 0 `NaN`, 0 IDs duplicados y 0 referencias rotas; geometría comprobada (hoja 53–143 × 328–446, nicho 52–144 × 326–450). Render `ROOMRENDER/12_banos.png` (455 960 bytes).

**Renders refrescados.** Se regeneran `01_exterior.png`, `02_recepcion.png`, `04_patio_interior.png`, `06_biblioteca.png` y `12_banos.png` a 900×600 tras los cambios, con validación limpia en cada captura.

**Documentación.**
- Se crea `DOCwork/GUIA_DISENO.md` como **referencia única** de diseño: capas, regla de puertas/vanos/hornacinas, fórmulas de base, tabla de líneas de apoyo, construcción de vanos, sombras, SMIL, renders, revisión, errores frecuentes y checklist.
- `README.md`, `DOCwork/TAREAS_VISUALES.md` y `DOCwork/REPORTE CONTINUACION.md` dejan de duplicar las reglas de puertas y pasan a remitir a la guía; se actualizan los nombres de render a `ROOMRENDER/<nn>_<slug>.png` y el estado de las habitaciones cerradas.

**Siguiente:** aplicar la nueva regla de hoja y nicho habitación por habitación, empezando por la 13 (Jardín). La 28 sigue aparcada.

### 24 Sala de juegos: puertas, nichos y molduras (20/11/2026)

**Puertas laterales (hab. 3).** Los vanos viejos (346–490) eran más bajos que las puertas y estas se comían los paneles. Se reconstruyen como portales completos:
- Vano interior 300–470 (124 × 170), con fondo oscuro propio; arquitrabe de madera de 6 px, pedestales en la base y frontón curvo con clave integrada.
- Puertas negra y azul a `x=155/745`, `y=395.5`, escala 1,9: caja local 60,2 × 87,6 → 114,4 × 166,4; el canto inferior del umbral cae en 470 y el umbral de piedra va de 470 a 477.
- El marco de estas dos puertas se tiñe de madera (`#4a3220`) para casar con el zócalo y las molduras del salón, en lugar del gris piedra global.

**Hornacina central y escalera.**
- El arco central sube de 282/293 a 270/281, con una segunda moldura y pedestales en las jambas; los peldaños siguen en 470–480, 480–490 y 490–498.
- La escalera sube de `y=415` a `y=387.5` (base 55 × 1,5 = 82,5; 387,5 + 82,5 = 470) y queda apoyada en el primer peldaño; su remate superior encaja bajo el arco sin tapar la clave.
- La inscripción sube de `y=254` a `y=234` para dejar 9 px de aire sobre el arco.

**Verificación (20/11/2026):**
- Visor SVG vivo: 966 nodos, 63 animaciones SMIL, 0 errores de consola, 0 `NaN`/`undefined`, 0 IDs duplicados y 0 referencias `url(#…)` rotas.
- Barrido de píxeles: puertas laterales en `x=145/155/745`: hoja hasta 465, umbral 465–470, losa de umbral 470–477 y suelo desde 478. Escalera en `x=450`: base 470, peldaños 470–480, 480–490 y 490–498.
- Render `ROOMRENDER/03_sala_de_juegos.png` (900×600, 311 927 bytes).

**Siguiente:** regenerar los renders 01, 02, 04, 06 y 12 con el umbral global actualizado; después crear `DOCwork/GUIA_DISENO.md` y dejar solo referencias en los demás documentos. La 28 sigue aparcada.

### 23 Almacenes de la Fortaleza (20/11/2026)

**Hab. 23 (Almacenes).** Rediseño completo con renderer propio `almacenes` en lugar del fondo genérico `interior`:
- Sillería irregular en tonos fríos, viga superior, humedad, losas de suelo, dos hornacinas de arco rebajado centradas en `x=160` y `x=740` (arco 358–470) con umbral de piedra 470–477.
- Puertas de madera y verde a `x=160/740`, `y=419.04`, escala 1,3: el canto inferior del umbral del sprite queda en 470, sobre el umbral de piedra, sin fondo oscuro sobresaliente.
- Atrezzo de despensa: estanterías con vasijas, seis piezas de carne colgada, lámpara, mesa de despiece con cuchilla y cuenco, barriles, cajas, cadáver cubierto con charco, polvo, moscas, niebla baja y telarañas. Hacha mural en `x=614, y=356`; ratón en `x=600, y=554` con sombra de contacto propia.

**Renders.** Nueva convención de nombres con el número de habitación delante: `ROOMRENDER/<nn>_<nombre>.png` (por ejemplo `14_alcoba.png`). Se renombran los renders actuales (`01_exterior`, `02_recepcion`, `03_sala_de_juegos`, `04_patio_interior`, `06_biblioteca`, `12_banos`, `13_jardin`, `14_alcoba`, `15_infusiones`, `16_calabozos`, `27_puente`) y se añade `23_almacenes.png`. Los renders antiguos con nombres largos se conservan en `ROOMRENDER/_anteriores/`.

**Verificación (20/11/2026):**
- Visor SVG vivo: 1439 nodos, 67 animaciones SMIL, 0 errores de consola, 0 `NaN`/`undefined`, 0 IDs duplicados y 0 referencias `url(#…)` rotas.
- Puertas: caja local 55,6 × 83,1 a escala 1,3; el canto inferior del umbral cae exactamente en 470, dentro de hornacinas cuyo vano termina en 470 y sobre el umbral de piedra 470–477.
- Render `ROOMRENDER/23_almacenes.png` (900×600).

**Siguiente:** corrección completa de puertas, posiciones, nichos y molduras de la Sala de juegos (hab. 3). La 28 sigue aparcada.

### 22 Puertas al suelo y vanos sincronizados (20/11/2026)

**Puertas.** Segundo pase sobre las salas ya rediseñadas para que la hoja apoye en el suelo y el vano de la pared se mueva con ella:
- La base del sprite queda en el umbral local (39,2 × escala; 35 × escala en las puertas especiales); la hoja ya no flota ni deja un hueco negro bajo el marco.
- El marco de obra mantiene relleno transparente, jambas, dintel y umbral de piedra; se elimina cualquier placa o respaldo oscuro que sobresalga sobre la pared.
- Al desplazar una puerta se desplaza también su vano/arco, con el fondo oscuro propio del hueco recortando la hoja.
- Hab. 1: puerta principal sobre el primer escalón (base 532; escalón 532–542) y suelo general en 540. Exterior pulido y niebla baja un 50 % más densa.
- Hab. 2: puertas al suelo; retrato detrás del candelabro (lámpara colosal movida a `FOREGROUNDS.recepcion`) y bandera roja a `x=692..768`, `y=102..262`, con varilla en `686..774` y el borde derecho en la columna.
- Hab. 3: puertas negra y azul a `y=395.5` (base 470), dentro de sus vanos.
- Hab. 4: puertas azul y verde verificadas sobre el umbral de piedra.
- Hab. 6: puerta verde a `y=403.4`; puerta gigante a `y=323`, con el arco subido y los escalones en 470/478/488; sin hueco bajo las hojas.
- Hab. 12: puerta verde a `y=389.2` (base 450, borde del agua); el arco de la hornacina recorta la hoja sin dejar franja negra sobre la pared.
- Hab. 13: las cinco puertas suben a `y=393.2` (amarilla `389.3`, escala 1,6) para que el canto inferior del umbral del sprite (39,2 × escala) descanse sobre la moldura larga del zócalo (base 452). Se añade topiaria de boj recortada en ambos parterres: conos en `x=96/804` y bolas en `x=200/700`, con sombra, tronco, pisos de poda y textura de hoja.
- Umbral común: se deja una sola moldura fina (2,6 unidades) pegada al canto inferior de la hoja; la hoja se prolonga 3 unidades hasta ella. El canto inferior del umbral sigue en 39,2 local, de modo que la alineación con suelo, escalones o molduras se mide siempre en ese borde.
- Hab. 14: puerta azul a `y=416.7` (base 470, unión pared-suelo). La puerta oculta de cristal baja a escala 1,68 y `y=411.2` (base 470); su hornacina se recorta de 352–494 a 352–470, con el umbral en 464–474 y el resplandor reajustado. Ambas quedan a la misma cota.
- Hab. 15: puertas gris y amarilla suben a `y=386.9` (base 470, unión pared-suelo). Las dos hornacinas se recortan de 472 a 470 y el trazo interior de 470 a 468 para que el vano termine en la misma línea.
- Hab. 16: la puerta de hierro sube a `y=400` (base 470, unión pared-suelo); la hornacina se recorta de 476 a 470 y el umbral de piedra queda como escalón visible de 8 px, sin fondo oscuro. El charco se prolonga con una lengua de agua y una película húmeda desde `x=468` hasta el charco (`x=616`), con ondas y la rejilla por encima. El esqueleto recibe sombra de contacto doble, juntas sombreadas, grietas y brillos; el talismán de aire gana un halo tenue, pliegues y puntas deshilachadas.
- Hab. 27: la puerta secreta sube a `y=499` (base 546, sobre el primer escalón) y la puerta de bronce a `y=296.9` (base 342, sobre el escalón del arco). Repaso general: remate de luz lunar en balaustres y arcos, reflejo frío en el tablero, grietas en el pilar roto, desconchones en las losas y dos jirones de niebla animados sobre el puente.

**Verificación (20/11/2026):**
- Hab. 1: 780 nodos; hab. 2: 464; hab. 3: 929; hab. 6: 2622; hab. 12: 1185; hab. 13: 1295; hab. 14: 2595; hab. 15: 2326; hab. 16: 2569; hab. 27: 759. Todas con 0 errores de consola, 0 `NaN`/`undefined`, 0 IDs duplicados y 0 referencias rotas.
- Hab. 4: 664 nodos, sin errores; las dos puertas encajan en el vano de 97 × 150.
- Hab. 13: barrido de píxeles en la puerta verde: hoja hasta 448, umbral fino 449–451, canto inferior 452, zócalo 453–456 y losas desde 457; sin hueco entre hoja y umbral.
- Hab. 14: barrido de píxeles en x=150 y x=765: el umbral/frame termina en 469–470 y el suelo empieza en 470; ambas puertas comparten cota.
- Hab. 15: barrido de píxeles en x=76 y x=824: hoja hasta 462, umbral 465–469 y suelo desde 470; sin fondo oscuro bajo el umbral.
- Hab. 16: barrido de píxeles en x=750: hoja hasta 469, umbral de piedra 470–477 (escalón) y losas desde 478; la base del sprite coincide con la unión pared-suelo.
- Hab. 27: barrido de píxeles en x=450 (bronce): umbral hasta 341, escalón 343–346 y peldaño siguiente desde 347. En x=150 (secreta): umbral hasta 546, escalón 547–554 y peldaño siguiente desde 555.
- Renders actualizados: `exterior.png`, `recepcion.png`, `sala_de_juegos.png`, `patio_interior.png`, `biblioteca.png`, `banos.png`, `jardin.png`, `alcoba.png`, `infusiones.png`, `calabozos.png` y `puente.png` (900×600).
- No se modificaron guardado/carga, parser, sincronización de puertas ni animaciones SMIL.

**Siguiente:** arbustos y puertas del Jardín interior (hab. 13), puertas de la Alcoba (14) y de Infusiones (15), esqueleto/charco/talismán y puerta de hierro de los Calabozos (16), repaso del Puente de Mármol (27) y rediseño de Almacenes (23). La 28 sigue aparcada.

### 21 Troll, agua de la Bestia y suelos en perspectiva (20/11/2026)

**Baños de la Bestia (hab. 12).**
- El Troll se desplaza 43 px a la izquierda: de x=708 a x=665, a escala 1,9, para despejar la puerta y el surtidor.
- El chorro que cae de la boca de la Bestia gana vetas de agua en movimiento (stroke-dashoffset) y tres gotas que caen hasta la taza.
- Los dos desbordamientos de la taza dejan de ser un simple parpadeo: cada uno emite dos gotas con caída y una onda de impacto que se abre en el suelo.

**Sala de infusiones (hab. 15).** El suelo de tablas se sustituye por losas de piedra en perspectiva de un punto (pY=80, pX=450, 9 columnas, 8 filas). Cada losa lleva tono propio, manchas de humedad, musgo en la junta inferior, grietas ocasionales y juntas iluminadas; se añaden grietas largas que cruzan varias losas y polvo en las juntas. Total: 74 polígonos de suelo.

**Alcoba de la doncella (hab. 14).** Mismo sistema de losas en perspectiva (8 columnas, 8 filas, 68 polígonos) con desgaste, humedad, musgo y grietas. Se elimina el grupo de juntas fijas antiguas que se superponía al suelo nuevo.

**Verificación (20/11/2026):**
- Hab. 12: 1184 nodos, 148 animaciones SMIL, 0 errores de consola, 0 NaN/undefined, 0 IDs duplicados y 0 referencias rotas. Render ROOMRENDER/banos.png.
- Hab. 15: 2324 nodos, 74 polígonos de suelo, 0 errores, 0 NaN, 0 IDs duplicados y 0 referencias rotas. Render ROOMRENDER/infusiones.png.
- Hab. 14: 2594 nodos, 68 polígonos de suelo, 0 errores, 0 NaN, 0 IDs duplicados, 0 referencias rotas y sin juntas antiguas. Render ROOMRENDER/alcoba.png.
- Servidor estático de 8780 y servicio de captura de 8767 reiniciados tras caídas; el segundo vuelve a enviar cabeceras CORS.

**Siguiente:** escoba del Salón de juegos (hab. 3), exterior de la fortaleza (hab. 1), regenerar los renders de las salas con puertas cambiadas (1, 2, 3, 6, 13, 14 y 27) y continuar con la habitación 23 (Almacenes).

### 20 Marco de puertas y limpieza del Patio (20/11/2026)

**Puertas a sus marcos.** Se rediseñó el marco común de 
enderDoorSprite para que la hoja se ajuste al vano:
- La hoja ocupa ahora todo el hueco interior. Antes quedaba metida 3 unidades con un halo negro y un borde grueso del color de la puerta, lo que la hacía parecer un cuadro dentro de un arco.
- El marco de obra (jambas, dintel con moldura y umbral) se dibuja por fuera de la hoja y se aplica en todas las escalas; antes solo existía a partir de 1,5.
- En las puertas grandes el arco se estrecha (jambas 6,5 y dintel 11 unidades) para que la hoja llene el hueco.
- Hab. 4: las dos puertas del Patio pasan a escala 1,7 y se centran en y=408 para apoyar en el umbral de piedra.

**Patio interior (hab. 4).** Se elimina la rama alta que cruzaba por encima de la luna, con sus dos ramillas colgantes; el farol pasa a colgar de un cable vertical discreto.

**Requisito de rediseño.** El ajuste de la hoja a su marco queda escrito como obligatorio en README.md (comprobaciones y convenciones) y en REPORTE CONTINUACION.md (§7.5 y §9), y se repasará en todas las salas ya rediseñadas: 1, 2, 3, 4, 6, 12, 13, 14, 15, 16 y 27.

**Verificación (20/11/2026):**
- Visor SVG vivo: hab. 4 con 664 nodos, 0 errores de consola, 0 NaN/undefined, 0 IDs duplicados y 0 referencias rotas.
- Puertas del Patio: caja local 60,2 × 87,6 a escala 1,7 → 102 × 149 unidades; encajan en el vano de 97 × 150 y apoyan en el umbral.
- Render actualizado en ROOMRENDER/patio_interior.png (900×600).
- Servidor estático movido a 8780 (8772 volvió a dar «Empty reply from server»).

**Siguiente:** repasar las puertas de 1, 2, 3, 6, 12, 13, 14, 15, 16 y 27; después el suelo de la Alcoba, el exterior, la escoba, los chorros de la Bestia y las losas de infusiones.

### 19 Aceleración de las gotas en todas las habitaciones (19/11/2026)

**Objetivo:** duplicar la velocidad de las gotas que caen, con sus ondas de impacto, en todas las habitaciones donde existan. La gotera de la bóveda de la hab. 16 ya se había acelerado a 2,4 s al cerrar `I_14` y no se toca en esta entrada.

**Cambios aplicados en `Fortaleza_I_15.html`:**
- Paraguas (sprite de la hab. 16): 2,8 s → 1,4 s.
- Hermes (hab. 4): 2,4 / 3,1 / 2,7 s → 1,2 / 1,55 / 1,35 s.
- Baños de la Bestia (hab. 12): goteras 4,8 / 3,9 / 5,6 / 4,4 s → 2,4 / 1,95 / 2,8 / 2,2 s, con sus ondas al mismo ritmo.
- Alcoba (hab. 14): las cuatro caídas del helper `drop()` 4,6 / 4,6 / 5,4 / 5,4 s → 2,3 / 2,3 / 2,7 / 2,7 s, con sus ondas.
- Alcoba, gota en primer plano: 6,2 s → 3,1 s, incluida su onda.
- Los `begin` se reajustaron a la mitad para conservar el desfase original entre gotas y que no caigan sincronizadas.

**Verificación (19/11/2026):**
- Visor SVG vivo: habs. 4, 12, 14 y 16 renderizan con animaciones; 0 errores de consola, 0 `NaN`/`undefined`, 0 IDs duplicados, 0 referencias rotas.
- Duraciones comprobadas en el SVG renderizado: Hermes 1,2/1,55/1,35 s; Baños 2,4/1,95/2,8/2,2 s con ondas; Alcoba 2,3/2,3/2,7/2,7 s más la gota de 3,1 s; paraguas 1,4 s.
- Barrido de las 50 habitaciones sobre `I_15`: las 50 renderizan, 0 errores de consola, 0 `NaN`/`undefined`, 0 IDs duplicados; única referencia preexistente rota `woodGrad` en `ariete` (hab. 11).
- No se modificaron guardado/carga, parser, sincronización de puertas ni el talismán de la hab. 16.

**Siguiente:** las gotas quedan cerradas. Siguen las tareas pendientes acordadas —fuente del Jardín con agua animada y ondas, ajuste de puertas a sus marcos, perspectiva del suelo de la princesa, exterior de la fortaleza, escoba del salón de juegos, chorros de la Bestia y losas de infusiones— y después la habitación 23 (Almacenes). La 28 sigue aparcada.

### 18 Cierre del hito I_14 — Calabozos (habitación 16, 19/11/2026)

**Versionado:** `Fortaleza_I_14.html` se cierra con la hab. 16 terminada y validada. La copia idéntica se archiva en `DONE/Fortaleza_I_14.html` y se crea `Fortaleza_I_15.html` como artefacto de trabajo para las siguientes tareas. Los tres archivos comparten SHA-256 `94FC2C6236C08F0798839F96C42D004634CE319385A644381B10F204399CC307`. Render final 900×600: `ROOMRENDER/calabozos.png` (327 392 bytes). **La hab. 16 queda cerrada.**

**Fondo dedicado `calabozos` (sustituye al genérico `interior` en la hab. 16):**
- Bóveda de cañón baja, sillería húmeda, celda enrejada a la izquierda, reja alta, cadenas, antorchas animadas, paja, rejilla, telarañas, musgo, sales y niebla baja.
- Humedad: grandes manchas que oscurecen la sillería, regueros largos por las juntas y un velo oscuro en la base del muro.
- Suelo de losas en perspectiva de un punto: filas y losas trapezoidales, juntas horizontales y verticales en fuga, vetas, grietas y desgaste.
- Gotera en la bóveda sobre el charco derecho (x≈664): mancha de humedad, gota que se forma y cae hasta el agua, dos gotas desfasadas y reguero tenue por el muro. El charco derecho se ensanchó bajo la gotera y se retiró el charco central.
- Reja alta convertida en **respiradero seco**: sin haz de luz fría, sin agua y sin gotas; solo el hueco enrejado, el alféizar seco y la antigua escorrentía oscurecida y erosionada.
- Vasijas al extremo izquierdo: una entera y otra rota y volcada, con fragmentos y sombra de contacto.
- Paraguas cerrado colgado de la cadena derecha, con caña, puño de bastón, faldón plegado, correa y contera; animación de balanceo suave y sin sombra en el suelo por ser objeto colgante.
- Esqueleto rediseñado como cuerpo caído de costado: cráneo de perfil con mandíbula y dientes, columna con apófisis, escápula, brazo extendido, costillas abiertas sobre cavidad oscura, esternón, pelvis, una pierna extendida y otra flexionada con la rodilla al aire, grillete roto, huesos sueltos, polvo y moho. Paleta de hueso envejecido, más apagada, con sombra de contacto.

**Datos y lógica:** `POSITIONS[16]` actualizado (esqueleto 300,556 A-1.05; paraguas 850,463 A-1.05; talismán 540,347 A-1.5; puerta 750,406 A-2.0); `HANGING_OBJ` incluye `paraguas`; la sombra del esqueleto se ajustó a su nuevo cuerpo. No se modificaron parser, guardado/carga ni sincronización de puertas.

**Verificación (19/11/2026):**
- Captura final `calabozos4` / `ROOMRENDER/calabozos.png`: 2 521 elementos, 45 animaciones SMIL, 900×600, 327 392 bytes; 0 errores de consola, 0 `NaN`/`undefined`, 0 IDs duplicados, 0 referencias `url(#…)` rotas.
- Barrido de las 50 habitaciones: las 50 renderizan, 0 errores de consola, 0 `NaN`/`undefined`, 0 IDs duplicados; única referencia preexistente rota `woodGrad` en `ariete` (hab. 11).
- Cadena Jardín↔Calabozos probada con clic real: 16 → 13 → 16; las puertas inversas quedan sincronizadas.
- Guardado/carga real: `curr=16`, visitadas `[13,16]`, bolsa con `Paraguas`; la carga restaura habitación, bolsa y visitadas.
- La gotera de la bóveda pasa de 4,8 s a 2,4 s (el doble de velocidad), incluida la formación de la gota y las dos caídas.

**Siguiente:** la hab. 16 queda cerrada y aceptada. El artefacto de trabajo es `Fortaleza_I_15.html`; antes de abrir la 23 se aplicará el aumento de velocidad de las gotas en todas las habitaciones que las tengan y se retomarán las tareas pendientes acordadas. Después, la 23 (Almacenes). La 28 sigue aparcada.

### 17 Hito I_13 — Sala de infusiones (habitación 15, 19/11/2026)

**Versionado:** `Fortaleza_I_13.html` fue aceptado por el usuario el 19/11/2026. La copia idéntica se archiva en `DONE/Fortaleza_I_13.html` y se crea `Fortaleza_I_14.html` como artefacto de trabajo para la hab. 16. Los tres archivos comparten SHA-256 `797A55D03F6C9068E97917B69E5CDBE4BC61268213D359D0253B6DCCF841E9AC`. Render final 900×600: `ROOMRENDER/infusiones.png` (339 287 bytes). **La hab. 15 queda cerrada y aceptada.**

**Fondo dedicado `infusiones` (sustituye al genérico `interior` en la hab. 15):**
- Salón de té abandonado: vigas y postes de madera, muro de sillería con papel pintado botánico, humedad, desconchones, musgo, telarañas, platos botánicos y dos puertas encastradas en hornacinas (gris a la izquierda, amarilla a la derecha), con escala 2,12 y 148 px de altura.
- Sala ampliada horizontalmente: postes en x=8/876, máscaras laterales de 8 px, zócalo y piedra hasta 10–890, para reducir los marcos negros.
- Ventanal nocturno: luna con halo radial, estrellas, nubes, colinas, árbol, ciprés, estanque con ondas y cañas; haz de luz azulado y cortinas raídas.
- Candelabro de hierro colgado en x=450: cadena, aro, tres tirantes (se retiraron los seis radios que formaban una telaraña), seis candeleros y seis velas de alturas 32/22/11/4/25/30; cinco encendidas y una consumida, apagada y con humo animado. Balanceo suave.
- Mesas dispersas: 214 (samovar, tazas, plato y vela), 338 (tetera, pan, taza y vela), 492 (bajo el ventanal: tetera negra grande y cenicero) y 812 (mesita baja a la derecha: cenicero y cigarro encendido). La mesa de 492 se subió de y=556 a y=501 para que su superficie quede a la misma altura que la mesa más a la izquierda (214, y=506). Se retiraron las sillas y el taburete volcado.
- La mesa de la arpía (650,578) vive en `FOREGROUNDS.infusiones` con el desayuno (plato, hueso, cubiertos y mantel) y queda por delante del cuerpo.
- Cigarro trasladado a la mesita de 812 (x=812, y=524, escala 0,95), sin tazas ni pan en esa mesa.

**Arpía:**
- Cabeza recoloreada (#7a645a), ojo ciego con catarata bajo el párpado caído, ojo ámbar pequeño, pico corvo, carúncula única colgando de la garganta (sin el lóbulo que parecía una lengua bífida) y cresta rala con raquis tenues.
- Gola de plumas erizadas, babero de lino sucio y deshilachado, alas rotas y asimétricas.
- Manos apoyadas en la mesa: izquierda abierta y derecha sobre un hueso de ave, con garras cortas; se dibujan después de la mesa para que queden visibles sobre el tablero.
- Patas bajo la mesa: tarsos escamosos, dedos y garras entre las patas de la mesa; se dibujan antes de la mesa para que el tablero las ocluya arriba.
- Se eliminó la silla de la arpía para dejar ver las patas.

**Tetera:**
- El helper `teapot` se rediseñó con cuerpo panzudo, base, tapa domada con pomo, pico vertedor curvo y asa de oreja; la tetera de la mesa central es negra (#181816), escala 1,45, y el resto conserva el tintón marrón.

**Herramienta de revisión:**
- `TOOLS/room_viewer.html` muestra cada habitación como **SVG vivo** (no PNG), conserva las animaciones SMIL y se autoactualiza al cambiar el HTML; es el visor permanente de todas las habitaciones. Parámetros: `?room=15&file=Fortaleza_I_14.html`; `R` fuerza la recarga.

**Verificación (19/11/2026):**
- Captura `infusiones11`: 2 199 elementos, 88 animaciones SMIL, 214 605 bytes, 2 puertas; 0 errores de consola, 0 `NaN`/`undefined`, 0 IDs duplicados, 0 referencias `url(#…)` rotas.
- Barrido de las 50 habitaciones: las 50 renderizan, 0 fallos, 0 `NaN`/`undefined`; única referencia preexistente rota `woodGrad` en `ariete` (hab. 11).
- Render 900×600: `ROOMRENDER/infusiones.png` (339 287 bytes), revisado a tamaño completo y con recortes de la arpía, el candelabro y las mesas.
- No se modificaron guardado/carga, parser ni sincronización de puertas.

**Siguiente:** la habitación 15 queda cerrada y aceptada. El artefacto de trabajo es `Fortaleza_I_14.html`; la siguiente habitación del bloque del Jardín es la **16** (Calabozos), luego la 23 (Almacenes). La 28 sigue aparcada.

### 16 Cierre documental del hito I_12 (18/11/2026)

- Se crea este `CHANGELOG.md` y se traslada aquí la sección 10 del `REPORTE CONTINUACION.md`.
- El informe de continuidad queda como documento de estado, decisiones y checklist; ya no duplica el historial de cambios.
- El hito I_12 (Alcoba de la doncella, hab. 14) queda cerrado: `DONE/Fortaleza_I_12.html`, render `ROOMRENDER/alcoba.png` y copia de trabajo `Fortaleza_I_13.html` con el mismo SHA-256.

### 15 Hito I_12 — Alcoba de la doncella (habitación 14)

**Versionado:** `Fortaleza_I_12.html` fue aceptado por el usuario el 18/11/2026. La copia idéntica se archiva en `DONE/Fortaleza_I_12.html` y se crea `Fortaleza_I_13.html` como artefacto de trabajo para la hab. 15. Los tres archivos comparten SHA-256 `309C0086CE50E4D8959E738C40FAFEF6784D70949A81BB7F7026ABA1879F04F5` en el cierre. Render final 900×600: `ROOMRENDER/alcoba.png` (387 821 bytes).

**Fondo dedicado `alcoba` (sustituye al genérico `interior` en la hab. 14):**
- Cámara abovedada de sillería con nervios, pilastras, zócalo, humedad, musgo y telarañas; lámpara central con haz cálido y candelero.
- Muro izquierdo con la hornacina de la puerta azul, el altar del corazón, el rosario, la cruz, el cuadro pintado de negro, la miniatura ovalada y el candelero de pared.
- Tocador de la doncella con espejo ovalado, banqueta, frascos, peine y cajones; alfombra de entrada azulada y gastada; segunda alfombra raída a los pies del lecho.

**Lecho con dosel y escaparate:**
- Cama de dosel bajo (tester a y≈400) con postes torneados, cabecero acolchado, almohadas de lino rectangulares, colcha granate, manta clara al pie, libro de horas, cortinas laterales recogidas, ligas, borlas y farolillo con llama SMIL. Se estrechó un 4 % para dejar aire entre el dosel y la puerta oculta.
- Escaparate dorado al centro-izquierda del lecho (x=500, escala 1.5), con hornacina propia y brillo dorado.
- Puerta oculta de cristal a la derecha (x=765, escala 1.72), en su hornacina con brillo frío; una cortina de terciopelo frío (gradiente `alcWallCurtainG`) la vela parcialmente, con barra, anillas, liga, borla y humedad. La guirnalda de rosas secas queda sobre el espejo. La cortina está en `FOREGROUNDS.alcoba` con `pointer-events="none"` para no bloquear el clic de la puerta.

**Posiciones (`POSITIONS[14]`):** `p_azul14 150,420 ×1.36`; `p_oculta14 765,430 ×1.72`; `escaparate14 500,430 ×1.5`; `cuadro 300,358 ×1.9`; `corazon 300,480 ×1.3`; `doncella 598,532 ×1.9`.

**Puerta y paleta:** la puerta azul de la Alcoba usa un override local `#4a6578` (azul más oscuro y húmedo) en `renderDoorSprite`, sin alterar la paleta global de `doorColor()`. La puerta conserva el desgaste, los regueros y el verdín del resto de la fortaleza.

**Verificación (18/11/2026):**
- Captura final `alcoba_final`: 2 433 elementos, 97 animaciones SMIL, 232 428 bytes; 0 errores de consola, 0 `NaN`/`undefined`, 0 IDs duplicados y 0 referencias `url(#…)` rotas.
- Barrido de las 50 habitaciones: todas renderizan, 0 errores de consola, 0 `NaN`/`undefined`, 0 IDs duplicados; única referencia rota preexistente `woodGrad` en el sprite `ariete` (hab. 11).
- Cadena Jardín↔Alcoba probada con clic real en la puerta: 14 → 13 → 14; las puertas inversas quedan sincronizadas.
- Render final 900×600: `ROOMRENDER/alcoba.png` (387 821 bytes).

**Siguiente:** la habitación 14 queda cerrada y aceptada. El artefacto de trabajo es `Fortaleza_I_13.html`; la siguiente habitación del bloque del Jardín es la **15** (Sala de infusiones), luego 16 (Calabozos) y 23 (Almacenes). La 28 sigue aparcada.

### 14 Hito I_11 — Baños de la Bestia (habitación 12)

**Versionado:** `Fortaleza_I_11.html` fue aceptado por el usuario el 17/11/2026 y se archivó una copia idéntica en `DONE/Fortaleza_I_11.html`. Por indicación expresa del usuario **no se crea `I_12`** ni se continúa con la hab. 14: el artefacto de la raíz queda congelado como versión aceptada. Al reanudar el trabajo se creará `I_12` como copia idéntica y se empezará por la 14.

**Fondo dedicado `banos` (sustituye al genérico `interior` en la hab. 12):**
- Baños colosales abovedados: bóveda de arista con nervios, muro de sillería, columnata de tres profundidades y hornacinas; el estanque ocupa el centro y las basas de las columnas nacen del agua (`400/369/355`).
- Estanque de brocal monumental: losa exterior de `286×102`, agua con reflejos de bóveda, arco, columnas y lámparas, junta de musgo y línea de agua. Se conserva la elipse `cx=465 cy=442 rx=266 ry=90` para que las basas sigan apoyadas en el agua.
- Hornacina de la puerta verde en el muro izquierdo, con jambas, dintel, umbral escalonado, musgo y luz verde tenue.
- Iluminación con halos radiales, lámparas colgantes y viñeta; sin haces.

**Fuente y cabeza de la Bestia:**
- Pedestal, fuste acanalado, collar y taza de piedra con pared frontal; el chorro arranca en la boca (`y≈322`), cae en la taza y desborda por los dos bordes al estanque.
- Cabeza tallada como surtidor: melena de mechones de piedra, cuernos estriados, ojos de macho cabrío con pupila vertical y halo animado, ceño pesado, sigilo en la frente, boca desmesurada con colmillos irregulares, grietas, vetas de humedad y musgo.
- Ondas de impacto: anillos concéntricos y gotas en los dos puntos donde cae el desbordamiento (`351` y `579`), más una onda lenta alrededor del pedestal y salpicaduras en la taza.

**Espejo y Troll:**
- Espejo de pie con marco ovalado de madera y remate; el cristal refleja la escena descrita por el juego: el caballero de espaldas ofreciéndole la bolsa de polvo al Troll, con brillo cálido en la bolsa y reflejos del arco y del agua.
- Troll rediseñado y desaturado a verdes oliva, joroba, brazos largos, verrugas, colmillos y un rictus torcido; escala `1.9` en `708,520`.
- Banco de velas reubicado al frente izquierdo (`x 108–188, y 536–563`), con dos velas y llamas SMIL, para que se lea sobre el pavimento y no se confunda con el brocal.
- Rosa e inscripción apoyadas en el suelo con sombra de contacto; puerta verde con pintura desconchada, madera a la vista y musgo en la base.

**Posiciones (`POSITIONS[12]`):** `p_verde12 98,396 ×1.55`; `rosa 215,520 ×2.0`; `insc12 350,526 ×1.9`; `espejo12 806,456 ×2.4`; `troll 708,520 ×1.9`.

**Puerta y paleta:** la paleta global de `doorColor` no cambia (verde `#5f8769`); **solo** la puerta de la hab. 12 (`p_verde12`) usa un override local a `#4e7059`, un verde salvia más oscuro y envejecido que encaja con la piedra húmeda de los baños. Además, esa puerta añade desconchones de pintura, madera a la vista, vetas y musgo en la base. El override se aplica en `renderDoorSprite` por `id`, de modo que el Jardín aceptado y las demás puertas verdes conservan su color.

**Verificación (17/11/2026):**
- Captura final `banos_n` (con el override local del verde ya aplicado): 1 137 elementos, 125 animaciones SMIL, 106 954 bytes, 0 errores de consola, 0 `NaN`/`undefined`, 0 IDs duplicados, 0 referencias `url(#…)` rotas.
- Override del verde comprobado en el DOM: la puerta de la hab. 12 computa `rgb(78,112,89)` (`#4e7059`) y la del Jardín `rgb(95,135,105)` (`#5f8769`); la paleta global queda intacta.
- Barrido de las 50 habitaciones: todas renderizan, 0 errores de consola, 0 `NaN`/`undefined`, 0 IDs duplicados; única referencia rota preexistente `woodGrad` en el sprite `ariete` (hab. 11).
- Cadena Jardín↔Baños probada con clic real en la puerta: 12 → 13 (el Jardín) → 12 (los Baños); las puertas inversas quedan sincronizadas.
- Guardado/carga real: `curr=12`, visitadas `[12,13]`, bolsa vacía, Troll presente tras `cargar`; instantánea de 40 059 bytes.
- Render final 900×600: `ROOMRENDER/banos.png` (451 408 bytes), con la puerta cerrada en su verde envejecido, el Troll vivo y el espejo con su reflejo.

**Siguiente:** la habitación 12 queda cerrada y aceptada; no se abre `I_12`. Al reanudar: crear `I_12` desde `I_11`, continuar con la **14** (Alcoba de la doncella), luego 15, 16 y 23. La 28 sigue aparcada.

### 13 Decisiones acumuladas para próximas sesiones

Estas reglas se han consolidado a lo largo de los hitos I_3–I_10 y deben respetarse en todas las habitaciones pendientes:

**Iluminación**
- Las lunas solo llevan **halo radial**. Nunca haces, conos ni polígonos de luz que salgan de ellas (corregido en I_7 en el puente y el patio).
- La luz ambiental de las habitaciones se resuelve con halos radiales cálidos o fríos, viñeta y, como mucho, un velo muy tenue; evitar beams rectangulares.
- **Fuego animado obligatorio:** toda antorcha, vela, candelabro, lámpara o brasero debe usar el helper `animatedFlame(x,y,scale,dur,hot,outer)`, que añade llama exterior, núcleo caliente, brasa y halo con SMIL. No usa `id`, así que admite varias instancias por sala; variar duración y desfase para que no parpadeen al unísono. Las antorchas apagadas usan un sprite propio con humo y sin llama (caso `ant6`).

**Sombras**
- Todo objeto no-puerta apoyado en el suelo lleva sombra difusa de contacto (`OBJ_SHADOWS` / `OBJ_SHADOW_DEFAULT`, `renderGroundShadow`).
- Quedan excluidas las puertas (`DOOR_TYPES`), los objetos de pared (`WALL_OBJ_RE`) y los seres colgantes (`HANGING_OBJ`).
- Las sombras se dibujan antes del sprite, con opacidad baja y radios coherentes con la base del objeto. Si el objeto no tiene entrada en `OBJ_SHADOWS`, se usa la sombra automática cuando `pos.y >= 430`; para bases especiales (libro, ciclo, trébol, cedro) se añade entrada explícita.
- La sombra debe verse bajo la base, no flotando: ajustar `y`, `rx`, `ry` y opacidad a la silueta real del sprite.

**Puertas**
- Las puertas usan la paleta gastada/desaturada de `doorColor` (negra `#10101a`, azul `#5f7f9f`, verde `#5f8769`, bronce `#7e6847`, etc.), siempre reconocible en habitaciones oscuras. Excepción local: la puerta verde de los Baños (`p_verde12`) usa `#4e7059` por override en `renderDoorSprite`, sin alterar la paleta global.
- Las puertas encastradas se integran en el muro con jambas, dintel, umbral y moldura; no flotan sobre el fondo.
- Los estados abiertos se sincronizan con `syncAllDoors`/`setDoorOpen`; las puertas bidireccionales mantienen el estado inverso.

**Composición**
- Recorrido **BFS**: se completan todas las puertas de una habitación antes de pasar a las conectadas.
- Composición espacialmente coherente y perspectiva consistente; imaginativa sin sobrediseñar. Cada habitación recibe un fondo dedicado solo si aporta identidad (exterior, patio, recepción, puente, juegos, biblioteca).
- Los fondos con multitud de elementos (por ejemplo, la biblioteca) usan un PRNG determinista con semilla fija para que el render sea reproducible.
- Los objetos interactivos se colocan con `POSITIONS` explícitas cuando la composición lo requiere; el resto usa `autoPos`.
- Los textos originales no se reescriben; los mensajes nuevos solo van en modales y en el mismo registro.

**Layout**
- Escritorio de tres paneles: `.board` con `minmax(420px,1fr) minmax(300px,.62fr) 182px`; inventario −30 %, log/comandos/acciones −25 %.
- Breakpoint en 1000 px: habitación a ancho completo en la primera fila y segunda fila `3fr 1fr` (75/25). Acciones rápidas con `flex-wrap:wrap`.

**Versionado y entregables**
- Cada habitación aceptada sube la versión: `_8` → `_9` → `_10` → `_11`… El hito aceptado se archiva en `DONE/` y **no se sobrescribe**; la copia nueva queda como artefacto de trabajo.
- Cada habitación terminada se rasteriza a **900×600** en `ROOMRENDER/<nombre>.png` con Edge headless.
- Los hashes SHA-256 de la copia de trabajo, el hito y su archivo en `DONE/` deben coincidir en el momento del cierre.

**Integridad técnica**
- No romper guardado/carga (`localStorage`, `cmdSave`/`cmdLoad`, modal de confirmación de carga), el parser de comandos, la sincronización de puertas ni las animaciones SMIL.
- Tras cada cambio: barrido de las 50 habitaciones comprobando 0 errores de consola, 0 `NaN`/`undefined`, 0 IDs duplicados y referencias `url(#…)`/`use` resueltas.
- La única referencia rota conocida es `woodGrad` en el sprite `ariete` (hab. 11), preexistente y sin impacto visual apreciable.
- Guardado/carga se prueba con un round-trip real: guardar, ensuciar el estado, `cargar` y confirmar el modal.

### 12 Compactación experimental (17 de noviembre de 2026)

- **Herramienta:** `TOOLS/compact_html.py`, sin esbuild. Usa las librerías vendidas en `TOOLS/libs/` (`rjsmin`, `csscompressor`); si faltan, aplica minificadores propios.
- **Pipeline:** minifica CSS; compacta los literales de plantilla que generan SVG (espacios entre etiquetas, sangrías y comentarios SVG, que no se renderizan); minifica JS con `rjsmin`; comprime el HTML estático. No toca plantillas con `<text>`, `<tspan>`, `<title>`, `<desc>`, `<pre>`, `<style>`, `<script>`, `<foreignObject>` ni texto visible fuera de etiquetas.
- **Resultado:** `Fortaleza_I_10_compact.html`, 324 915 bytes frente a 394 832 del original con CRLF (387 865 en lectura normalizada), un 16,23 % menos según el script. Conserva guardado/carga, parser, sincronización de puertas y animaciones SMIL.
- **Validación:** barrido de las 50 habitaciones contra el original; mismos elementos, `data-name`, puertas, animaciones, `NaN`/`undefined`, IDs y referencias `url(#…)`; 0 errores de consola. Cadena de puertas del Jardín y round-trip de guardado/carga correctos.
- **Uso:** `python TOOLS/compact_html.py Fortaleza_I_10.html` (genera `<nombre>_compact.html`). Es un artefacto experimental: no sustituye al HTML de trabajo ni cuenta como hito.

### 11 Iteración I_10 (17 de noviembre de 2026) — Jardín (habitación 13)

- **Fondo dedicado `jardin`:** jardín nocturno amurallado con torres almenadas, remate, luna con halo radial (sin haces), cinco hornacinas con sus puertas, fuente central, plazuela, caminos, lechos de flores e inscripción con basa. El fondo genérico `garden` queda intacto para las habs. 24 y 50 (posteriormente la 24 pasó al fondo dedicado `paramo24` y la 50 reutiliza `jardin`, así que `garden` queda como legado sin uso).
- **Enredaderas y trepadoras:** parches de hojas en torres, machones, muro alto y base, con tallos finos y flores pequeñas; las plantas trepan por el lienzo de la muralla sin tapar las hornacinas.
- **Cedro completo:** copa por pisos con masa interior, ramas maestras, tronco con tocones de ramas cortadas y raíces. `POSITIONS[13].cedro = { x: 816, y: 585, scale: 2.0 }`; la copa alcanza `y≈153` frente al muro (`y=150`), reforzando la perspectiva de primer plano. Se estrechó la copa para que quepa completa en el encuadre (borde derecho en `x≈896`). Sombra propia en `OBJ_SHADOWS.cedro` (`y:0, rx:32, ry:6, op:.34`).
- **Puertas del Jardín:** verde→12 (Baños de la Bestia), azul→14 (Alcoba de la doncella), amarilla→15 (Sala de infusiones), hierro→16 (Calabozos), madera→23 (Almacenes). Las cinco puertas inversas se localizan correctamente; ninguna tiene clave.
- **Fuego animado global:** helper reutilizable `animatedFlame(x,y,scale,dur,hot,outer)` (llama exterior, núcleo, brasa y halo palpitante, sin `id` para permitir varias instancias). Aplicado a los sprites `candelabro` y `antorcha`, a la lámpara y candelabros de pared de la Biblioteca, a los candelabros de la Sala de juegos y a las antorchas del patio y del portal exterior. `ant6` («Está apagada») usa `antorchaApagada` con humo y sin llama.
- **Sombras de contacto afinadas:** entradas explícitas para `libro` (`y:27, rx:28`), `ciclo` (`y:30, rx:23`) y `trebol` (`y:30, rx:12`). Regla general: `OBJ_SHADOWS` explícito o sombra automática cuando `pos.y >= 430`; quedan fuera puertas, objetos de pared y colgantes.
- **Verificación:** barrido de las 50 habitaciones con 0 errores de consola, 0 `NaN`/`undefined`, 0 IDs duplicados; única referencia rota preexistente `woodGrad` (hab. 11). Guardado/carga con round-trip exacto (`curr=13`, visitadas `[1,12,13]`, bolsa `Maza`, `dead=false`, 5 puertas en la 13).
- Render final 900×600: `ROOMRENDER/jardin.png` (299 487 bytes, con el cedro completo y sin recorte en el borde derecho).

**Siguiente:** habitaciones que salen del Jardín, empezando por la **12** (Baños de la Bestia), luego 14, 15, 16 y 23. La 28 queda pendiente.

### 10 Iteración I_9 (17 de noviembre de 2026) — Biblioteca (habitación 6)

**Versionado:** el artefacto de trabajo `Fortaleza_I_9.html` queda como hito aceptado y se archiva en `DONE/Fortaleza_I_9.html`; se crea `Fortaleza_I_10.html` como copia idéntica para la próxima habitación. `Fortaleza_I_8.html` permanece como hito cerrado de la Sala de juegos.

**Nuevo fondo `biblioteca` (sustituye al genérico `interior` en la hab. 6):**
- Biblioteca de dos alturas: techo artesonado, pared de madera oscura, estanterías colosales a ambos lados y sobre la puerta, con miles de lomos de colores apagados y **servilletas asomando entre las hojas** (marcapáginas).
- Galería superior con barandilla de balaustres partida en el centro para dejar respirar la lámpara; escalera de mano apoyada en el estante izquierdo.
- Suelo de tablas en perspectiva, alfombra granate con rombos, atril con libro-portal, mesa de lectura con vaso, candelabro, tintero y pluma; lámpara de araña y candelabros de pared.
- Puerta verde encastrada en el muro izquierdo y puerta de gigantes en un arco de piedra central; el resto de la pared se cubre de libros para que la estancia se lea como biblioteca.
- Iluminación exclusivamente con halos radiales cálidos y viñeta; sin haces.
- PRNG determinista (`seed = 60117`) para que los lomos y las servilletas sean idénticos en cada render.

**Fondo y capas:**
- `FOREGROUNDS.biblioteca`: polvo de papel suspendido (8 motas con `animate` SMIL) y destellos sobre el libro-portal.
- `BACKGROUNDS.biblioteca` usa `bibWarm`, `bibVignette`, grano y `clipPath` para el suelo; los libros se generan con `bookRow`/`bay`.

**Sprite del Libro (`renderSpecialLink`):**
- Nuevo branch `/libro/`: volumen abierto sobre atril, tapas de cuero, páginas con renglones, servilleta marcando la página, cinta de lectura y brillo tenue animado.

**Sprite de la puerta de gigantes (`renderDoorSprite`):**
- Nuevo branch `o.id === 'puerta6'`: dos hojas de roble con tablones, vetas, nudos, flejes de hierro remachados, bisagras, aldabas de anilla y cerradura.
- Abierta: portal negro, hojas plegadas de canto contra las jambas (con flejes y canto cálido), umbral iluminado y flecha de salida.

**Posiciones (`POSITIONS[6]`):**
- `p_verde6 120,430 ×1.7`; `libro 300,484 ×1.5`; `puerta6 480,340 ×4.2`; `ciclo 612,498 ×1.8`; `vaso 678,500 ×1.25`; `candelabro 752,492 ×1.2`.
- `OBJ_SHADOWS` incorpora `vaso` y `candelabro`; el resto usa la sombra por defecto (las puertas quedan excluidas).

**Puertas y objetos:**
- `Puerta verde` → 4 (`link`); `Libro` → 13 (`link`); `Puerta` → 7 (`link`, clave `Bombus Rostomellaris`).
- Guardián `Cíclope`: arma letal `Maza`; la confesión revela la contraseña. Objetos `Vaso de agua` (peso 1) y `Candelabro` (peso 1).

**Verificación (17/11/2026):**
- `Fortaleza_I_9.html`: 6374 líneas, 361 031 bytes, hash SHA-256 `5605D735AB63991335673DD053E5FD3CCDB5D8C32F12FCF56FBC06F954BA46F8` (idéntico en `_10` y `DONE/_9`).
- Hab. 6: 26 animaciones SMIL, 0 `NaN`/`undefined`, 0 IDs duplicados, 0 referencias rotas.
- Barrido de las 50 habitaciones: todas renderizan, 0 errores de consola, 0 `NaN`/`undefined`, 0 IDs duplicados. Única referencia rota preexistente: `woodGrad` en el sprite `ariete` (hab. 11).
- Cadena probada desde la hab. 1: coger Maza → Puerta principal con «Abrete Sesamo» → hab. 2 → Puerta negra → hab. 3 → Puerta azul → hab. 4 → Puerta verde → hab. 6; contraseña errónea rechazada; Cíclope muerto con Maza; Puerta → hab. 7 (y vuelta), Puerta verde → hab. 4 (y vuelta), Libro → hab. 13.
- Guardado/carga con modal de confirmación: round-trip verificado con el Cíclope muerto, la Puerta de gigantes abierta, la puerta inversa del Pasillo abierta, la Maza en la bolsa y 7 habitaciones visitadas.
- Render final 900×600: `ROOMRENDER/biblioteca.png` (303 190 bytes), con la puerta cerrada y el Cíclope vivo; el estado abierto se revisó aparte (portal negro y hojas plegadas visibles).

**Siguiente:** continuar el BFS por la **habitación 28** (la Antesala del Laberinto), nivel 2 (tras aceptar el Jardín).

### 9 Iteración I_8 (17 de noviembre de 2026) — Sala de juegos (habitación 3)

**Versionado:** el artefacto de trabajo `Fortaleza_I_8.html` queda como hito aceptado y se archiva en `DONE/Fortaleza_I_8.html`; se crea `Fortaleza_I_9.html` como copia idéntica para la próxima habitación. `Fortaleza_I_7.html` permanece como hito cerrado del Puente de mármol.

**Nuevo fondo `juegos` (sustituye al genérico `interior` en la hab. 3):**
- Sala de juego de época: techo artesonado, papel pintado verdoso desvaído con damasco, pilastras, zócalo de madera y suelo de tablas en perspectiva.
- Doce mesas de tapete verde en dos filas laterales de seis (seis mesas por lado), con perspectiva decreciente hacia el fondo; cada mesa lleva **doce erizos** (144 en total), más naipes, dados, monedas o un candelabro según la mesa.
- Hornacina central con arco de madera y **puerta de cristal esmerilado**; tras ella, la escalera. La escalera cerrada deja adivinar los peldaños; abierta, las hojas se pliegan y muestra **39 peldaños en espiral**.
- Puertas laterales negra y azul encastradas en el muro, con umbral y moldura.
- Iluminación cálida exclusivamente con **halos radiales** (araña, candelabros de pared, hornacina y reflejos en el suelo); sin haces ni conos de luz.

**Fondo y capas:**
- `FOREGROUNDS.juegos`: polvo suspendido animado (8 motas con `animate` SMIL) y el hilo de Ariadna tendido hacia la escalera; viñeta final.
- El fondo usa `clipPath` para el suelo y un filtro de grano; los erizos se dibujan con `<use href="#jugErizo">`.

**Sprite especial de la escalera (`renderSpecialLink`):**
- Nuevo branch `/escalera/`: marco de madera, hueco con 39 peldaños en espiral, hojas de cristal con marco calado (el hueco deja ver los peldaños), pomos y remate.
- Cerrada: cristal esmerilado y peldaños apenas insinuados. Abierta: hojas plegadas y peldaños a la vista, con halo cálido en el umbral.
- El mismo sprite se aplica a `escalera5` de la hab. 5, adaptándose a su estado `_open` (allí muestra «muchos escalones más»).

**Posiciones (`POSITIONS[3]`):**
- `escalera 450,415 ×1.5`; `p_negra3 155,425 ×1.9`; `p_azul3 745,425 ×1.9`; `insc3 450,254 ×1.35`; `escoba 300,520 ×1.6`; `hilo 596,552 ×1.45`.
- `OBJ_SHADOWS` incorpora `escoba` y `hilo`; el resto usa la sombra por defecto (las puertas quedan excluidas).

**Puertas y objetos:**
- `Escalera` (`riddlelink`) → 5, respuesta «treinta y nueve»; respuesta errónea rechazada con el acertijo repetido.
- `Puerta negra` → 2 y `Puerta azul` → 4, ambas `link` sin clave.
- Objetos: `Escoba` (peso 1), `Hilo de Ariadna` (peso 1), `Inscripción` (peso 10).

**Verificación (17/11/2026):**
- `Fortaleza_I_8.html`: 5815 líneas, 327 410 bytes, hash SHA-256 `C6292237958664F827E29316B174415810F72252487ECBCBD8280197D9F4DED2` (idéntico en `_9` y `DONE/_8`).
- Hab. 3: 27 animaciones SMIL, 144 erizos, 39 peldaños, 0 `NaN`/`undefined`, 0 IDs duplicados, 0 referencias rotas.
- Barrido de las 50 habitaciones: todas renderizan, 0 errores de consola, 0 `NaN`/`undefined`, 0 IDs duplicados. Única referencia rota preexistente: `woodGrad` en el sprite `ariete` (hab. 11).
- Cadena probada: «treinta y ocho» rechazada → «treinta y nueve» abre la Escalera → hab. 5 con `escalera5` abierta; Puerta negra → hab. 2; Puerta azul → hab. 4; Escoba e Hilo de Ariadna se cogen.
- Guardado/carga con modal de confirmación: round-trip verificado con la Escalera abierta, la Escoba y el Hilo en la bolsa y las 5 habitaciones visitadas.
- Render final 900×600: `ROOMRENDER/sala_de_juegos.png` (302 551 bytes).

**Siguiente:** continuar el BFS por la **habitación 6** (la Biblioteca).

### 8 Iteración I_7 (17 de noviembre de 2026) — Puente de mármol (habitación 27)

**Versionado:** el artefacto de trabajo `Fortaleza_I_7.html` queda como hito aceptado y se archiva en `DONE/Fortaleza_I_7.html`; se crea `Fortaleza_I_8.html` como copia idéntica para la próxima habitación. `Fortaleza_I_6.html` permanece como hito cerrado del Salón de recepciones.

**Nuevo fondo `bridge` (sustituye al genérico en la hab. 27):**
- Cielo nocturno con luna y halo radial suave, **sin haces de luz**, estrellas y montañas lejanas.
- Abismo con paredes rocosas escalonadas, repisas, agujas, bruma y motas de luz que suben del fondo.
- Puente de mármol estrecho (borde cercano 210–690) con losas en perspectiva, juntas, vetas, desgaste y balaustrada rota que termina en el descansillo (rails hasta y≈536, balaustres hasta y≈506).
- Plataforma rocosa de primer plano: masa de roca, delantal de mármol, estribo/umbral y rocas que muerden los bordes.
- Muro de roca izquierdo con arco, jambas, clave, umbral y farol de hierro; la puerta secreta se ancla en `150,504 ×1.2`.
- Acantilado derecho con hornacina tallada a ras de suelo (centro x=850, base y≈586); la estatua y la puerta oculta encajan en ella.
- Telaraña gigante reanclada al pilar roto, al borde del puente y al acantilado derecho; araña colgando de su centro.
- **Corrección de halos:** se eliminaron los haces de luz que salían de la luna en el puente y en el patio interior (I_7). Ambas lunas conservan solo el halo radial, alineado con el de la habitación 1. También se retiró la nube oscura que cruzaba el disco lunar del puente.

**Sprites:**
- `satana`: figura alada humanoide con torso, brazos, piernas y peana visibles; `850,545 ×1.4`.
- `p_oculta27`: puerta oculta encastrada en la hornacina; `850,545 ×1.15`.
- `arana`: araña grande con patas y ojos; `700,460 ×1.9`.
- `martillo`: martillo de dos mangos y tres cabezas; `450,560 ×1.5`.

**Puertas y objetos:**
- `p_sec27` (Puerta secreta) → 1, `dangerlink` con talismán Antorcha.
- `puerta27` (Puerta de bronce) → 28, `dangerlink2` con talismán Espada (llevarla impide cruzar).
- `satana` (Estatua de Satanás, oculta) se rompe con el Cuadro y revela `p_oculta27` → 28.
- `arana` (NPC) pide el Arco; `martillo` pesa 2.
- `doorColor` incorpora `/bronce/ → #7e6847` (bronce deslustrado).

**Sombras de contacto (global):**
- `OBJ_SHADOWS` define la base de cada sprite (posición, radios, opacidad); `OBJ_SHADOW_DEFAULT` cubre el resto.
- `hasGroundShadow()` excluye puertas (`DOOR_TYPES`), objetos de pared (`WALL_OBJ_RE`) y seres colgantes (`HANGING_OBJ`).
- `renderGroundShadow()` dibuja una elipse con `objShadowGrad` antes de cada objeto; se aplica a las habs. 1, 2, 4 y 27.
- Verificado visualmente: 3 sombras en hab. 1, 1 en hab. 2, 3 en hab. 4 y 2 en hab. 27.

**Layout:**
- Escritorio: `.board` con `minmax(420px,1fr) minmax(300px,.62fr) 182px`; inventario −30 %, log/comandos/acciones −25 %.
- Breakpoint en 1000 px: habitación a ancho completo en la primera fila; segunda fila `3fr 1fr` (75 % / 25 %).
- Acciones rápidas con `flex-wrap:wrap`.

**Verificación (17/11/2026):**
- `Fortaleza_I_7.html`: 5359 líneas, 302 628 bytes, hash SHA-256 `E69C3CD6898D5846825E330C5DD906A339D1B2047B73952F0F2184A9CC488067` (idéntico en `_8` y `DONE/_7`).
- Barrido de las 50 habitaciones: todas renderizan, 0 errores de consola, 0 `NaN`/`undefined`, 0 IDs duplicados. Única referencia rota preexistente: `woodGrad` en el sprite `ariete` (hab. 11), sin impacto visual apreciable.
- Hab. 27: 31 animaciones SMIL; 0 `NaN`/`undefined`; 0 IDs duplicados.
- Cadena probada: `Puerta secreta` con Antorcha → hab. 1; romper `Estatua de Satanás` con Cuadro → aparece `Puerta oculta` → hab. 28; `Puerta de bronce` con Espada → muerte; sin Espada → hab. 28.
- Guardado/carga: round-trip verificado con la estatua rota, la puerta oculta presente, el martillo en la bolsa y la puerta de bronce abierta.
- Renders finales 900×600: `puente_de_marmol.png` (320 211 bytes), `patio_interior.png` (469 631), `exterior.png` (522 422) y `salon_recepciones.png` (400 978), regenerados sin haces de luz y con sombras de contacto.

**Siguiente:** continuar el BFS por la **habitación 3** (la Sala de juegos).

### 7 Iteración I_6 (17 de noviembre de 2026) — Salón de recepciones (habitación 2)

**Versionado:** el artefacto de trabajo pasa a `Fortaleza_I_6.html`; `Fortaleza_I_5.html` se restauró como hito cerrado (idéntico a `DONE/Fortaleza_I_5.html`) para no mezclar el rediseño del salón con el hito del patio y el exterior.

**Nuevo fondo `recepcion` (sustituye al genérico `interior` en la hab. 2):**
- Pared colosal de sillería irregular con vetas y humedad; zócalo y pavimento en perspectiva con juntas radiales.
- Columnas acanaladas a ambos lados (x 54–132 y 768–846), con basa, capitel, sombras y cantos iluminados.
- Portal central con arquivolta de piedra, clave y ménsulas; escalones y umbral.
- Hueco encastrado para la puerta negra a la derecha (x 690–830).
- Alfombra carmesí con cenefa dorada y motivos geométricos.
- Lámpara colosal de nueve velas con anillos concéntricos y parpadeo SMIL; dos antorchas sobre las columnas.
- Estandarte de la Bestia con varilla, borlas, emblema y ojo.
- Haz de luna, polvo suspendido, reflejos en el suelo, viñeta y grano.

**Capa de primer plano `FOREGROUNDS.recepcion`:** diez motas de polvo animadas en el haz, velo de luz y viñeta.

**Sprites rediseñados:**
- `monolito`: losa de mármol oscuro con vetas, núcleo verde pulsante y base de escombros; oculta el Trébol (se rompe con la Maza).
- `retrato`: marco dorado, silueta de Hitchcock con ojos animados, espiral de *Vértigo*, pájaros y placa «H».
- `trebol`: cinco hojas agrupadas, tallo y brillo verde; aparece al romper el monolito.

**Puertas y posiciones (`POSITIONS[2]`):**
- `p_ppal2` en 450/395, escala 3.0; `p_negra2` en 760/430, escala 2.0; `monolito` en 215/392, escala 2.8; `trebol` en 215/480, escala 1.7; `retrato` en 225/170, escala 1.9.
- `doorColor` oscurece globalmente las puertas «negra/negro» a `#10101a` (antes `#5a5a80`).
- La puerta principal tiene ahora **estado abierto propio**: vano negro, hojas de roble plegadas contra las jambas, herrajes, umbral cálido y paso franco. Antes caía en el dibujo genérico de puerta abierta (hoja clara gigante), lo que rompía la escala colosal del portal.

**Ajuste global de la paleta de puertas (17/11/2026):**
- Todas las puertas de color usan ahora una **paleta gastada** (azul polvoriento `#5f7f9f`, verde salvia `#5f8769`, rojo ladrillo `#a85a52`, ocre `#b8a05a`, oro viejo `#b18f4e`, cristal empañado `#94afc0`, etc.) en lugar de los tonos neón anteriores.
- Los colores mantienen luminosidad y saturación suficientes para **reconocerse en habitaciones oscuras**; se probaron en las hab. 4, 7 y 13.
- La hoja incorpora una capa de desgaste (gradiente diagonal, manchas, arañazos y suciedad en el umbral) y un hilo claro de canto que la recorta contra el muro.
- La regla queda documentada en §2.4 y se aplica también a las habitaciones que se rediseñen en adelante.
- Renders regenerados: `exterior.png` (522 312 bytes), `patio_interior.png` (470 634 bytes) y `salon_recepciones.png` (400 670 bytes).

**Verificación (17/11/2026):**
- `Fortaleza_I_6.html`: 4502 líneas, 250 568 bytes, 368 backticks (par), 2 etiquetas `<script>` balanceadas.
- Hab. 2: 0 errores de consola, 0 `NaN`/`undefined`, 35 nodos de animación SMIL en la escena; puerta negra en `#10101a`; lámpara de 230 unidades de radio.
- Barrido de las 50 habitaciones: todas renderizan, 0 `NaN`/`undefined`, 0 errores, tras el cambio de paleta de puertas.
- Paleta de puertas comprobada visualmente en las hab. 4 (azul/verde), 7 (roja/prohibida/gris/vieja) y 13 (verde/azul/amarilla/hierro/madera).
- Cadena probada: coger Maza en la hab. 1 → abrir la puerta principal con «Abrete Sesamo» → entrar en la hab. 2 → romper el monolito con la Maza → aparece el Trébol y se puede examinar.
- Puerta negra → hab. 3 verificada; puerta principal sin clave bloqueada; guardado/carga en `localStorage` verificado.
- Render final en `ROOMRENDER/salon_recepciones.png` (900×600, 400 670 bytes), regenerado con la paleta gastada.

**Siguiente:** continuar el BFS por la **habitación 27** (un puente de mármol).

### 6 Cierre del Patio interior y retoque del exterior (I_5)

**Patio interior (habitación 4) — cierre perimetral:**
- Muro de sillería perimetral con remate, contrafuertes y juntas de piedra.
- Puertas encastradas en el muro: vanos con marcos rectangulares de piedra, umbrales y sombra de contacto.
- Render del hito en `ROOMRENDER/patio_interior.png` (403 831 bytes; regenerado con la paleta de puertas en §10.7: 470 634 bytes).

**Exterior (habitación 1) — retoque monumental:**
- Tres torres almenadas, torre-puerta central y muralla con remate y corbelas; contrafuertes con sombra lateral y canto lunar.
- Portal con antorchas, escalones, camino de acceso y viñeta; sombras proyectadas sobre la muralla.
- Puerta principal rediseñada: hoja de roble oscuro con flejes, remaches, aldaba y cerradura; hoja arquada recortada con `clipPath`; archivolta de piedra siguiendo la curva de la hoja y clave.
- Roble rediseñado: tronco retorcido y estrecho, ramas nudosas, corteza oscura, mordiscos, palabras talladas y luz lunar en el canto derecho.
- El halo duro del llamador se sustituyó por un gradiente radial suave (`llamadorGlow`).
- Almenas de la torre-puerta en piedra oscura (`#1a1422`) con remate iluminado, para que no se lean como un bloque negro.
- **Nubes:** 5 lejanas + 4 cercanas + 2 nieblas bajas, las 11 con deriva SMIL a velocidades distintas; se eliminaron los arcos de plata sueltos que parecían un anillo flotante.
- Render del hito en `ROOMRENDER/exterior.png` (469 357 bytes; regenerado con la paleta de puertas en §10.7: 522 312 bytes).

**Comprobación de movimiento:** con la pestaña enfocada, el reloj SVG avanza 1,27 s en 1,2 s reales y las nubes se desplazan (~9–10 unidades de `cx` en ese intervalo). Los PNG de `ROOMRENDER/` son instantáneas; el HTML conserva todas las animaciones SMIL/CSS.

**Estado:** 0 errores de consola, 0 `NaN`/`undefined`; habitaciones 4, 13, 24 y 50 verificadas. Sin cambios en `Fortaleza_I_4.html`.

### 5 Estado verificado (16 de noviembre de 2026, I_5 — cierre del patio y exterior)

- `Fortaleza_I_5.html`: 3985 líneas, 221 147 bytes, UTF-8 válido, 324 backticks (par) y 2 etiquetas `<script>` balanceadas.
- Habitación 4: muro perimetral con remate y contrafuertes; puertas encastradas con marco recto de piedra, umbral y sombra de contacto; SVG sin `NaN`.
- Habitación 1: exterior rediseñado; 11 nubes, todas animadas (17 nodos SMIL en la escena); sin `NaN`/`undefined`.
- Habitaciones 13, 24 y 50: renderizan sin errores ni `NaN` tras los cambios.
- Consola del navegador: 0 errores en carga, render y comandos.

### 4 Iteración I_5 (16 de noviembre de 2026) — rediseño del Patio interior

**Nuevo tipo de fondo `patio` (habitación 4):**
- Cielo nocturno lilac, estrellas, luna con halo y haz de luz difuminado con `feGaussianBlur`.
- Arbolado lejano con copas estratificadas, luz de luna en el borde y luciérnagas animadas (SMIL).
- Pavimento en caracol: elipse en perspectiva, espiral de seis semicírculos alternos, juntas radiales, musgo y hojarasca.
- Tres profundidades de columnas de mármol negro generadas con `patioColumn(x, baseY, h, w, op)` (basa, fuste acanalado, capitel, sombra y luz de borde).
- Troncos, ramas colgantes, lianas con hojas e hiedra trepando por las columnas medias.
- Farol colgado de una rama, con glow ámbar animado (`lantern-flicker`, 4.2 s).
- Plintos de Atenea y Hermes, charcos de luna y hojas grandes en primer plano.

**Capa de primer plano `FOREGROUNDS.patio`:**
- Tres elipses de niebla malva con `fog-drift`.
- Nueve hojas secas animadas con `leaf-drift`, con delays y duraciones escalonadas.

**Sprites rediseñados (exclusivos de la hab. 4):**
- `atenea`: manto con pliegues, égida, escudo, casco con cresta y brazo extendido **sin lanza** (coherente con el objeto que pide).
- `hermes`: pátina verdigris, casco alado, brazo protegiéndose de las gotas y tres gotas animadas con SMIL.
- `balanza`: plato izquierdo en forma de mano con dedos, aguja de bigotes de gato trenzados, cadenas y plato-cuenco.

**Posiciones explícitas (`POSITIONS[4]`):** puertas azul y verde en x=165/735, y=440, escala 1.5; Atenea 358/445, escala 1.9; Hermes 546/452, escala 1.9; balanza 452/548, escala 1.5.

**Verificación (en el momento del rediseño):** sin errores de consola; 0 tokens `NaN`/`undefined` en el SVG generado; las habitaciones ajenas al patio seguían renderizando sin errores. La habitación 1 se retocó después dentro de la misma iteración (§10.6), por lo que **ya no es idéntica a I_4**; las comprobaciones de regresión se hicieron sobre las habitaciones 4, 13, 24 y 50.

### 3 Estado verificado (16 de noviembre de 2026, I_4)

- `Fortaleza_I_4.html`: 2920 líneas, 157 142 bytes, UTF-8 válido (0 caracteres de reemplazo U+FFFD), 2 etiquetas `<script>` balanceadas.
- Acentos presentes y correctos: ó (243), é (28), á (134), í (64), ú (24), ñ (27).
- Porcentaje: `Math.round(G.visited.size / TOTAL_ROOMS * 100)` con `TOTAL_ROOMS = 50` (línea 542) — decisión §3.4 resuelta en el código.
- Victoria: `checkGoal()` exige los 4 Centros destruidos **y** el Troll fuera de la habitación 12 — decisión §3.5 resuelta en el código.

### 2 Iteración I_4 (8 de noviembre de 2026)

**Tooltips SVG:**
- Las etiquetas de texto estáticas bajo cada objeto fueron reemplazadas por un tooltip flotante (`.svg-tooltip`) que aparece al pasar el ratón (`mouseenter`/`mousemove`), con 14 px de separación del cursor.
- Afecta a puertas, objetos ocultos, NPCs y cosas (las cuatro capas de render).

### 1 Iteración I_3 (8 de noviembre de 2026)

**Escena exterior completa (habitación 1):**
- Cielo nocturno con gradiente, estrellas, rayos distantes y luna con halo.
- Tres torres con cuervos.
- Cuatro capas de nubes con animación parallax (SMIL, duraciones 70–180 s).
- Muro de piedra masivo con juntas de mampostería, grietas y musgo.
- Suelo con charcos y hojas secas.
- Capa de niebla en primer plano con animación CSS (`fog-drift`, 7 s).

**Sprites SVG detallados (reemplazo de los símbolos genéricos):**
- `roble` (roble con tronco retorcido, raíces, nudos, mordiscos y inscripción).
- `maza` (maza con cabeza de púas).
- `pastel` (pastel de cerezas).
- `pared` (pared de piedra oculta con grietas).

**Rendering de enlaces especiales (`renderSpecialLink`):**
- Túnel (arco de piedra), pozo, y órganos internos (tráquea, esófago, arteria) con relleno propio.

**Puertas:**
- Arco de piedra enmarcando puertas grandes (escala ≥ 1.5).
- Textura de tablones de madera en puertas de madera.

**Barra de estado:**
- Indicador de progreso: `X % explorado`.
- Pista: «Escriba 'ayuda' o use los botones para empezar. ←→ para historial».

**Dependencia externa (única):**
- Script `vercount` (`https://events.vercount.one/js`) con contador de visitas/visitantes en la barra de estado. **Rompía la promesa de "sin dependencias externas" del README; quedó documentada como excepción (ver §3.7).**

**Posiciones explícitas:**
- Mapa de posiciones propio para la habitación 1 (coordenadas + escala por objeto) y ajustes en la habitación 28 (columna, puertas).
