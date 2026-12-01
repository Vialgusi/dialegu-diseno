# Galería de obras y experiencias

> **Ficha de herramienta · revisión 1 · 30-11-2026**  
> **Productos:** Web-Dialegu (`galeria`, `album_fotografico`, `CommunityGallery`), Sistematízame (`galeria_iniciativas`, `galeria_fotos`, `galeria` de práctica) y Cocrear (`galeria_proyectos`, `galeria_reflexiva`). Leer (estante editorial) y Bitácora no entran en esta familia participativa.

## 1. Para qué sirve y sus tres subtipos sanos

Hoy existen ocho implementaciones distintas bajo el nombre «galería». Para ordenar sin destruir usos legítimos, el Referente reconoce **tres subtipos claros**, cada uno con su nombre recomendado para el usuario:

| Subtipo | Nombre sugerido | Para qué sirve | Implementaciones actuales |
|---|---|---|---|
| **G1 · Exposición curada de reflexión** | *Galería de reflexión* (o *Galería de fotografías*) | El equipo cura hasta 8 obras/fotografías con una pregunta guía; el grupo las recorre y deja **miradas** y reacciones emocionales. | Encuentros (`galeria`), Sistematízame (`galeria_fotos`), Cocrear (`galeria_reflexiva`) |
| **G2 · Muestra colectiva de experiencias o proyectos** | *Galería de experiencias* / *Galería de proyectos* | Cada persona o equipo publica su propia ficha (relato, fotos o enlaces, territorio) y el grupo la recorre, filtra y comenta. | Sistematízame (`galeria_iniciativas`), Cocrear (`galeria_proyectos`), Comunidades (`CommunityGallery`) |
| **G3 · Álbum o archivo de memoria visual** | *Álbum del encuentro* / *Aprendizajes* | Registro abierto de fotos del evento o piezas breves anónimas curadas antes de publicar. | Encuentros (`album_fotografico`), Sistematízame práctica (`galeria`) |

**Momento del viaje:** *ver el trabajo o la memoria del grupo en conjunto, reconocer lo ajeno y conversar sobre ello*.

## 2. Quién hace qué
- **Quien facilita / curaduría:** en G1 sube y ordena las obras y fija la pregunta curatorial; en G2 y G3 define los campos, modera (ocultar/destacar) y aprueba permisos de publicación fuera del grupo.
- **Quien participa:** en G1 recorre y deja miradas (≤ 280 caracteres, ancla opcional en la imagen) y reacciones; en G2 sube, edita o retira su propia ficha con fotos y deja comentarios/miradas en las de otras personas; en G3 sube fotos con pie o envía piezas a curaduría.

## 3. Comportamientos comunes (norma para los tres subtipos)
1. **Consentimiento explícito por foto o pieza:** toda imagen subida declara si es `solo_grupo` o `publicable`. Las imágenes privadas jamás se sirven por URL pública sin verificar acceso; se reprocesan (WebP/PNG limpio) eliminando metadatos sensibles.
2. **Privacidad territorial:** en contextos comunitarios o de memoria (Sistematízame), la ubicación usa municipio/centroide oficial, nunca dirección exacta ni GPS personal.
3. **Reacciones homogéneas en G1:** las tres reacciones de reflexión son siempre **`conmueve` · `interroga` · `reconozco`** (con texto visible, nunca solo ícono, y apagables por configuración).
4. **Moderación reversible:** ocultar una obra, ficha o mirada la saca de la vista pública y de proyección sin destruir el registro de auditoría.
5. **Comentarios cerrables:** quien facilita puede abrir o cerrar comentarios sin ocultar las piezas ya publicadas.
6. **Accesibilidad:** texto alternativo obligatorio o derivado claro en imágenes, navegación de sala/cuadrícula por teclado, foco visible de 3 px y vista alternativa legible cuando haya mapa o sala 3D.

## 4. Tabla de paridad entre productos

*Verificada el 30-11-2026 en: Encuentros (`GaleriaService.php`, `AlbumService.php`), Sistematízame (`GaleriaExperiencias.php`, `GaleriaFotos.php`, `EspacioGaleria.php`, `ExportacionInterna.php`), Cocrear (`GaleriaProyectosSpec.php`, `GaleriaReflexivaSpec.php`).*

| Comportamiento | Web-Dialegu (`galeria` · `album`) | Sistematízame (`galeria_iniciativas` · `galeria_fotos`) | Cocrear (`galeria_proyectos` · `galeria_reflexiva`) |
|---|---|---|---|
| **G1 · Exposición curada (≤ 8 obras + miradas)** | ✓ `galeria` (hasta 8 obras, 10 miradas/obra, ancla en punto) | ✓ `galeria_fotos` (hasta 8 obras, 10 miradas/obra, ancla en imagen) | ✓ `galeria_reflexiva` (estaciones curadas + guía de entrevista) |
| **Reacciones `conmueve / interroga / reconozco`** | ✓ | ✓ (en `galeria_fotos`) | ✓ (en `galeria_reflexiva`, apagadas por defecto) |
| **G2 · Fichas subidas por participantes** | Solo en Comunidades (`CommunityGallery`) | ✓ `galeria_iniciativas` (relato ≤ 150 palabras, hasta 3 fotos, apoyo citado) | ✓ `galeria_proyectos` (demo, repo, captura, herramientas IA, prompt clave) |
| **Vistas disponibles** | Sala / cuadrícula | 3 vistas en experiencias: sala, mapa (DANE), cuadrícula | 5 vistas en proyectos (`sala`, `cuadricula`, `mapa`, `recorrido`, `bento`); 3 en reflexiva (incluye sala 3D) |
| **Comentarios en fichas de participantes** | Reacciones y hoja de salida en Comunidades | 3 preguntas configurables (`iniciativa_respuesta`), cerrables por equipo | Miradas ≤ 280 chars con ancla opcional `x,y` + `me_gusta` opcional |
| **Historial al editar ficha propia** | ✗ | Edición directa (registro en `RegistroCambios` si la edita el equipo) | ✓ Historial con restauración (`aporte_revisiones`) |
| **Permiso `solo_grupo` vs `publicable`** | ✓ Original privado hasta permiso | ✓ (`espacio` vs `publicar`; controla `lectura_abierta`) | ✓ (`solo_grupo` vs `publicable`) |
| **Agentes de IA (borradores firmados)** | ✗ | ✗ | ✓ En ambas galerías (`solo_personas` o `delegacion`) |
| **Proyección en sala** | ✓ Proyección Viva (en `album_fotografico`) | ✗ | Recorrido / sala 3D |
| **Exportación** | Reporte anónimo por obra | ✓ 2 CSV internos anónimos (`galeria` y `galeria-comentarios` en experiencias; sin CSV en `galeria_fotos`) | ✗ |

## 5. Brechas prioritarias y siguiente paso
1. **Unificar nombres visibles:** dejar claro ante el usuario cuándo entra a una *Galería de reflexión* (G1), cuándo a una *Galería de experiencias/proyectos* (G2) y cuándo a un *Álbum* (G3). Hoy «Galería» significa cosas distintas incluso dentro de Sistematízame.
2. **Cerrar el vacío de exportación en G1 y en Cocrear:** `galeria_fotos` en Sistematízame y las dos galerías de Cocrear no tienen exportación directa de miradas/fichas, mientras `galeria_iniciativas` ya resolvió muy bien el par de CSV anónimos (`galeria` + `galeria-comentarios`).
3. **Adoptar el patrón de permisos de imagen de Sistematízame y Encuentros como estándar del ecosistema:** servir siempre fotos privadas por ruta autorizada, con permiso explícito `solo_grupo / publicable` antes de cualquier vista abierta o entregable externo.
