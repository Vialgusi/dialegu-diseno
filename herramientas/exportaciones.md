# Exportaciones

> **Borrador para revisión · 12-12-2026**
>
> **Productos** · Encuentros, Sistematízame, Cocrear, Comunidades

## 1. Para qué sirve y cuándo

Al devolver lo aprendido, quien prepara la entrega revisa qué puede salir del grupo.

## 2. Quién hace qué

- **Quien participa** conoce el destino de su aporte y puede retirarlo según las reglas de la actividad.
- **Quien facilita** elige alcance y versión. Descarga solo si tiene permiso.
- **La proyección** comparte una síntesis autorizada, sin mostrar la descarga interna.

## 3. Anatomía

Destino y audiencia → versión → contenido incluido → formato → descarga y aviso.

## 4. Comportamientos comunes propuestos

Separar archivo interno, informe anónimo y publicación. Excluir retirados y revisar texto libre. En CSV anónimo omitir identidad y tratar como texto las celdas con `=`, `+`, `-` o `@`, aun tras espacios. Usar nombres saneados y `nosniff`. Explicar el formato y anunciar errores en texto.

## 5. Configuración

Permiso, ronda, alcance, formato, autoría y adjuntos.

## 6. Tabla de paridad entre productos

Corte del 12-12-2026 por lectura de código. E = Encuentros y U = Comunidades en Web-Dialegu `origin/develop` (`374468289`). S = Sistematízame `origin/main` (`63133ac`). C = Cocrear `origin/espejo/develop` (`6b701e8`). Las referencias indican archivo y línea inicial. Una función similar no implica que se compartan permisos ni pantallas.

| Producto | Qué hace hoy | Código |
|---|---|---|
| E | Revisión por parte con protección de fórmulas incluso tras espacios. El exportador genérico incluye autoría y metadatos y escribe las celdas directamente. Su descarga por interfaz queda sin verificar. | RevisionDocumentoService.php:476 · ExportarRevisionController.php:32–43 · ContributionExporter.php:62–72 |
| S | CSV interno para equipo, sin columnas de identidad, con escape al inicio. Documentos en Word, Markdown, versión diagramada y trazabilidad. Acceso por rol y ronda. | ExportacionInterna.php:46 · ExportacionInternaTest.php:59–106 · ExportarDocumentoProceso.php:24 · DocumentosExportarTest.php:216,275 |
| C | Word, Markdown, versión diagramada e informe de revisión. La memoria también reúne línea y muro. CSV directo de muro sin verificar. | ExportarDocumentoService.php:27,35,56,514,645 · MemoriaEncuentroService.php:216,268,284 |
| U | Markdown, impresión y trazabilidad con cabeceras privadas en documentos. | CommunityDocumentExportController.php:17,31,40,45 |

## 7. Brechas y siguiente paso

Llevar el tratamiento de espacios de E a S y al exportador genérico. Antes de ofrecer este último como anónimo, definir una lista explícita de columnas.

## 8. Decisiones que la afectan

R9, R13 (D18), R14 (D19), R18 y glosario §4.
