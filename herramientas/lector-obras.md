# Lector de obras: libros plegables y canciones

> **Ficha de herramienta · revisión 1 · 02-12-2026**  
> **Productos:** Leer Dialegu (visor de libros con aportes, panel de audio), Sistematízame (por construir: `libros_proceso` y `canciones_proceso`) y Web-Dialegu (Diálogos musicales, sin aportes).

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
| **L2 · Canción** | Audio (o video), portada ilustrada, letra por secciones y créditos | Verso, con segundo de la grabación opcional | No existe todavía como herramienta participativa |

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

*Verificada el 02-12-2026 en: Leer (`main` 8c97495; `books/read.blade.php`, `book-reader-core.js`, `aportes-core.js`, `aportes-mesa.js`, `BookAnnotation.php`), Sistematízame (`main` 7fec5b4; `config/procesos-sistematizacion.php`, sin la herramienta) y Web-Dialegu (`home.blade.php`, Diálogos musicales; `SharedWorkspace.php`, `conCancion` del muro de aportes).*

| Comportamiento | Leer | Sistematízame | Web-Dialegu |
|---|---|---|---|
| **L1 · Libro que pasa páginas** | ✓ PageFlip, escritorio y teléfono, pantalla completa, retoma de lectura | ✗ | ✗ |
| **Aportes anclados a página y punto** | ✓ postits con `page_number`, `position_x` y `position_y` | ✗ | ✗ |
| **Vocabulario de lectura** | ✓ `tiposSegunModo('reading')` | — | — |
| **Panel de diálogo filtrable** | ✓ Observador (por tipo y por libro) | — | — |
| **Moderación** | ✓ aprobación previa en libros; retroalimentación en el admin | — | — |
| **L2 · Canción con letra y aportes por verso** | ✗ (panel de audio del libro, sin letra ni aportes) | ✗ | Parcial: escucha en Diálogos musicales, sin aportes |
| **Permiso `solo_grupo` / `publicable` por obra** | ✗ (los libros son del catálogo) | ✗ (existe en la Galería) | ✗ |
| **Compartir: enlace, tarjeta y QR** | Enlace del libro | ✗ | ✗ |
| **Proyección** | Pantalla completa | ✗ | ✗ |

## 7. Brechas y siguiente paso

1. **Llevar L1 a Sistematízame desde Leer, sin rediseñar.** Se porta el núcleo (`book-reader-core.js`, `aportes-core.js` y la mesa de aportes) y se adapta el almacenamiento a los aportes del espacio. Cuando las dos copias se estabilicen, el núcleo del lector y de los aportes pasa a `@dialegu/diseno`.
2. **Construir L2 en Sistematízame primero,** porque es donde hay canciones de procesos que compartir. Leer puede adoptarla después para sus playlists.
3. **Adoptar en Leer el permiso por obra** cuando lea libros de procesos o de comunidades que no son del catálogo.

## 8. Decisiones que la afectan

- **Glosario:** estados de aporte (`publicado` · `retirado` · `oculto`) y permiso de imagen (`solo_grupo` · `publicable`), los mismos de la [Galería](galeria.md).
- **Muro de aportes:** el redactor flotante y la marca fantasma de Leer ([muro-aportes.md](muro-aportes.md), brecha 2).
