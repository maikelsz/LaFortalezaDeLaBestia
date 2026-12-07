# La Fortaleza

Reconstrucción web de **La Fortaleza**, la aventura conversacional en Pascal escrita por Miguel Enrique Cepero (Merchise Software) en la década de 1990 para DOS.

El jugador es un hombre común enviado a matar a "la Bestia" dentro de una fortaleza. Deberá explorar 50 habitaciones, resolver acertijos, enfrentarse a criaturas y destruir los cuatro Centros de la Bestia antes de poder vencerla.

---

## 🎮 Jugar

Abre `Fortaleza_I.html` en cualquier navegador moderno. No requiere servidor, instalación ni conexión a internet.

O en este vinculo: <https://maikelsz.github.io/LaFortalezaDeLaBestia/Fortaleza_I.html>

Todo el juego —datos, lógica, estilos y gráficos SVG— vive en **un único archivo HTML**.

---

## ✨ Características

- **50 habitaciones** y **~90 objetos** fielmente reconstruidos del original en Pascal.
- **Parser en español** con sinónimos (`ir`/`atravesar`/`cruzar`, `coger`/`tomar`, `matar`/`asesinar`, etc.).
- **Sistema de comandos armados**: los botones de acción (`mirar`, `ir`, `coger`…) están bajo la descripción de la sala; pulsa uno, haz clic en los objetos, y el comando se compone y ejecuta solo.
- **Puertas con estado compartido**: si abres una puerta y cruzas, en la habitación de enfrente ya aparece abierta.
- **Sprites SVG detallados** para objetos clave (roble, maza, pastel, pared, órganos, túnel, pozo, Atenea, Hermes, balanza).
- **Sombras de contacto** difusas bajo los objetos apoyados en el suelo (incluidos los que deja el jugador), escaladas con cada sprite.
- **Tooltips al pasar el ratón** sobre objetos en la escena SVG.
- **Guardado y carga** en `localStorage` con confirmación diegética.
- **Mapa opcional** con advertencia previa (el juego original recomendaba dibujarlo a mano).
- **Inventario**: un objeto por fila, icono SVG a doble tamaño, tooltip al pasar el ratón, descripción al hacer clic y barra de peso.
- **Objetos dejados en el suelo**: apoyan sobre la línea del suelo de cada sala, proyectan sombra de contacto y no se solapan con otros objetos.
- **Modales en el tono del juego** para introducción, ayuda, mapa, cargar y terminar.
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
| `salvar` / `cargar` | — | `salvar` |
| `terminar` | `abandonar` | `terminar` |
| `ayuda` | — | `ayuda` |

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

### Convenciones

- **Fidelidad al original**: no se reescriben descripciones ni diálogos. Los mensajes nuevos solo van en modales o en contextos que el original no cubría.
- **Español** en todos los textos visibles al jugador (la obra es en español).
- **Un solo archivo**: `Fortaleza_I.html` contiene todo (CSS, JS, datos, SVG). Se mantiene así para portabilidad.
- **Mínimas dependencias**: solo el script externo `vercount` (contador de visitas). No hay frameworks ni build.

---

## 🗺️ Roadmap

### Fase 2 — Pulido visual (prioridad alta)

- [x] Plantillas SVG por tipo de habitación (exterior, interior, órgano, jardín, laberinto, patio) — 6 fondos en `BACKGROUNDS`.
- [x] Rediseño del **Patio interior** (habitación 4): fondo `patio` con pavimento en espiral, columnas de mármol negro, hiedra, luciérnagas, farol animado y hojas que caen; sprites nuevos de Atenea, Hermes y la Balanza.
- [x] Cierre del **Patio interior**: muro perimetral de sillería, remate, contrafuertes y puertas encastradas con marcos de piedra (`ROOMRENDER/04_patio_interior.png`).
- [x] Retoque del **exterior** (habitación 1): torres almenadas, torre-puerta, portal con antorchas, puerta de roble oscura, roble rediseñado, nubes animadas y viñeta (`ROOMRENDER/01_exterior.png`).
- [x] Rediseño del **Salón de recepciones** (habitación 2): columnas colosales, portal con puerta de roble arquada (cerrada y abierta), puerta negra, monolito de mármol con trébol oculto, retrato de Hitchcock, alfombra, lámpara y estandarte (`ROOMRENDER/02_recepcion.png`).
- [x] Rediseño del **Puente de mármol** (habitación 27): plataforma rocosa, puerta secreta en la roca, estatua alada en hornacina, telaraña, araña, martillo, luna con halo y abismo (`ROOMRENDER/27_puente.png`).
- [x] Rediseño de la **Sala de juegos** (habitación 3): doce mesas con doce erizos cada una, hornacina con puerta de cristal y escalera de 39 peldaños (cerrada/abierta), puertas negra y azul, candelabros y polvo suspendido (`ROOMRENDER/03_sala_de_juegos.png`).
- [x] Rediseño de la **Biblioteca** (habitación 6): estanterías colosales con servilletas, galería, atril con libro-portal, mesa de lectura, lámpara de araña, escalera de mano, puerta verde y puerta de gigantes de madera (cerrada/abierta) (`ROOMRENDER/06_biblioteca.png`).
- [x] Sombras difusas de contacto bajo los objetos apoyados en el suelo; aplicadas a las habs. 1, 2, 4, 27, 3, 6, 13, 12, 14, 15, 16 y 10, con entradas explícitas para bases especiales (libro, ciclo, trébol, cedro).
- [x] Fuego animado con el helper `animatedFlame` en antorchas, velas, candelabros y lámparas; `ant6` conserva su estado apagado con humo.
- [x] Grafo de comunicación de `ROOMS` y orden BFS por niveles (`DOCwork/GRAFO_BFS.md`).
- [x] Rediseño del **Jardín** (habitación 13): fondo dedicado `jardin` con muralla almenada, torres, cinco hornacinas con puertas, fuente, plazuela, lechos de flores, enredaderas/trepadoras y cedro completo cuya copa alcanza la muralla (`ROOMRENDER/13_jardin.png`).
- [x] **Jardín falso** (habitación 50): reutiliza la planta, las hornacinas y las puertas de la 13; las cuatro puertas ordinarias son trampas que llevan a la celda 26 y la de hierro guarda el acertijo que conduce al Salón de los elegidos (30). La inscripción avisa de que no es el Jardín verdadero. La variante visual conserva la planta y las puertas, pero añade lavado oliva, yedra seca, agua estancada y una segunda luna reflejada; el segundo retoque (`I_28`) integra el agua en el pilón sin tapar la base, mueve la luna a la izquierda, estrena la copa aparasolada `cedro50` y sustituye la topiaria por matas silvestres con espinas. Render `ROOMRENDER/50_jardin_falso.png`.
- [x] **Laboratorio de la Bestia** (habitación 10): bóveda verdosa, ventanal de alquimista, estanterías con homúnculos, mesa de trabajo en perspectiva, hogar con fuego y repisa de doce frascos variados, estante estrecho entre la puerta y el hogar, dos candelabros, máquina del tiempo al 200 % y puerta prohibida ampliada un 30 % y encajada en su hornacina. Render `ROOMRENDER/10_laboratorio_bestia.png`.
- [x] **Cuarto del guerrero** (habitación 9): suelo de losas en perspectiva, puerta roja ampliada un 20 %, armero vacío en la tercera junta con colgador de armadura, escudo heráldico de cruz invertida y bestia junto a la ventana, cama invertida con cabecero a la derecha y trampilla debajo, candelabro de pie bajo la ventana, candelabro de techo, mesita con vendajes sobre alfombra ovalada, cofre al extremo izquierdo y segunda alfombra. Rotura de la cama y enlace a la Sala de armas probados. Render `ROOMRENDER/09_cuarto_guerrero.png`.
- [x] **Sala de armas** (habitación 11): fondo dedicado `salaArmas11` en perspectiva de un punto de fuga, techo artesonado con vigas robustas y ménsulas, paredes laterales de sillería, tres banderolas alegóricas (león, torre con serpiente y testa de toro), armadura central sobre basa y mosaico circular, espada y daga entre las banderolas, arco y látigo en la pared izquierda, lanza en la derecha, ariete sobre caballetes altos a la izquierda y trampilla abierta con escala de cuerda hasta el suelo. Render `ROOMRENDER/11_sala_armas.png`.
- [x] Rediseño de los **Baños de la Bestia** (habitación 12): fondo dedicado `banos` con bóveda y columnata, estanque de brocal monumental, surtidor con la cabeza de la Bestia, hornacina de la puerta verde, espejo con el reflejo del caballero y el Troll, velas, musgo y ondas de impacto en el agua. Aceptada el 17/11/2026; render en `ROOMRENDER/12_banos.png` e `I_11` archivado en `DONE/`.
- [x] Rediseño de la **Alcoba de la doncella** (habitación 14): fondo dedicado `alcoba` con bóveda, sillería húmeda y musgo; cama de dosel bajo con cabecero acolchado, cortinas recogidas y farolillo animado; tocador con espejo ovalado y banqueta; altar del corazón, rosario, miniatura y cuadro pintado de negro; escaparate dorado a la izquierda del lecho y puerta oculta de cristal a la derecha, velada a medias por una cortina de terciopelo frío; dos alfombras gastadas. Aceptada el 18/11/2026; render en `ROOMRENDER/14_alcoba.png` e `I_12` archivado en `DONE/`.
- [x] Rediseño de la **Sala de infusiones** (habitación 15): fondo dedicado `infusiones` con ventanal nocturno, puertas encastradas, candelabro de velas gastadas, mesas dispersas, arpía con manos y patas visibles, y cigarro en la mesita baja derecha. Aceptada el 19/11/2026; render en `ROOMRENDER/15_infusiones.png` e `I_13` archivado en `DONE/`.
- [x] Rediseño de los **Calabozos** (habitación 16): fondo dedicado `calabozos` con bóveda baja, sillería húmeda, celda enrejada, reja seca, cadenas, antorchas, gotera sobre el charco derecho, suelo de losas en perspectiva, vasijas (una rota), paraguas cerrado colgante y esqueleto caído de costado. Aceptada el 19/11/2026; render en `ROOMRENDER/16_calabozos.png` e `I_14` archivado en `DONE/`.
- [x] Rediseño del **Pasillo del Laberinto** (habitación 31): fondo y primer plano dedicados `labyrinth31`; tres puertas idénticas —izquierda, fondo y derecha— con proyección de un punto, hoja llena y sin llave; techo bajo sin luz cenital, solo el resplandor bajo las hojas; sillería rocosa con faltantes, grietas y musgo; suelo de losas rotas; grabados rupestres laberínticos en muros, dintel y suelo. Cerrada el 28/11/2026; render en `ROOMRENDER/31_pasillo_laberinto.png` e `I_20` como copia de trabajo.
- [x] **19 pasillos únicos del Laberinto (31–49):** misma planta y mismas puertas para todos, pero un tema propio por sala en `THEMES` (paleta, grabados, suelo, prop, colgante y luz). Props: derrumbe, pozo, huesos, hongos, boquete, cadenas, charco, altar, ojos, araña, grilletes, estatua caída, raíces, manantial, velas, bloques, cuervos y salida luminosa. Renders `ROOMRENDER/31_pasillo_laberinto.png` … `ROOMRENDER/49_pasillo_laberinto.png`.
- [x] **Salón de los elegidos** (habitación 30): fondo dedicado `salonElegidos30` con techo artesonado, óculo y haz cálido; seis estatuas de los elegidos sobre pedestales y seis lámparas de oro a media altura del paño, una por busto; dos braseros dorados. Puerta dorada con el acertijo del alfabeto probado (`cdfghjklmnopqruvwxyz` → 22). Render `ROOMRENDER/30_salon_elegidos.png`.
- [x] **Cerebro de la Bestia** (habitación 22): fondo dedicado `cerebro22` con bóveda craneal de hueso y suturas, circunvoluciones anchas con surcos, vasos y neuronas, pliegues laterales en perspectiva, suelo de fibras con tarjetas caídas, tarjetero central de hueso con 56 tarjetas, manos invisibles fantasmales, pedestal vertebral y núcleo palpitante; inscripción propia `insc22`. La antorcha destruye el centro sin alterar la victoria. Render `ROOMRENDER/22_cerebro_bestia.png`.
- [x] **Salón de cristal** (habitación 25): fondo dedicado `salonCristal25` con tríptico de tres vanos, rosetón caleidoscópico, espejos laterales de tres paneles con prismas, suelo de estrella de ocho puntas y escenario con haz de luz; puertas dedicadas de cristal (`cd25`), tela (`fd25`) y heptágono triangular (`td25`), y bailarina en punta rediseñada. Lógica probada: `Agua` → 24, tela → 26, `Rumpelstinsin` → 17; la bailarina cambia de pista al recibir la `Máquina del tiempo`. Render `ROOMRENDER/25_salon_cristal.png`.
- [x] **Boca de la Bestia** (habitación 17): fondo dedicado `boca17` con boca frontal orgánica —dos arcadas dentales irregulares, encías, lengua texturada, paladar de rugas anchas con luz asimétrica y úvula sobre el velo del paladar—, primer plano `boca17Foreground` y puertas dedicadas `renderThroat17` (garganta → 18) y `renderTriangularDoor17` (triangular → 25). Lógica probada: `Rumpelstinsin` desde la 25 abre ambas triangulares; la garganta va y vuelve de la 18. Render `ROOMRENDER/17_boca_bestia.png`.
- [x] **Interior de la Bestia** (habitación 18): fondo dedicado `interior18` con caja torácica orgánica —columna vertebral, cuatro pares de costillas irregulares, columnas de carne, pleuras y diafragma—, cuatro bocas diferenciadas (garganta cálida, esófago peristáltico, tráquea cartilaginosa y arteria cortada) y losa de hueso grabada; primer plano `interior18Foreground`. `garganta18` reutiliza `renderThroat17` y `renderEsophagus18`/`renderTrachea18`/`renderArtery18` llevan a 20/19/21 con sus objetos; las tres puertas peligrosas se ven abiertas pero matan sin el objeto. Render `ROOMRENDER/18_interior_bestia.png`.
- [x] **Pulmones de la Bestia** (habitación 19): fondo dedicado `interior19` con dos pulmones lobulados asimétricos y textura orgánica —moteado celular, grano, venas, nódulos linfáticos y fisuras anchas recortadas y desenfocadas—, árbol bronquial y diafragma con corrientes de aire; centro alveolar dedicado `pulmones` con racimo irregular de sacos y puerta `renderTrachea19` con tubo cartilaginoso vertical de arcos anidados; primer plano `interior19Foreground`. La tráquea vuelve a la 18 y el centro solo cae con `Espada`, con la confesión del látigo y el estómago. Render `ROOMRENDER/19_pulmones_bestia.png`.
- [x] **Estómago de la Bestia** (habitación 20): fondo dedicado `interior20` con pared de rugas gástricas gruesas y serpenteantes, moteado mucoso, poros, venas, cardia sin anillo, píloro cerrado, gotas, vapor y charco ácido por capas con espuma, burbujas y esqueletos sumergidos; puerta `renderEsophagus20` con cardia asimétrica de lumen oblicuo y garganta profunda, sin flecha verde; centro `estomago` con saco en J, cardias fruncido, píloro con esfínter, vasos, rugas, linfonodos y úlcera necrótica ladeada. La puerta vuelve a la 18 y el centro solo cae con `Látigo`, con la confesión del estómago. Render `ROOMRENDER/20_estomago_bestia.png`.
- [x] **Corazón de la Bestia** (habitación 21): fondo dedicado `interior21` con cámara ventricular de pared gruesa y haces miocárdicos en capas por izquierda, derecha, techo y borde inferior, ostium de la arteria, charco de sangre por capas, gotas, halo pulsante y motas; puerta `renderArtery21` con ostium aórtico asimétrico, tres valvas retraídas, annulus fibroso, láminas rotas, grasa adventicia, túnel profundo, desgarro intimal, coágulo y hebras, sin flecha verde; centro `corazon21` con masa ventricular en pera inclinada, base auricular integrada sin aurículas globosas ni orejuela, aorta y tronco pulmonar fuera del encuadre, coronarias con ramas, venas, grasa, haces anchos, fibras, fisuras y surco AV oscuro. La arteria vuelve a la 18 y el centro solo cae con `Daga`, con la confesión del cerebro y el fuego. Render `ROOMRENDER/21_corazon_bestia.png`. Nuevo artefacto `Fortaleza_I_24.html`; `Fortaleza_I_23.html` conserva la limpieza global.
- [x] **Cueva del Minotauro** (habitación 29): fondo dedicado `cueva29` con gruta de estratos anchos, placas de roca, relieves, repisas, estalactitas gruesas y suelo de lajas con grava, charcos y huesos; siete antorchas (seis encendidas, `ant6` apagada) y la marca rascada `III` bajo la central; trono de rocas con corona dentada de seis dientes, brazos con calaveras y cojín granate; minotauro taurino sentado con ojos ámbar estrechos, ceño en V, anillo de bronce, melena, cicatrices, brazaletes y faldón de cuero. Puerta `renderCaveDoor29` de roca y madera con peldaños en el túnel, abierta contra la jamba y sin flecha verde. La puerta lleva a la 47 y el minotauro solo cae con `Espada`, con la confesión de la antorcha del número divino. Render `ROOMRENDER/29_cueva_minotauro.png`. Nuevo artefacto `Fortaleza_I_25.html`; `Fortaleza_I_24.html` conserva el cierre de la 21.
- [x] **Limpieza global de flechas verdes de las puertas** (6/12/2026): retiradas las 21 flechas `fill="#4ade80"` de todos los renderizadores de puertas (garganta 17, esófago/tráquea/arteria 18, tráquea 19, triangular 17, espejo 14, bronce/postigo 27, arqueadas, dorada 30, verde 12, pasillos del Laberinto, cristal 24, cristal/tela 25, antesala 28 y puerta genérica). Se conservan las flechas de mapa e historial. Barrido de las 50 habitaciones con puertas cerradas y abiertas: 0 flechas verdes y 0 errores de consola. Renders regenerados de la 17, 18 y 19. Nuevo artefacto `Fortaleza_I_23.html`; `Fortaleza_I_22.html` conserva el cierre de la 20.
- [x] Recorrido BFS con render por habitación en `ROOMRENDER/`: hechas 1, 2, 3, 4, 5, 6, 7 (cámara alta y baja), 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31–49 y 50 de 50 (50 cerradas); el Corazón de la Bestia (21) queda cerrado con la cámara ventricular y el corazón integrado, la cueva del Minotauro (29) con la gruta, el trono de rocas y el minotauro, y el Jardín falso (50) con su variante visual enferma sin cambiar planta ni puertas (I_28). Las flechas verdes ya están retiradas de todas las puertas. El BFS visual queda completo.
- [x] **Fuente del Jardín (habitación 13):** animar el agua que cae del surtidor y añadir ondas concéntricas de impacto donde el agua golpea el pilón. **Hecho y verificado (2/12/2026):** caída animada, gotas, ondas en la taza alta, desbordamiento y ondas concéntricas en el pilón (`ROOMRENDER/13_jardin.png`).
- [x] **Regla de puertas y nichos (`GUIA_DISENO.md` §2):** hoja que llena el marco, nicho a medida, sin superposiciones y sin flechas verdes superpuestas. Aplicada en las habitaciones rediseñadas (8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 27, 28, 29, 30, 31–49 y 50); obligatoria en cada rediseño futuro.
- [x] Iconos por objeto — 60 sprites SVG en `SPRITES` (exterior y sprites detallados desde I_3).
- [x] Paleta de puertas gastada (azul polvoriento, verde salvia, rojo ladrillo, ocre, oro viejo…) con desgaste y canto claro, legible en salas oscuras; renders de las hab. 1, 4, 2, 27, 3, 6, 13 y 12 regenerados.
- [ ] Migrar los sprites a `<symbol>` reutilizables.
- [ ] Animación de transición entre habitaciones.
- [ ] Indicador visual de armado en el objeto clicado.

#### Cierre de la fase 2 (6/12/2026)

La fase de pulido visual queda cerrada con las **50 habitaciones** rediseñadas y renderizadas en `ROOMRENDER/`, el BFS visual completo y la auditoría global sin errores. Como cierre se añadió la documentación de muerte, la restauración de las cadenas originales y la verificación de juego:

- **`Fortaleza_I_30.html`** restaura las cadenas de la tabla `key` de `FORT1.PAS` (`Rumpelstinskin`, `Nombus Rostomelaris`, pista completa del Trébol, textos del Escaparate, la Bruja, el Homúnculo, la Arpía, los centros y la inscripción de la 22) sin tocar salas, puertas ni SVG. Parte de `I_29`, que corrige el motor de muerte: aviso inmediato en `die()`, `execute()` inerte tras morir y comprobación del `dangerlink`/`dangerlink2` antes de `moveTo`.
- **`DOCwork/CONDICIONES_MUERTE.md`** contrasta las 8 puertas peligrosas y la muerte voluntaria con `FORT1.PAS`/`CASTLES.PAS`, e incluye la verificación dinámica.
- **`DOCwork/CADENAS_SECRETAS.md`** decodifica las **47 cadenas** de la tabla `key` (desplazamiento −20 y CP850) con su uso y las correcciones aplicadas en `I_30`.
- **`DOCwork/PLAYTHROUGH_I_30.md`** recoge la ruta de victoria de **139 pasos** y los escenarios límite.
- **Verificación:** 139 pasos de victoria y 81 comprobaciones dirigidas (11 muertes, 7 bloqueos) sin fallos; 30 comprobaciones de cadenas sin fallos; barrido dinámico 577/0; render de 50 salas × 3 estados con 0 errores.

### Fase 3 — Contenido completo (prioridad media)

- [ ] Modal "Consejos" con el texto íntegro de `ADVIC.PAS`.
- [ ] Modal "Introducción" con el texto íntegro de `INSTR1.PAS` (paginado).
- [ ] Sonidos con Web Audio API (réplica de `Sounds.pas`), conmutables.

### Fase 4 — Ergonomía (prioridad media)

- [ ] Autocompletado en el input (`Tab`).
- [ ] `Ctrl+L` (cls), `F1` (repetir último), `F2` (salvar), `F9` (ejecutar).
- [ ] Exportación de partida como `.json` descargable.
- [ ] Editor de rastro (`.trk`): cargar y ejecutar paso a paso.

### Fase 5 — Refinamiento (prioridad baja)

- [x] Decisión sobre el porcentaje de progreso: **resuelta** — se usa `/50` (ver `DOCwork/REPORTE CONTINUACION.md` §3.4).
- [x] Decisión sobre el Troll y el Polvo Mágico: **resuelta** — se mantiene la fidelidad: el Troll debe morir (ver §3.5).
- [ ] Modo CRT / mono opcional.
- [ ] Modo "asistido" con guía lateral.

---

## 📜 Créditos

**Obra original:**
- Diseño y programación: **Miguel Enrique Cepero** ([[]])
- Instituto de Informática, Universidad Central de Las Villas.
- Editado por Merchise Software.

**Reconstrucción web:**
- HTML + CSS + JavaScript + SVG.
- Un solo archivo (dependencia mínima: script `vercount` para contador de visitas).
- Fiel al guion y a las mecánicas del original en Pascal.

La Fortaleza es un producto de Merchise Software. Esta reconstrucción se ofrece como homenaje, con el máximo respeto por la obra y su autor.

---

## 📄 Licencia

*(Pendiente de definir. Mientras tanto, la obra original permanece bajo los derechos de su autor y Merchise Software; esta reconstrucción web se distribuye con fines educativos y de preservación.)*

Si vas a redistribuir o modificar el proyecto, ponte en contacto con el autor original o con la comunidad que mantiene esta reconstrucción.

---

## ❓ Preguntas frecuentes

**¿Por qué un solo archivo y no una estructura modular?**
Portabilidad total: se abre desde el disco sin servidor ni build. La experiencia de "clic y jugar" era parte del espíritu del original (que también era un único `.EXE`).

**¿Puedo cargar mi partida en otro dispositivo?**
Sí, si exportas el `localStorage` manualmente o (en el futuro) cuando se implemente la exportación `.json` (Fase 4).

**¿Por qué el Troll hay que matarlo aunque le des el Polvo?**
Es una rareza del original que la versión web reproduce fielmente. Decisión tomada: se mantiene la fidelidad (ver `DOCwork/REPORTE CONTINUACION.md` §3.5).

**¿Por qué el porcentaje de progreso no llega a 100% como en otros juegos?**
En el original hay un bug (`Visits / 32` con `NRooms = 33`). La versión web usa `/50` (todas las habitaciones cuentan). Decisión tomada: mantener `/50` (ver `DOCwork/REPORTE CONTINUACION.md` §3.4).

**¿Dónde consigo el código Pascal original?**
El fuente está disponible en archivos como `FORT1.PAS`, `CASTLES.PAS`, `ADVIC.PAS`, `INSTR1.PAS`, etc., conservados por la comunidad de preservación de software en español. El reporte del guion hace referencia continua a ellos.

---

**Disfruta de La Fortaleza. Y recuerda: tenga siempre lápiz y papel a mano.**
