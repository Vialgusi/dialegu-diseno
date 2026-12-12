# Presentaciones y recursos

> **Borrador para revisión · 12-12-2026**
>
> **Productos** · Encuentros, Sistematízame, Comunidades

## 1. Para qué sirve y cuándo

Al explicar una idea, el grupo sigue la misma página y sabe si podrá volver a consultar el archivo.

## 2. Quién hace qué

- **Quien participa** lee y abre el recurso si tiene permiso.
- **Quien facilita** adjunta el PDF, elige la página y decide si comparte el archivo.
- **La proyección** muestra la página activa y su título.

## 3. Anatomía

Título → número de página y total → contenido → controles permitidos → volver al momento.

## 4. Comportamientos comunes propuestos

Separar mostrar en sala, permitir descarga y publicar. Dar nombre a anterior y siguiente. Ofrecer lectura alternativa al lienzo del PDF y conservar el punto de regreso.

## 5. Configuración

Título, páginas, responsable de presentar, archivo compartido y audiencia.

## 6. Tabla de paridad entre productos

Corte del 12-12-2026 por lectura de código. E = Encuentros y U = Comunidades en Web-Dialegu `origin/develop` (`374468289`). S = Sistematízame `origin/main` (`63133ac`). C = Cocrear `origin/espejo/develop` (`6b701e8`). Las referencias indican archivo y línea inicial. Una función similar no implica que se compartan permisos ni pantallas.

| Producto | Qué hace hoy | Código |
|---|---|---|
| E | Presentación como momento con opción de compartir archivo y PDF de apoyo dentro de otro bloque. Se controla página y archivo. | SlidesDeskTool.php:17,36 · SlidePresentationService.php:29,73 · SupportingPresentationService.php:49,88 · EncounterDocumentsService.php:91,146 |
| S | PDF de sala con permiso por pieza, páginas y versión. Filtra lo visible fuera del grupo. Avance sincronizado sin verificar. | DocumentosSala.php:21,38,74,85 |
| U | La biblioteca admite recursos y revisión. Proyección de páginas sin verificar. | CommunityLibraryService.php:66,109,139 |
| C | Salida diagramada de documentos. Control de diapositivas equivalente sin verificar. | ExportarDocumentoService.php:56 |

## 7. Brechas y siguiente paso

En E probar por separado qué se ve al proyectar, al regresar y al abrir un enlace fuera del grupo. Usar la separación de S.

## 8. Decisiones que la afectan

R1, R9, R18 y glosario §2.
