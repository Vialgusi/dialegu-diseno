# Lector de obras: libros plegables y canciones

> **Ficha de herramienta · revisión 1 · 02-12-2026**  
> **Productos** · Leer, Sistematízame y Encuentros (escucha con letra en el muro).

## 1. Para qué sirve y en qué momento del viaje

Un proceso o una comunidad produce obras para compartir: un libro plegable que cuenta lo vivido, una canción que lo dice en otro lenguaje. El lector de obras sirve para tres cosas:
- **leerlas o escucharlas bien,** con la calidad de un objeto editorial y no como un archivo adjunto;
- **conversar sobre ellas** con aportes anclados a una página o a un verso;
- **llevarlas a otros:** un enlace, una tarjeta para compartir o la proyección en un encuentro.

**Momento del viaje:** *compartir lo aprendido y dejar que vuelva enriquecido*. En Sistematízame es el momento `compartir` («Compartimos lo aprendido · ¿Cómo usamos lo que aprendimos?»).

Hay dos subtipos con el mismo esqueleto:

| Subtipo | Obra | Ancla del aporte | Implementación de referencia |
|---|---|---|---|
| **L1 · Libro** | Libro plegable o álbum ilustrado, una imagen por página | Página, con punto `x,y` opcional sobre la imagen | Leer: `books/read.blade.php`, `book-reader-core.js` (PageFlip), `aportes-core.js` y `aportes-mesa.js` |
| **L2 · Canción** | Audio (o video), portada ilustrada, letra por secciones y créditos | Verso, con segundo de la grabación opcional | Sistematízame, `CancionesProceso.php:19` y `ObrasAportesController.php:49` |

## 2. Quién hace qué

- **Quien prepara** (curaduría, equipo): sube la obra, escribe su presentación y sus créditos, elige quién la ve y abre o cierra los aportes. Decide si la obra se puede compartir fuera del grupo.
- **Quien lee o escucha:** recorre la obra, deja aportes anclados, lee los de las demás personas y comparte el enlace cuando la obra lo permite.
- **Proyección:** en un encuentro, la obra a pantalla completa. El libro pasa página a página y la canción muestra la letra grande, con el verso que suena resaltado.

## 3. Anatomía, en orden de lectura

1. **Estante:** las obras del espacio en tarjetas, con su portada, título, tipo (libro o canción), duración o número de páginas y cuántos aportes tienen.
2. **Ficha de la obra:** una presentación breve, los créditos (texto, ilustración, música y voces), de dónde salió y la licencia o el permiso de uso.
3. **La obra:**
   - **Libro:** un libro abierto que pasa páginas, con controles en el escritorio y una barra fija en el teléfono, pantalla completa y retoma de la última página leída;
   - **Canción:** la portada grande, un reproductor y la letra por secciones (intro, verso, coro). Si la letra trae tiempos, el verso que suena se resalta y un toque en un verso salta a ese momento.
4. **Aportes sobre la obra:** postits en la página o marcas al lado del verso, con su conteo, y un botón para ocultarlos y leer limpio.
5. **Diálogo:** un panel con todos los aportes, filtrable por tipo y por página o sección.
6. **Compartir:** copiar el enlace, una tarjeta con la imagen de la obra para mensajería y un código QR para imprimir o proyectar.

## 4. Comportamientos comunes (norma)

1. **Vocabulario de lectura.** Una obra publicada se conversa, no se revisa. Los tres tipos de aporte son **`Me gustó` · `Me hizo pensar` · `Una idea`**, con las claves `works` · `improve` · `suggestion` de Leer, para compartir almacenamiento, colores y filtros. El vocabulario editorial («Lo que funciona», «Por mejorar», «Sugerencia») queda para las mesas de revisión, no para el lector.
2. **Ancla siempre explícita.** Todo aporte dice dónde cae: la página (y el punto, si lo hay) o el verso (y el segundo, si lo hay). Un aporte sin ancla va a la obra completa.
3. **Aportes breves y en el estado del Glosario.** Hasta 280 caracteres, en los estados `publicado` · `retirado` · `oculto`. La persona autora puede retirar el suyo; quien modera puede ocultarlo, y nada se borra en silencio.
4. **Permiso de la obra antes de compartir.** Cada obra declara `solo_grupo` o `publicable`, como la Galería. Sin `publicable`, no hay enlace abierto, tarjeta ni QR, y los archivos se sirven solo por ruta autorizada, nunca por URL pública del almacenamiento.
5. **Los aportes no viajan con la obra.** El enlace compartido muestra la obra; los aportes del grupo se ven solo con sesión y acceso, salvo que la persona marque el suyo como publicable y la obra lo permita.
6. **Accesible y liviano.**
   - Cada página del libro tiene texto alternativo, y la letra de la canción es texto real: nunca imagen.
   - Hay foco visible y navegación por teclado: flechas para pasar página y espacio para reproducir o pausar.
   - El audio no arranca solo.
   - En el teléfono, las imágenes cargan por demanda.
7. **Proyección sin cuentas.** El modo de pantalla completa no muestra nombres ni aportes, salvo que quien facilita los encienda.

## 5. Configuración

- **Por obra:**
  - tipo, título, presentación y créditos;
  - archivos: las páginas en orden, o el audio, la portada y la letra;
  - permiso: `solo_grupo` o `publicable`;
  - aportes abiertos o cerrados.
- **Por herramienta:**
  - si los aportes salen de inmediato o pasan por aprobación (en Leer, los libros sueltos piden aprobación previa);
  - si se ven los postits sobre la página por defecto.

## 6. Tabla de paridad

Corte del 12-12-2026 por lectura de código. E = Encuentros y U = Comunidades en Web-Dialegu `origin/develop` (`374468289`). S = Sistematízame `origin/main` (`63133ac`). C = Cocrear `origin/espejo/develop` (`6b701e8`). Las referencias indican archivo y línea inicial. Una función similar no implica que se compartan permisos ni pantallas. Leer queda sin verificar. La referencia histórica del 02-12-2026 es `main` en `8c97495`.

| Comportamiento | Sistematízame | Encuentros |
|---|---|---|
| Libro | Lectura por páginas, pantalla completa, Diálogo filtrable por tipo y página, estado anunciado y enlaces sin JavaScript. `espacios/libros/read.blade.php:13–27,42–51`. | Lector equivalente sin verificar. |
| Ancla | Página y punto opcionales. En canción se valida sección, verso y segundo. `ObrasAportesController.php:42–54,132–137`. | El muro incorpora música y letra. Ancla por verso sin verificar. `desk-tool-notes.blade.php:2`, `ConciertoDialogicoService.php:40,68`. |
| Lenguaje | «Me gustó», «Me hizo pensar», «Una idea». `ObrasProceso.php:21`. | Preguntas propias del muro. `desk-tool-notes.blade.php:7–16`. |
| Permiso y moderación | Permiso por obra. El público no recibe aportes privados. Mostrar tras moderar conserva el retiro propio. `LibrosProceso.php:37`, `CancionProcesoTest.php:173,263–315`. | El muro excluye notas privadas de la proyección. Permiso por obra sin verificar. `ProyeccionVivaTest.php:155`. |
| Edición y salida | Protege los versos con aportes y conserva las anclas al editar. Hay imprimible con control de acceso. `CancionesProceso.php:48`, `LibroProcesoTest.php:380,541–562`. | Impresión y QR por obra sin verificar. |

## 7. Brechas y siguiente paso

1. Comparar el lector de S con Leer cuando se pueda revisar su código. Conservar el acceso por página sin JavaScript.
2. En E, ofrecer anclaje por verso si se necesita comentar la letra. Mantener abierta la posibilidad de comentar la obra completa.
3. Adoptar la prueba de S sobre lectura pública sin acceso a los aportes en cualquier producto que publique obras del grupo.

## 8. Decisiones que la afectan

- **Glosario:** estados de aporte (`publicado` · `retirado` · `oculto`) y permiso de imagen (`solo_grupo` · `publicable`), los mismos de la [Galería](galeria.md).
- **Muro de aportes:** el redactor flotante y la marca fantasma de Leer ([muro-aportes.md](muro-aportes.md), brecha 2).
