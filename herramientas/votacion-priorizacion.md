# Votación y priorización

> **Borrador para revisión · 12-12-2026**
>
> **Productos** · Encuentros, Sistematízame

## 1. Para qué sirve y cuándo

Al elegir entre candidaturas o destacar hitos, cada persona entiende qué decide su marca.

## 2. Quién hace qué

- **Quien participa** marca o desmarca y ve cuánto cupo le queda.
- **Quien facilita** abre la fase, define quién elige y cierra antes de mostrar resultados.
- **La proyección** indica la fase y muestra resultados autorizados sin relacionar personas con votos.

## 3. Anatomía

Pregunta de decisión → fase → opciones → cupo → selección → resultado.

## 4. Comportamientos comunes propuestos

Distinguir elegir personas de priorizar hitos. Explicar si una marca decide o solo orienta. Validar fase y cupo al guardar. Mostrar selección con texto y estado pulsado. Evitar adelantar el orden mientras se vota.

## 5. Configuración

Fases, candidaturas y puestos en elección. Personas habilitadas y cupo en prioridad.

## 6. Tabla de paridad entre productos

Corte del 12-12-2026 por lectura de código. E = Encuentros y U = Comunidades en Web-Dialegu `origin/develop` (`374468289`). S = Sistematízame `origin/main` (`63133ac`). C = Cocrear `origin/espejo/develop` (`6b701e8`). Las referencias indican archivo y línea inicial. Una función similar no implica que se compartan permisos ni pantallas.

| Producto | Qué hace hoy | Código |
|---|---|---|
| E | Postulación, votación y resultados. Voto reversible, límite y comprobación de fase vigente. La proyección oculta la lista durante la votación. | PostulacionEleccionService.php:58,99,163,186 · EleccionProyeccionService.php:15–26 · PostulacionEleccionServiceTest.php:160,197,234 |
| S | Prioriza hitos el equipo o una selección de personas. De una a diez marcas, tres por defecto. Lo oculto no cuenta. El grupo ve prioridades sin saber quién eligió. | PrioridadHitos.php:31–37,83,93 · PrioridadHitosTest.php:69–123 |
| C y U | Votación equivalente sin verificar. Una reacción de galería no demuestra elección por fases. | GaleriaProyectosSpec.php:98 (C) · GalleryService.php:195 (U) |

## 7. Brechas y siguiente paso

Para E estudiar prioridad dentro de la línea. No convertir «compartir mi hito» en voto. En S mantener la distinción entre resultado del grupo y detalle del equipo.

## 8. Decisiones que la afectan

R1, R9, R14, R18.
