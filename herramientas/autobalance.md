# Autobalance

> **Borrador para revisión · 12-12-2026**
>
> **Productos** · Sistematízame

## 1. Para qué sirve y cuándo

Antes de acordar cambios, la persona reconoce capacidades y compara momentos sin exponer su ficha individual.

## 2. Quién hace qué

- **Quien participa** responde por sí o por una organización autorizada, guarda y vuelve.
- **Quien facilita** prepara la escala y acredita representantes. Registra papel con consentimiento.
- **La proyección** solo puede mostrar agregados que superen el umbral mínimo o lo igualen.

## 3. Anatomía

Quién responde → capacidad y momento → escala rotulada → evidencia → revisión → resultado colectivo.

## 4. Comportamientos comunes propuestos

Separar borrador y ficha terminada. Conservar respuestas al volver. Expresar la selección con texto y `aria-pressed`. Evitar duplicar organizaciones. Omitir grupos pequeños, también al filtrar.

## 5. Configuración

Capacidades, escala, representación y mínimo por grupo. No fijar en todos los productos el valor de una prueba.

## 6. Tabla de paridad entre productos

Corte del 12-12-2026 por lectura de código. E = Encuentros y U = Comunidades en Web-Dialegu `origin/develop` (`374468289`). S = Sistematízame `origin/main` (`63133ac`). C = Cocrear `origin/espejo/develop` (`6b701e8`). Las referencias indican archivo y línea inicial. Una función similar no implica que se compartan permisos ni pantallas.

| Producto | Qué hace hoy | Código |
|---|---|---|
| S | Borrador, autorización, una ficha por organización y grupos con mínimo configurable. Prueba con cinco. La pantalla permite avanzar, volver y terminar. | Autobalance.php:44,102,145,191–222 · EspacioAutobalance.php:78–118 · espacio-autobalance.blade.php:73 · AutobalanceTest.php:72–138 |
| E | El cierre recoge evaluación y calificación. Autobalance por capacidades sin verificar. | AgendaBlock.php:67,266 · EncounterParticipantView.php:453,991 |
| C y U | Autobalance equivalente sin verificar. | Sin referencia funcional confirmada. |

## 7. Brechas y siguiente paso

Conservar S como referencia. Validar la necesidad antes de abrir otra implementación. Probar los grupos justo por debajo y justo en el mínimo.

## 8. Decisiones que la afectan

R1, R9, R18 y glosario §4.
