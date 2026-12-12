# Memoria y devolución

> **Borrador para revisión · 12-12-2026**
>
> **Productos** · Encuentros, Sistematízame, Cocrear, Comunidades

## 1. Para qué sirve y cuándo

Después del encuentro, el grupo reconoce qué quedó de su trabajo y quién puede leerlo.

## 2. Quién hace qué

- **Quien participa** consulta la devolución y distingue sus aportes del resumen.
- **Quien facilita** selecciona, ordena, revisa permisos y publica la versión acordada.
- **La proyección** muestra la selección autorizada, sin datos internos.

## 3. Anatomía

Propósito → fuentes y alcance → selección ordenada → vista previa → publicación → regreso.

## 4. Comportamientos comunes propuestos

Separar selección de publicación. Revisar permiso y retiro antes de cada salida. No deducir permiso público del hecho de haber participado. Titular cada sección, ofrecer índice y explicar qué versión se lee.

## 5. Configuración

Fuentes, orden, audiencia, responsables y formato.

## 6. Tabla de paridad entre productos

Corte del 12-12-2026 por lectura de código. E = Encuentros y U = Comunidades en Web-Dialegu `origin/develop` (`374468289`). S = Sistematízame `origin/main` (`63133ac`). C = Cocrear `origin/espejo/develop` (`6b701e8`). Las referencias indican archivo y línea inicial. Una función similar no implica que se compartan permisos ni pantallas.

| Producto | Qué hace hoy | Código |
|---|---|---|
| E | Colección en borrador, selección, orden, publicación y reenvío. El reporte del encuentro es otra salida. | EncounterCollectionService.php:45,75,128,148,210 · EncounterReport.php:30 |
| U | Distingue ciclos públicos, conclusiones y devolución de encuentros con publicación y retiro. | CommunityLibraryService.php:39,50,250 · CommunityEncounterService.php:60,69,86 |
| C | Recopila y compone memoria diagramada o en Markdown. Trata de forma distinta la línea y el muro. | MemoriaEncuentroService.php:128,171,216,268,284 |
| S | Síntesis editable y archivos internos por herramienta. Publicación de una colección equivalente sin verificar. | EspacioConsolidacion.php:34,62 · ExportacionInterna.php:68–159 |

## 7. Brechas y siguiente paso

Comparar el retiro de una devolución de U con el reenvío de E. Probar que una fuente retirada no vuelve por una segunda entrega.

## 8. Decisiones que la afectan

R9, R13, R14, R18. Ver [exportaciones](exportaciones.md).
