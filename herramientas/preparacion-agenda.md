# Preparación y agenda

> **Borrador para revisión · 12-12-2026**
>
> **Productos** · Encuentros, Sistematízame y Cocrear

## 1. Para qué sirve y cuándo

Antes de invitar, quien prepara convierte el propósito en una secuencia de momentos. Quien llega puede anticipar qué hará y cuánto tiempo necesita.

## 2. Quién hace qué

- **Quien participa** consulta la agenda publicada y distingue qué está abierto.
- **Quien facilita** prepara el propósito, agrupa actividades, configura las herramientas y revisa la experiencia antes de abrir.
- **La proyección** presenta el momento y las instrucciones para el grupo. El guion interno queda con quien facilita.

## 3. Anatomía

Propósito → momentos en orden → actividades de cada momento → instrucciones → vista previa → apertura.

## 4. Comportamientos comunes propuestos

Conservar los aportes al mover una actividad. Validar el grupo completo antes de guardar. Si alguien ya modificó la agenda, avisar y ofrecer la versión actual. Permitir ordenar con teclado y anunciar la posición final. Mostrar el ensayo como tal. Al duplicar, aclarar qué se copia.

## 5. Configuración

Duración, orden, agrupación, herramienta, consigna pública, notas privadas y apertura. Explicar la diferencia entre quitar una actividad del grupo y eliminarla.

## 6. Tabla de paridad entre productos

Corte del 12-12-2026 por lectura de código. E = Encuentros y U = Comunidades en Web-Dialegu `origin/develop` (`374468289`). S = Sistematízame `origin/main` (`63133ac`). C = Cocrear `origin/espejo/develop` (`6b701e8`). Las referencias indican archivo y línea inicial. Una función similar no implica que se compartan permisos ni pantallas.

| Producto | Qué hace hoy | Código |
|---|---|---|
| E | Guarda el lienzo por celda y cuenta las completas. Permite importar, duplicar y ordenar bloques. Agrupar conserva las actividades y la proyección omite el guion. | PlanningService.php:23–40 · ImportarEncuentroService.php:333 · AgendaService.php:66–86 · AgendaAgrupadaTest.php:67,84 · ConductionStepsService.php:35–51 |
| S | Compone la agenda del proceso y exige la revisión del grupo o bloque al guardar. Los espacios de herramientas sueltas tienen recorrido propio. | HerramientasDelProceso.php:108,149–187 · HerramientasSueltasTest.php:93 |
| C | Prepara desde una plantilla, configura el momento y comprueba autoría de la operación y pertenencia de la revisión antes de revertir. | ConfiguracionMomentoService.php:25,66,84,120–136 |
| U | Invita al encuentro y recoge su devolución. Editor equivalente de agenda sin verificar. | CommunityEncounterService.php:36,60 |

## 7. Brechas y siguiente paso

Ensayar en E dos ediciones simultáneas y la recuperación de una configuración anterior. Verificar que el orden anunciado sea el mismo al entrar y al proyectar. Usar los casos de S y C antes de diseñar otra solución.

## 8. Decisiones que la afectan

R1, R9, R16, R18. Ver [sala y conducción](sala-conduccion.md).
