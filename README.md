# La Fortaleza

Reconstrucción web de **La Fortaleza**, la aventura conversacional en Pascal escrita por Miguel Enrique Cepero (Merchise Software) en la década de 1990 para DOS.

El jugador es una persona común enviada a matar a "la Bestia" dentro de una fortaleza. Deberá explorar 50 habitaciones, resolver acertijos, enfrentarse a criaturas y destruir los cuatro Centros de la Bestia antes de poder vencerla.

---

## 🎮 Jugar

Abre `Fortaleza_I.html` en cualquier navegador moderno. No requiere servidor, instalación ni conexión a internet.

O en este vinculo: <https://maikelsz.github.io/LaFortalezaDeLaBestia/Fortaleza_I.html>

Todo el juego —datos, lógica, estilos y gráficos SVG— vive en **un único archivo HTML**.

## La Fortaleza para Android

Contenedor mínimo para jugar a **La Fortaleza** en Android. El proyecto principal sigue siendo la página web de la raíz del repositorio: aquí no se reimplementa el juego ni se cambian sus mecánicas, saves, inventario o modos.
La app solo empaqueta el HTML y lo muestra en un `WebView`.

---

## ✨ Características

- **50 habitaciones** y **~90 objetos** fielmente reconstruidos del original en Pascal.
- **Parser en español** con sinónimos (`ir`/`atravesar`/`cruzar`, `coger`/`tomar`, `matar`/`asesinar`, etc.).
- **Sistema de comandos armados**: los botones de acción (`mirar`, `ir`, `coger`…) están bajo la descripción de la sala; pulsa uno, haz clic en los objetos, y el comando se compone y ejecuta solo.
- **Indicador de armado**: al elegir un verbo se iluminan los objetos compatibles y el primero elegido conserva un anillo dorado hasta completar o cancelar el comando.
- **Puertas con estado compartido**: si abres una puerta y cruzas, en la habitación de enfrente ya aparece abierta.
- **Sprites SVG detallados** para objetos clave (roble, maza, pastel, pared, órganos, túnel, pozo, Atenea, Hermes, balanza).
- **Sombras de contacto** difusas bajo los objetos apoyados en el suelo (incluidos los que deja el jugador), escaladas con cada sprite.
- **Tooltips al pasar el ratón** sobre objetos en la escena SVG.
- **Guardado y carga** en `localStorage` con confirmación diegética.
- **Mapa opcional** con advertencia previa (el juego original recomendaba dibujarlo a mano).
- **Inventario**: un objeto por fila, icono SVG a doble tamaño, tooltip al pasar el ratón, descripción al hacer clic y barra de peso.
- **Objetos dejados en el suelo**: apoyan sobre la línea del suelo de cada sala, proyectan sombra de contacto y no se solapan con otros objetos.
- **Pantalla inicial** anterior a la introducción: menú de nueva partida, carga, introducción, consejos y sonido sobre un fondo SVG alegórico de la Bestia y la Fortaleza, con ojo que sigue al puntero y parpadea.
- **Tres modos de presentación**: clásico (solo texto, con `inventario` por comando), mixto (la vista completa de siempre) y gráfico (escena protagonista, cinta de respuesta y pertenencias siempre visibles, en columna o estante). Se eligen en el inicio o con el botón `▦`/`F3`, cambian en caliente y se recuerdan entre sesiones.
- **Modales en el tono del juego** para la introducción completa (`INSTR1.PAS`) y los 228 consejos (`ADVIC.PAS`) en un lector con scroll, además de ayuda, mapa, cargar y terminar.
- **Autocompletado con Tab** de verbos, objetos de la sala y pertenencias, con ciclo `Tab`/`Shift+Tab` y nombres compuestos.
- **Atajos de teclado**: `F1` recupera el último comando, `F2` salva, `F9` ejecuta la línea actual y `Ctrl+L` limpia el registro.
- **Exportación de partida** como `.json` descargable, además del guardado en `localStorage`.
- **Sonido con Web Audio**: réplica de `SOUNDS.PAS` (paso, golpe, derrota, victoria, láser, Troll, guardián y trueno), con botón 🔊 y preferencia persistida.
- **Rastros `.trk`**: editor con carga de archivos UTF-8/CP850, guardado, historial filtrado, paso a paso y ejecución automática con HUD.
- **Historial de comandos** navegable con las flechas ↑ ↓.
- **Indicador de progreso** en la barra de estado (X % explorado).
- **Contador de visitas** (visitas/visitantes).
- **Sin frameworks. Sin build.** (una única dependencia: el script externo `vercount` para el contador de visitas).

---

## 🕹️ Cómo se juega

El juego acepta comandos de texto, pero también puedes usar los botones bajo la caja de entrada.

### Comandos principales

| Verbo | Alias | Ejemplo |
|---|---|---|
| `ir` | `atravesar`, `cruzar`, `pasar` | `ir puerta con abracadabra` |
| `coger` | `tomar` | `coger maza` |
| `dejar` | `soltar` | `dejar maza` · `dejar todo` |
| `abrir` | — | `abrir puerta con luz` |
| `matar` | `asesinar` | `matar cíclope con maza` |
| `mirar` | `observar` | `mirar` (sala) · `mirar maza` |
| `ver` | `leer` | `leer inscripción` |
| `romper` | `forzar`, `destrozar` | `romper monolito con maza` |
| `interrogar` | `preguntar` | `interrogar bruja` |
| `dar` | `regalar` | `dar cigarro a llamador` |
| `pesar` | — | `pesar maza` |
| `inventario` | — | `inventario` |
| `porciento` | — | `porciento` |
| `salvar` / `cargar` | — | `salvar` · `exportar` (descarga `.json`) |
| `ejecutar` | — | `ejecutar` (abre el editor de rastros `.trk`) |
| `sonido` | — | `sonido` · `sonido on` · `sonido off` |
| `terminar` | `abandonar` | `terminar` |
| `ayuda` | — | `ayuda` (resumen breve) |
| `consejos` | — | `consejos` (lector de `ADVIC.PAS`) |

**Preposiciones y artículos ignorados:** `el`, `la`, `por`, `al` (y tildes omitidas).

### Botones de comando

Los chips bajo la caja de entrada activan un *modo armado*:

1. Pulsa `matar` → el chip se resalta.
2. Haz clic en el `Cíclope` en la habitación → se añade al comando.
3. Haz clic en la `Maza` en el inventario → se completa `matar Cíclope con Maza` y se ejecuta.

**Reglas:**
- Verbos unarios (`ir`, `coger`, `dejar`, `interrogar`, `pesar`) ejecutan con un solo clic.
- `dar` requiere dos clics (objeto de la bolsa + NPC).
- `matar`, `romper`, `abrir` ejecutan con un clic (arma desnuda) o con dos (arma + `con`).
- `mirar` sin objeto, o clic en el fondo de la habitación = `mirar` sala.
- `terminar` abre confirmación antes de matar al jugador.

Puedes cancelar el modo armado con `Esc`, editando el input o pulsando el mismo chip.

### Teclas y autocompletado

| Tecla | Acción |
|---|---|
| `Tab` / `Shift+Tab` | Completa o cicla verbos, objetos de la sala y de la bolsa. |
| `F1` | Recupera el último comando ejecutado. |
| `F2` | Salva la partida en `localStorage`. |
| `F3` | Abre el selector de modo de presentación. |
| `F9` | Ejecuta la línea actual. |
| `Ctrl+L` | Limpia el registro. |
| `↑` / `↓` | Historial de comandos. |
| `Esc` | Cancela el comando armado o cierra el lector o el editor de rastros. |

El botón ⬇ de la barra superior y el comando `exportar` descargan la partida como `.json`. En el editor de rastros, `Ctrl+Enter` ejecuta todo el rastro y `F8` inicia el modo paso a paso.

### Convenciones

- **Fidelidad al original**: no se reescriben descripciones ni diálogos. Los mensajes nuevos solo van en modales o en contextos que el original no cubría. Única excepción: las tres fórmulas neutras de la introducción en `I_32` («una persona común», «su pareja», «a solas»), por indicación expresa.
- **Español** en todos los textos visibles al jugador (la obra es en español).
- **Un solo archivo**: `Fortaleza_I.html` contiene todo (CSS, JS, datos, SVG). Se mantiene así para portabilidad.
- **Mínimas dependencias**: solo el script externo `vercount` (contador de visitas). No hay frameworks ni build.

---

## 📜 Créditos

**Obra original:**
- Diseño y programación: **Miguel Enrique Cepero**
- Instituto de Informática, Universidad Central de Las Villas.
- Editado por Merchise Software.

**Reconstrucción web:**
- Diseño y programación: MaikelSZ
- HTML + CSS + JavaScript + SVG.
- Un solo archivo (dependencia mínima: script `vercount` para contador de visitas).
- Fiel al guion y a las mecánicas del original en Pascal.

La Fortaleza es un producto de Merchise Software. Esta reconstrucción se ofrece como homenaje, con el máximo respeto por la obra y su autor.

---

## ❓ Preguntas frecuentes

**¿Por qué un solo archivo y no una estructura modular?**
Portabilidad total: se abre desde el disco sin servidor ni build. La experiencia de "clic y jugar" era parte del espíritu del original (que también era un único `.EXE`).

**¿Puedo cargar mi partida en otro dispositivo?**
Puedes descargar la partida con el botón ⬇ o el comando `exportar` (`.json`). Para cargarla en otro dispositivo, importa ese JSON en `localStorage` bajo la clave `fortaleza_save`; la carga integrada sigue usando `localStorage`.

**¿Por qué el Troll hay que matarlo aunque le des el Polvo?**
Es una rareza del original que la versión web reproduce fielmente. Decisión tomada: se mantiene la fidelidad (ver `DOCwork/REPORTE CONTINUACION.md` §3.5).

**¿Por qué el porcentaje de progreso no llega a 100% como en otros juegos?**
En el original hay un bug (`Visits / 32` con `NRooms = 33`). La versión web usa `/50` (todas las habitaciones cuentan). Decisión tomada: mantener `/50` (ver `DOCwork/REPORTE CONTINUACION.md` §3.4).
