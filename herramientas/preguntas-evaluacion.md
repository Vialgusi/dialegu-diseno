# Preguntas y evaluación

> **Borrador para revisión · 12-12-2026**
>
> **Productos** · Encuentros, Sistematízame

## 1. Para qué sirve y cuándo

Al explorar una pregunta o cerrar la sesión, cada persona sabe qué está valorando y para qué servirá la respuesta.

## 2. Quién hace qué

- **Quien participa** responde en texto, elige una opción o valora el encuentro.
- **Quien facilita** formula preguntas y revisa resultados.
- **La proyección** muestra solo resúmenes autorizados, con cantidades y etiquetas.

## 3. Anatomía

Consigna → opciones o campo → estado de respuesta → confirmación → resumen.

## 4. Comportamientos comunes propuestos

Rotular cada opción, también las estrellas. Diferenciar omisión y calificación mínima. Explicar si se puede volver. Mostrar cantidades en texto junto a cualquier gráfica y proteger grupos pequeños.

## 5. Configuración

Tipo de pregunta, opciones, obligatoriedad, apertura y audiencia del resumen.

## 6. Tabla de paridad entre productos

Corte del 12-12-2026 por lectura de código. E = Encuentros y U = Comunidades en Web-Dialegu `origin/develop` (`374468289`). S = Sistematízame `origin/main` (`63133ac`). C = Cocrear `origin/espejo/develop` (`6b701e8`). Las referencias indican archivo y línea inicial. Una función similar no implica que se compartan permisos ni pantallas.

| Producto | Qué hace hoy | Código |
|---|---|---|
| E | Preguntas y evaluación anteriores. Voto de opción, texto y evaluación tienen acciones distintas. El resumen prepara opciones, nube y valoraciones. | AgendaBlock.php:67,258,266 · EncounterParticipantView.php:363,392,453 · MuroAggregatorService.php:606,616 |
| S | El cuestionario de práctica recupera respuestas y distingue en proceso y completo. Otra finalidad y otros datos. Evaluación de sala equivalente sin verificar. | CuestionarioPractica.php:34,63,96 |
| C y U | Las preguntas de muro no prueban una evaluación al cierre. Equivalencia sin verificar. | MuroAportesSpec.php:58 (C) · CommunityWallService.php:270 (U) |

## 7. Brechas y siguiente paso

Si E recupera el formulario largo, distinguir avance y envío como en S. Mantener los datos de práctica fuera de una evaluación de sala.

## 8. Decisiones que la afectan

R1, R9, R14, R18.
