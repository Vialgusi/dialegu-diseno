# Manual integral de experiencia e interfaz Dialegu

> **Origen:** este documento vivía en `docs/` de Web-Dialegu y se trasladó al Referente el 30-11-2026 (última versión allí: 12-10-2026). Desde ahora se edita aquí. Las rutas `docs/…` que aparecen abajo se refieren a Web-Dialegu, salvo que se indique otra cosa.

> Revisión 0.1 · 25-09-2026 · **En adopción**
> Alcance: web y plataforma Dialegu, Leer Dialegu, Sistematízame y las aplicaciones que se incorporen al ecosistema.
> Norma relacionada: [Sistema de diseño Dialegu](SISTEMA-DISENO-DIALEGU.md), versión 0.6.
> Implementación visual relacionada: `@dialegu/diseno` 0.6.0.

Este manual gobierna **cómo se entiende, se recorre y se usa** Dialegu. El sistema de diseño define la identidad común —tipografía, color, forma, movimiento y materiales—; este manual convierte esa identidad en experiencias, interfaces y criterios verificables.

No es un catálogo de pantallas. Es una manera compartida de decidir.

---

## 1. Propósito

Dialegu existe para facilitar que personas y grupos **comprendan, participen, aprendan, creen y hagan visible lo construido en común**. La interfaz no es el centro de esa experiencia: es la facilitadora que orienta, cuida el ritmo y deja espacio al diálogo.

Una experiencia Dialegu está bien resuelta cuando la persona puede:

1. reconocer dónde está y por qué llegó;
2. entender qué puede hacer y qué ocurrirá con su acción;
3. decidir sin tener que descifrar la interfaz;
4. aportar sin perder el contexto ni su borrador;
5. confirmar qué pasó y dónde quedó su aporte;
6. leer o interpretar lo que construyeron otras personas;
7. continuar, volver o cerrar con confianza.

### 1.1 Siete cualidades de la experiencia

| Cualidad | Pregunta de control |
|---|---|
| **Útil** | ¿Resuelve una necesidad real en el momento en que aparece? |
| **Clara** | ¿Se entiende sin explicación de una persona facilitadora? |
| **Continua** | ¿Conserva contexto, estado y borradores al cambiar de paso o dispositivo? |
| **Participativa** | ¿Hace sencillo aportar y comprender lo colectivo? |
| **Confiable** | ¿Explica de manera cierta qué ocurrirá con la información y la acción? |
| **Incluyente** | ¿Puede usarse con distintas capacidades, dispositivos, conexiones y niveles de experiencia digital? |
| **Propia** | ¿Se siente Dialegu sin convertir la identidad en decoración o ruido? |

La estética aporta valor cuando fortalece estas cualidades. No las reemplaza.

---

## 2. Cómo gobierna este manual

### 2.1 Jerarquía de decisiones

Cuando dos reglas entren en tensión, se aplica este orden:

1. **Necesidad y seguridad de la persona.** Incluye accesibilidad, privacidad, integridad de los datos y prevención de daño.
2. **Propósito y recorrido.** Qué viene a lograr la persona y qué etapa atraviesa.
3. **Este manual.** Estructura, comportamiento, contenido, estados y respuesta entre dispositivos.
4. **Sistema de diseño Dialegu.** Identidad visual, voz, materiales, tokens y movimiento.
5. **Tema del producto.** El carácter propio de la web, Leer o Sistematízame.
6. **Patrón local.** Una variación justificada por el contexto, documentada junto al código.

Una preferencia visual nunca está por encima de una necesidad de acceso, comprensión o tarea.

### 2.2 Lenguaje normativo

- **Debe:** condición necesaria para aprobar la experiencia.
- **Debería:** regla esperada; apartarse exige una razón documentada.
- **Puede:** posibilidad válida, no obligación.

### 2.3 Unidad mínima de diseño

No se diseña un componente aislado. Toda propuesta debe declarar:

- la persona y el rol al que sirve;
- la necesidad y el momento del recorrido;
- la acción principal y su resultado;
- la información imprescindible para decidir;
- los estados de inicio, espera, éxito, vacío, error y restricción;
- el comportamiento en móvil, escritorio, teclado y conexión limitada;
- la evidencia con la que se comprobará que funciona.

---

## 3. Personas, roles y contextos

Una misma persona puede cambiar de rol durante el recorrido. La interfaz responde al rol actual, no a una etiqueta permanente de cuenta.

| Rol | Necesidad dominante | La interfaz prioriza |
|---|---|---|
| **Visitante** | Comprender el valor y decidir si continúa | Propuesta clara, evidencia, exploración y una entrada principal |
| **Participante** | Entender la consigna y aportar con confianza | Consigna, campo, acción, privacidad y resultado colectivo |
| **Facilitador/a** | Preparar, conducir y cuidar el ritmo del grupo | Estado, contexto, controles seguros y lectura del grupo |
| **Lector/a o explorador/a** | Encontrar, leer, relacionar y volver | Orientación, continuidad y controles de lectura |
| **Miembro** | Retomar trabajo y conocer lo pendiente | Estado actual, próximas acciones y accesos frecuentes |
| **Administrador/a** | Operar con precisión y trazabilidad | Densidad útil, estados inequívocos, filtros y acciones reversibles |
| **Observador/a o proyección** | Comprender lo colectivo a distancia | Síntesis legible, actualización serena y ausencia de controles innecesarios |

### 3.1 Contexto antes que personalización

La interfaz adapta primero la información al **momento, la tarea y el rol**. La personalización estética o algorítmica es secundaria. No se ocultan rutas necesarias porque un sistema suponga que la persona no las usará.

### 3.2 Cambios de rol

Al cambiar de participar a facilitar, de editar a proyectar o de explorar a gestionar:

- el cambio debe ser explícito;
- la nueva capacidad debe explicarse una vez;
- el contenido y los borradores deben conservarse;
- los controles que no corresponden al rol deben retirarse, no solo deshabilitarse sin explicación.

---

## 4. El recorrido común de Dialegu

| Etapa | Pregunta de la persona | Obligación de la interfaz | Evidencia de buen funcionamiento |
|---|---|---|---|
| **Llegar** | ¿Dónde estoy? | Nombrar producto, actividad y organización convocante cuando aplique | La persona identifica el lugar sin inspeccionar la navegación |
| **Orientarse** | ¿De qué se trata y qué esperan de mí? | Mostrar propósito, estado y criterio de decisión | Puede explicar la tarea con sus palabras |
| **Decidir** | ¿Cuál camino me corresponde? | Diferenciar opciones por consecuencias, no por jerga interna | Elige sin ensayo y error |
| **Actuar** | ¿Cómo participo o continúo? | Mantener cerca la acción, el campo y la información necesaria | Completa la acción sin buscar controles |
| **Confirmar** | ¿Funcionó? ¿Dónde quedó? | Nombrar resultado, alcance y siguiente paso | No repite la acción por incertidumbre |
| **Comprender lo colectivo** | ¿Qué hicieron o dijeron otras personas? | Presentar relaciones, estado y procedencia sin borrar matices | Puede interpretar, filtrar o profundizar |
| **Continuar o volver** | ¿Qué sigue y cómo regreso? | Guardar estado y ofrecer continuidad reconocible | Retoma sin reconstruir el contexto |

### 4.1 Interrupción y recuperación

En móvil, participación y trabajo prolongado, la interrupción es una condición normal. Por eso:

- los borradores se conservan localmente o en el servidor según su sensibilidad;
- cambiar de panel no borra datos;
- un error de red no se presenta como pérdida definitiva hasta comprobarla;
- volver desde autenticación o permisos devuelve al punto de origen;
- una sesión vencida explica cómo recuperar el acceso sin prometer condiciones falsas;
- el sistema diferencia «guardado», «enviando», «sin conexión», «no enviado» y «publicado».

---

## 5. Familias de interfaz

Antes de componer una pantalla se identifica su familia. Mezclar familias produce páginas promocionales dentro de tareas, herramientas con pies institucionales o tableros que no priorizan nada.

| Familia | Propósito | Acción dominante | Densidad | Marco institucional |
|---|---|---|---|---|
| **Institucional o editorial** | Presentar la organización, propósito y contenidos públicos | Explorar, conocer o contactar | Baja o media | Cabecera completa y pie completo |
| **Descubrimiento de producto** | Entender una aplicación y probar su valor | Probar, ver ejemplo o comenzar | Baja | Cabecera del ecosistema; pie completo o compacto |
| **Acceso e incorporación** | Entrar, registrarse o recuperar acceso | Continuar o recuperar | Baja y focal | Marca mínima; pie compacto |
| **Inicio privado o dashboard** | Retomar, priorizar y gestionar | Continuar la tarea siguiente | Media | Navegación del producto; sin pie institucional |
| **Formulario, asistente o herramienta** | Completar una tarea con decisiones | Una acción por etapa | Media | Marco funcional; sin pie institucional |
| **Participación o sesión** | Comprender una consigna y aportar | Participar, aportar o compartir | Foco alto | Marco mínimo de sesión; sin pie institucional |
| **Lectura o exploración inmersiva** | Leer, relacionar y conversar con una obra | Leer, navegar o dejar aporte | Variable | Marco propio; pie fuera de la experiencia inmersiva |
| **Observación o proyección** | Hacer visible el estado colectivo | Cambiar alcance o salir | Baja, a distancia | Sin navegación ni pie institucional |
| **Administración y operaciones** | Buscar, comparar, corregir y auditar | Acción contextual segura | Alta pero jerárquica | Navegación operativa; sin pie institucional |
| **Resultado o cierre** | Confirmar, resumir y dar continuidad | Ver resultado, compartir o continuar | Baja o media | Depende de si el cierre es público o de tarea |

### 5.1 Una pantalla, un propósito dominante

Una vista puede contener funciones secundarias, pero debe pertenecer a una sola familia y declarar una acción dominante. Si intenta promocionar, facilitar, administrar y cerrar al mismo tiempo, debe dividirse.

### 5.2 Cambio de familia

Cuando una persona entra desde una landing a una sesión, de un dashboard a una herramienta o de una mesa a una proyección, el marco puede cambiar. La transición debe conservar al menos:

- nombre del producto o actividad;
- estado relevante;
- una ruta de regreso;
- vocabulario consistente.

---

## 6. Cabecera, navegación y pie institucional

El marco institucional ayuda a llegar y explorar. Durante una tarea puede convertirse en ruido, competir con la acción principal o sugerir que el trabajo terminó.

### 6.1 Tres variantes de pie

| Variante | Contenido | Dónde corresponde |
|---|---|---|
| **Completo** | Identidad, propósito breve, rutas institucionales, contacto, privacidad, transparencia y servicios relacionados | Home, páginas institucionales, contenidos editoriales y cierres públicos |
| **Compacto** | Marca, privacidad, términos, ayuda o contacto esencial | Acceso, registro, recuperación y landings de producto cortas |
| **Sin pie visible** | La información legal y de ayuda sigue disponible en el contexto, menú o enlace pertinente | Dashboards, herramientas, formularios por pasos, sesiones, participación, administración, lectura inmersiva y proyección |

«Sin pie visible» no significa esconder derechos o privacidad. Significa ubicar esa información donde se necesita: antes de recoger datos, junto a una decisión de publicación o en una ayuda contextual.

### 6.2 Prueba de pertinencia del pie

Se usa el pie completo solo si las cuatro respuestas son afirmativas:

1. ¿La persona está explorando o cerrando, no ejecutando una tarea activa?
2. ¿Llegar al final del contenido representa un final real?
3. ¿Las rutas institucionales ayudan al siguiente paso?
4. ¿El pie no compite con la acción principal ni prolonga innecesariamente la página?

Si una respuesta es negativa, se usa el pie compacto o se retira de la vista.

### 6.3 Cabeceras

- La cabecera pública orienta en el ecosistema y permite explorar.
- La cabecera privada prioriza contexto, estado y navegación frecuente.
- La cabecera de sesión conserva identidad, actividad y estado; retira promoción y rutas ajenas.
- La proyección muestra solo identidad y contexto necesarios para comprender lo proyectado.
- En móvil, la cabecera no debe ocupar el espacio que requiere la tarea ni duplicar acciones ya persistentes.

### 6.4 Navegación por capas

| Capa | Responde | Ejemplos |
|---|---|---|
| **Global** | ¿En qué parte de Dialegu estoy? | Ecosistema, pilar o producto |
| **Local** | ¿En qué área del producto estoy? | Mis encuentros, biblioteca, proyectos |
| **De tarea** | ¿En qué paso o modo estoy? | Preparar, participar, facilitar, proyectar |

No se muestran simultáneamente las tres capas si no son necesarias. El breadcrumb se usa cuando ofrece una ruta jerárquica real; no sustituye un botón «Volver» cuando la persona necesita regresar al contexto anterior.

---

## 7. Arquitectura de información y jerarquía

### 7.1 Orden de lectura

Cada vista debe responder, en este orden visual:

1. **Dónde estoy.**
2. **Qué está pasando o qué debo lograr.**
3. **Qué información necesito para decidir.**
4. **Qué acción puedo realizar.**
5. **Qué ocurrió y qué sigue.**

La estructura semántica del documento debe seguir el mismo orden, aun si el diseño visual cambia entre dispositivos.

### 7.2 Información esencial, de orientación y bajo demanda

| Nivel | Regla | Ejemplos |
|---|---|---|
| **Esencial** | Visible para completar la tarea | Consigna, etiqueta, estado crítico, acción |
| **Orientación** | Visible mientras ayuda a decidir o ubicarse | Nombre de actividad, progreso, recuento, criterio |
| **Bajo demanda** | Disponible en uno o dos gestos sin interrumpir | Agenda completa, ayuda extensa, recursos, privacidad |

No todo lo importante debe estar abierto a la vez. La revelación progresiva reduce carga, pero nunca puede esconder la acción principal, una condición crítica o el efecto de publicar información.

### 7.3 Densidad

- Las páginas públicas permiten aire y narrativa.
- Los dashboards concentran estado y próximas acciones, no mosaicos de tarjetas equivalentes.
- Las herramientas usan el espacio para el objeto de trabajo.
- Administración puede ser densa si conserva agrupación, legibilidad y jerarquía.
- La lectura continua mantiene líneas de aproximadamente 60–75 caracteres.

---

## 8. Diseño adaptable: web y móvil

Móvil no es escritorio reducido. En cada ancho se conserva el propósito y se reorganizan las prioridades.

### 8.1 Reglas comunes

- Los puntos de quiebre se deciden cuando el contenido deja de funcionar, no por un modelo de teléfono.
- La fuente base no se reduce para hacer caber más controles.
- Las áreas táctiles son de al menos 44 × 44 px.
- Se respetan las áreas seguras del dispositivo.
- Se usa la altura dinámica disponible (`dvh`) en experiencias que ocupan la pantalla.
- Ninguna información esencial depende de `hover`.
- El zoom al 200 % no debe provocar pérdida de contenido o acción.

### 8.2 Escritorio

Las columnas solo se justifican si cumplen funciones distintas y simultáneas:

- contexto y herramientas;
- objeto de trabajo;
- resultado o conversación, cuando debe permanecer visible.

Una tercera columna no se añade para alojar un formulario que puede emerger junto a su disparador. El lienzo no debe cambiar de ancho cada vez que la persona aporta.

### 8.3 Móvil

- Una columna contiene el recorrido principal.
- La navegación secundaria puede convertirse en hoja, panel o selector.
- La acción principal de una tarea activa permanece visible en una barra inferior o en el borde del contenido pertinente.
- Una hoja inferior tiene título, cierre, foco atrapado, retorno de foco y espacio para el teclado.
- Al abrir el teclado, el último campo, su error y la acción siguen disponibles.
- La interfaz no coloca acciones destructivas en zonas de toque accidental.
- El desplazamiento pertenece a un contenedor claro; no se anidan paneles verticales que compitan.

### 8.4 Matriz mínima de prueba

| Contexto | Qué se comprueba |
|---|---|
| 320, 360 y 390 px | Acciones, textos largos, teclado, áreas seguras y ausencia de desplazamiento horizontal |
| 768 px | Reorganización entre una y varias columnas |
| 1024 px | Tableta horizontal y escritorio estrecho |
| 1366 × 768 | Altura real de portátil, acciones sin quedar bajo el pliegue |
| Pantalla ancha | Longitud de línea, límites de contenido y uso útil del espacio |
| Teléfono físico | Teclado, cámara, permisos, orientación, red inestable y gestos del sistema |

Las herramientas con mapa, captura, archivos, audio, QR o participación en vivo siempre se prueban en un teléfono físico.

---

## 9. Interfaces de participación

Participar debe sentirse como un gesto continuo, no como una cadena de paneles.

```text
Consigna → campo u objeto de aporte → acción → confirmación → resultado colectivo
```

Estos cinco elementos forman una unidad. La interfaz no los dispersa entre cabecera, barra lateral, modal y parte inferior de la página.

### 9.1 Acción siempre disponible, en contexto

Durante una tarea activa de participación:

- el botón **Participar**, **Aportar** o **Compartir** debe permanecer visible o disponible en un solo gesto;
- en móvil puede fijarse al borde inferior respetando el área segura;
- en escritorio vive junto a la consigna, el objeto o el muro al que afecta;
- no se duplica en lugares que ejecutan comportamientos distintos;
- si todavía no puede usarse, permanece reconocible y explica exactamente qué falta;
- su texto nombra el resultado: «Compartir aporte», «Guardar para mí», «Publicar hito» o «Señalar lugar».

La persistencia corresponde a la **acción de la tarea activa**, no a un llamado promocional global presente en todas las pantallas.

### 9.2 Consigna e instrucciones

La consigna debe indicar:

- qué se invita a hacer;
- sobre qué objeto o pregunta;
- qué alcance tendrá el aporte cuando sea relevante;
- una condición o límite solo si cambia la respuesta.

Debe poder leerse completa antes de empezar. Si requiere una explicación extensa, se muestra una versión breve operativa y se ofrece el contexto ampliado bajo demanda.

### 9.3 Compositor

- Se abre junto al lugar donde aparecerá el resultado.
- Lleva el foco al primer campo y lo devuelve al disparador al cerrar.
- Conserva el lienzo necesario para responder, en especial mapa y línea de tiempo.
- No atenúa en escritorio el objeto colectivo que la persona necesita consultar.
- Puede pausar la incorporación visual de aportes nuevos mientras se escribe y anunciar cuántos esperan.
- Cancelar protege el borrador y pide confirmación solo si hay algo que perder.
- Publicar no cierra hasta recibir confirmación real del servidor.

### 9.4 Resultado colectivo

- El aporte recién enviado aparece en el contexto donde se creó.
- Se diferencia «mío», «nuevo», «seleccionado», «abierto» y «destacado».
- Filtros, compositor y objetos publicados usan el mismo vocabulario y código visual.
- Un resumen conduce a contenido o acción; si no permite profundizar, no sustituye al resultado.
- La actualización en vivo no mueve el foco, borra borradores ni reordena inesperadamente lo que la persona está leyendo.

### 9.5 Diferencias por rol

| Participante | Facilitador/a | Proyección |
|---|---|---|
| Consigna, aporte, confirmación y lectura del grupo | Estado del grupo, controles de momento, acceso y moderación | Consigna, tiempo opcional y resultado colectivo legible a distancia |
| No ve controles de conducción | No pierde el lienzo al abrir controles | No muestra campos, navegación ni administración |
| Su borrador tiene prioridad frente a actualizaciones | Las acciones globales requieren alcance explícito | El movimiento es sereno y reducible |

---

## 10. Contenido, instrucciones y voz

El contenido es parte del componente. Un botón sin texto preciso o un error sin recuperación no está diseñado por completo.

### 10.1 Capas de una instrucción

| Capa | Función | Regla |
|---|---|---|
| **Título** | Nombra el momento o la tarea | Concreto, sin eslogan dentro de herramientas |
| **Propósito o consigna** | Explica qué se logrará | Una idea principal, visible antes de actuar |
| **Etiqueta** | Nombra el dato u objeto | Persiste; no se reemplaza por `placeholder` |
| **Ayuda breve** | Aclara criterio, formato o efecto | Junto al control y antes del error |
| **Ejemplo** | Muestra una respuesta posible | Realista; no repite la etiqueta |
| **Ayuda ampliada** | Explica excepciones o contexto | Bajo demanda, sin bloquear el recorrido |

### 10.2 Secuencias

Se numeran pasos solo cuando el orden es obligatorio. Si son opciones, se presentan como alternativas con el criterio para elegir. En una etapa se muestran preferentemente hasta tres decisiones visibles; las opciones avanzadas se revelan cuando corresponden.

### 10.3 Escritura de acciones

- Verbo + resultado: «Crear encuentro», «Compartir aporte», «Descargar informe».
- Se evita «Aceptar», «Enviar», «Continuar» o «Sí» cuando no expresan el efecto.
- No se usa «haz clic»: la instrucción describe la tarea, no el dispositivo.
- El mismo efecto conserva el mismo verbo en todo el producto.
- Acciones destructivas nombran el objeto: «Eliminar encuentro».

### 10.4 Mensajes del sistema

| Estado | Debe responder |
|---|---|
| **Éxito** | Qué ocurrió, dónde quedó y qué puede hacerse después |
| **Error recuperable** | Qué no ocurrió y la acción exacta para resolverlo |
| **Error no recuperable** | Qué se conservó, qué apoyo existe y cómo salir sin más pérdida |
| **Vacío** | Por qué no hay contenido y cuál es el siguiente paso posible |
| **Permiso** | Para qué se solicita, qué se hará con él y qué alternativa existe |
| **Privacidad** | Quién verá la información, con qué propósito y cuándo puede cambiarse |

La promesa debe corresponder al comportamiento real. No se afirma que un enlace dura 90 días si vence antes, ni que algo se guardó antes de la confirmación del servidor.

### 10.4.1 Vocabulario canónico de la participación

Un concepto se nombra igual en todas las superficies: crear, preparar, conducir, participar y proyectar. Se adoptó en la auditoría UX de Encuentros del 11-10-2026, porque un mismo dato se llamaba «consigna», «invitación» y «pregunta» según la pantalla.

| Concepto | Nombre en la interfaz | No se usa en la interfaz |
|---|---|---|
| Lo que el grupo responde | **Pregunta para el grupo** (en conversación: «la pregunta») | Consigna principal, invitación del muro |
| Varias preguntas dentro de un muro | **Varias preguntas** | Intents, carriles |
| Para qué se hace una actividad | **Para qué lo hacemos** | Contexto |
| Una parte de la agenda | **Momento** | Bloque |
| Lo que escribe cada persona | **Aporte**; en el muro, **nota** | Contribución |
| Mostrar el acceso al salón | **Proyectar el QR** | Mostrar acceso, compartir acceso |

Los nombres internos (`intents`, `prompt`, `carriles`) siguen en el código y no aparecen en pantalla.

**Jerarquía.** En toda superficie de participación y proyección, la pregunta para el grupo es el texto de mayor jerarquía. El nombre de la actividad o del momento va como antetítulo.

### 10.5 Lenguaje incluyente y comprensible

- Español claro, frases directas y vocabulario consistente.
- Sin infantilizar, burocratizar ni convertir la cercanía en exceso de entusiasmo.
- Siglas y términos especializados se explican al primer uso.
- El contenido crítico no depende de metáforas.
- Las instrucciones se prueban con personas que no conocen el producto.

---

## 11. Elegir la representación adecuada

La interfaz no usa una tabla, gráfico o tarjeta porque el componente exista, sino porque ayuda a responder una pregunta.

| Recurso | Úselo para | Evítelo cuando | En móvil y accesibilidad |
|---|---|---|---|
| **Prosa breve** | Explicar propósito, contexto o conclusión | Se comparan muchos campos repetidos | Párrafos cortos, subtítulos y ancho de lectura controlado |
| **Lista** | Elementos equivalentes o comprobaciones | Importa cruzar filas y columnas | Mantener orden semántico y etiquetas completas |
| **Pasos** | Secuencia dependiente | Las acciones pueden realizarse en cualquier orden | Mostrar etapa actual y permitir volver sin perder datos |
| **Tabla** | Comparación exacta, búsqueda o campos repetidos | Solo hay dos o tres datos simples o el contenido es narrativo | Priorizar columnas, permitir desplazamiento anunciado o transformar cada fila con encabezados visibles |
| **Gráfico** | Tendencia, distribución o relación visual | Se necesita leer un valor exacto o hay pocos datos | Incluir conclusión textual, valores accesibles y alternativa tabular |
| **Diagrama** | Relaciones, flujo o estructura | La relación puede explicarse en una frase | Orden de lectura, texto alternativo y equivalente lineal |
| **Línea de tiempo** | Secuencia cronológica con hitos | Solo importa el estado actual | Lista cronológica equivalente; no depender de posición o color |
| **Mapa** | La ubicación es parte de la pregunta o decisión | La geografía es decorativa | Búsqueda, lista alternativa, teclado y confirmación de lugar |
| **Contador o indicador** | Un cambio requiere atención o acción | Es una cifra de vanidad sin consecuencia | Nombre accesible y significado, no solo número o color |
| **Tarjeta** | Cada objeto tiene identidad y acción propia | Se usa como contenedor genérico para todo | Jerarquía interna estable y acciones no ambiguas |

### 11.1 No convertir todo en dashboard

Un tablero es pertinente cuando una persona debe vigilar varios estados y decidir entre ellos. Si existe una siguiente acción clara, esa acción se presenta primero. Los indicadores que no cambian ninguna decisión se retiran o se llevan a un informe.

### 11.2 Tablas

- Encabezados describen el dato, no su formato.
- Las acciones de fila están cerca del objeto y tienen nombre accesible.
- Orden, filtro y búsqueda muestran su estado.
- Una tabla vacía diferencia «no hay datos» de «los filtros no encontraron resultados».
- En móvil se priorizan campos; no se oculta información crítica sin una ruta para verla.

### 11.3 Gráficos

Todo gráfico debe declarar la pregunta que responde y ofrecer una frase con el hallazgo principal. Color, forma y etiqueta trabajan juntos. La persona puede acceder a los datos que sustentan la visualización.

---

## 12. Formularios y entrada de información

### 12.1 Estructura

- Una columna es la opción inicial.
- Los campos se agrupan por decisión, no por tipo técnico.
- Cada campo tiene etiqueta persistente.
- Lo opcional se marca explícitamente; no se obliga a deducirlo.
- El orden de teclado coincide con el orden visual.
- Tipo de entrada, autocompletado y teclado móvil corresponden al dato.
- Se pide solo la información necesaria para el propósito declarado.

### 12.2 Formulario o asistente

Se usa un asistente cuando hay etapas conceptuales, dependencias o decisiones que cambian lo siguiente. No se divide un formulario solo para reducir su altura. El progreso nombra las etapas, permite comprender cuánto falta y conserva lo ya ingresado.

### 12.3 Validación

- Se valida al salir del campo o al intentar continuar, no mientras la persona apenas escribe, salvo formatos inequívocos.
- El error aparece junto al campo, se anuncia y explica cómo corregirlo.
- Al enviar, el foco va al resumen o al primer error.
- Los datos válidos permanecen.
- Las restricciones de formato se muestran antes del error.

### 12.4 Archivos, cámara y permisos

- Antes de abrir cámara, micrófono o selector se explica para qué se necesita.
- Se ofrece alternativa cuando sea posible.
- Carga, procesamiento, éxito y fallo son estados distintos.
- Se informa tamaño, formato y alcance de publicación antes de transferir.

### 12.5 Acciones

- Una acción primaria por etapa.
- La secundaria más importante permanece visible sin competir.
- Deshabilitar solo es válido si se explica qué falta; cuando sea más claro, se permite activar y se lleva al primer problema.
- Los botones no cambian de lugar al cargar.
- Acciones largas muestran progreso y evitan envíos duplicados.

---

## 13. Estados, respuesta y recuperación

Toda superficie con datos debe diseñar, como mínimo:

| Estado | Respuesta esperada |
|---|---|
| **Inicial** | Contexto y siguiente acción |
| **Cargando** | Qué se espera y estructura estable; indicador solo si la espera es perceptible |
| **Vacío inicial** | Oportunidad para comenzar |
| **Sin resultados** | Filtros activos y forma de ampliarlos |
| **Éxito** | Resultado, ubicación y continuidad |
| **Error** | Recuperación, datos conservados y ayuda si aplica |
| **Sin conexión** | Qué puede continuar y qué queda pendiente |
| **Sin permiso** | Razón, alcance y ruta válida |
| **Solo lectura o cerrado** | Qué puede consultarse y quién puede cambiar el estado |
| **Contenido actualizado** | Aviso no intrusivo y control sobre el momento de incorporar cambios |

### 13.1 Carga

Un esqueleto reproduce la estructura real y evita saltos. No simula contenido que quizá no exista. En operaciones rápidas es preferible conservar la vista y mostrar progreso en la acción.

### 13.2 Deshacer antes que confirmar

Cuando una acción es fácilmente reversible, se ejecuta y ofrece **Deshacer**. Se pide confirmación antes de una acción destructiva, irreversible, masiva o con consecuencias para otras personas. La confirmación nombra el objeto y el alcance.

### 13.3 Tiempo y sesiones

- Se avisa antes de cerrar una sesión con trabajo no guardado.
- Un cronómetro de participación es opcional y no borra ni cierra aportes al llegar a cero.
- Las fechas muestran zona horaria cuando la diferencia puede importar.
- Los estados temporales no dependen de color o animación.

---

## 14. Sistema de componentes

Un componente entra al sistema cuando resuelve un problema repetido, tiene estados definidos y puede conservar su significado entre productos.

### 14.1 Familias mínimas

| Familia | Componentes |
|---|---|
| **Acción** | Botón, enlace, grupo de acciones, acción persistente, menú contextual |
| **Entrada** | Campo, área de texto, selector, casilla, opción, archivo, búsqueda |
| **Orientación** | Cabecera, breadcrumb, navegación local, pestañas, pasos, progreso |
| **Contenido** | Texto, lista, tarjeta, objeto de mesa, tabla, cifra, recurso |
| **Estado** | Etiqueta, aviso, mensaje en línea, progreso, estado vacío, notificación |
| **Capa** | Hoja móvil, diálogo, panel bajo demanda, ayuda contextual |
| **Participación** | Consigna, compositor, aporte, filtros, contador de nuevos, acción de compartir |
| **Marco** | Pie completo, pie compacto, marco de sesión, marco de proyección |

### 14.2 Contrato de cada componente

El catálogo debe documentar:

- propósito y cuándo no usarlo;
- anatomía y contenido requerido;
- tamaños y variaciones permitidas;
- estados: normal, `hover`, foco, activo, deshabilitado, carga, error y éxito cuando apliquen;
- comportamiento con teclado y lector de pantalla;
- adaptación a móvil y textos largos;
- tokens y dependencias;
- ejemplo real y contraejemplo.

### 14.3 Composición

Los componentes no reemplazan la jerarquía. Cinco tarjetas correctas pueden formar una pantalla confusa si todas pesan igual. La composición debe declarar qué es contexto, qué es objeto, qué es acción y qué es resultado.

---

## 15. Lenguaje visual

Tipografía, color, forma, materiales y movimiento se rigen por el [Sistema de diseño Dialegu](SISTEMA-DISENO-DIALEGU.md). Este manual añade los criterios de uso.

### 15.1 Tipografía

- La jerarquía usa tamaño, peso, espacio y estructura; el color no carga solo con ella.
- El texto manuscrito representa voz humana o aporte, no instrucciones largas ni datos operativos.
- La «a» escolar y la escritura manual se reservan para las superficies de diálogo definidas en el sistema.
- Se evitan bloques completos en mayúscula.
- El tamaño y la altura de línea se prueban con acentos, nombres largos y contenido real.

### 15.2 Color

- El color de pilar orienta; no sustituye estados semánticos.
- Error, advertencia, éxito e información conservan significado en todo el ecosistema.
- Ninguna distinción depende solo del color.
- Los fondos de cartulina siempre usan la tinta emparejada y verificada en el sistema.

### 15.3 Espacio y forma

- El espacio agrupa antes de que lo haga un borde.
- No toda agrupación necesita tarjeta.
- Radio y sombra expresan el tipo de objeto, no decoración arbitraria.
- En modo mesa, lo que aparece sobre el lienzo se comporta como objeto; paneles y navegación quedan fuera de la mesa.

### 15.4 Iconos e imágenes

- Un icono acompaña una etiqueta cuando el significado no es universal.
- No se usan emojis como controles o marcadores del sistema.
- Fotografía e ilustración aportan contexto real, diversidad o comprensión.
- Toda imagen informativa tiene alternativa; la decorativa no añade ruido al lector de pantalla.

### 15.5 Movimiento

- Explica origen, destino, cambio de estado o relación espacial.
- No retrasa una acción frecuente.
- Las actualizaciones colectivas no compiten por atención.
- Se respeta `prefers-reduced-motion` y existe equivalente sin movimiento.

---

## 16. Accesibilidad, inclusión y cuidado

La referencia mínima es WCAG nivel AA, pero el objetivo es que la experiencia funcione en situaciones reales, no solo superar una lista técnica.

### 16.1 Percepción y operación

- HTML semántico y landmarks antes que roles añadidos.
- Encabezados con estructura lógica.
- Foco visible, orden coherente y retorno al disparador.
- Todo se completa con teclado sin trampas.
- Etiquetas, nombres accesibles y mensajes de estado anunciados.
- Contraste de texto y controles verificado en sus fondos reales.
- Subtítulos, transcripción o alternativa para medios pertinentes.

### 16.2 Comprensión

- Una idea principal por bloque.
- Instrucciones antes de la acción.
- Consistencia de nombres, posición y comportamiento.
- Tiempo suficiente; extensiones de tiempo cuando aplique.
- Errores que permiten aprender y corregir.
- Confirmaciones proporcionales al riesgo.

### 16.3 Contextos de uso

La revisión incluye:

- conexión lenta o intermitente;
- pantalla pequeña o con brillo exterior;
- uso con una mano;
- persona que lee despacio o usa traducción;
- tecnología de asistencia;
- sala compartida, proyector o dispositivo prestado;
- contenido sensible, memoria, víctimas o relaciones de poder.

### 16.4 Participación segura

Antes de aportar se entiende quién verá el contenido, si tendrá nombre, si podrá editarse y cómo se moderará. El diseño no presiona para compartir más datos de los necesarios ni usa urgencia artificial para obtener participación.

---

## 17. Rendimiento, privacidad y confianza

### 17.1 Rendimiento percibido y real

- CSS y JavaScript se cargan por ruta.
- Las fuentes se autoalojan y se cargan solo en los pesos usados.
- Imágenes tienen dimensiones, formatos y tamaños apropiados.
- La acción responde de inmediato con un estado honesto.
- La funcionalidad esencial no depende de una animación, video o librería pesada.
- Los presupuestos por ruta del sistema de diseño se miden en condiciones móviles y caché vacía.

### 17.2 Privacidad en contexto

La política institucional no sustituye la explicación junto al dato. Antes de pedir información se indica:

- para qué se usa;
- quién puede verla;
- si se publica o comparte;
- cuánto tiempo se conserva cuando sea relevante;
- cómo corregirla, retirarla o pedir ayuda.

### 17.3 Confianza

- El sistema no crea falsos estados de éxito.
- Las recomendaciones explican por qué aparecen cuando afectan decisiones relevantes.
- La intervención de IA se identifica según su alcance y riesgo.
- No se usan patrones de presión, opciones preseleccionadas engañosas ni obstáculos para salir.

---

## 18. Medición y pruebas

Se mide si la persona logra su propósito, no cuántos componentes se implementaron.

### 18.1 Tareas de prueba comunes

1. Llegar desde un enlace o QR y explicar dónde está.
2. Encontrar la acción principal sin indicaciones externas.
3. Completarla y reconocer si tuvo éxito.
4. Recuperarse de un error de red, dato o permiso.
5. Volver más tarde y retomar.
6. En participación, aportar y encontrar el aporte en el resultado colectivo.
7. En facilitación, cambiar el estado sin perder de vista al grupo.

### 18.2 Indicadores útiles

| Indicador | Qué revela |
|---|---|
| Finalización de tarea | Si el recorrido permite lograr el propósito |
| Tiempo y pasos hasta la acción | Fricción y distancia de revelación |
| Errores y recuperación | Claridad de campos, estados e instrucciones |
| Abandono por etapa | Dónde se rompe la continuidad |
| Borradores perdidos o envíos repetidos | Confianza y respuesta del sistema |
| Solicitudes de ayuda | Lo que la interfaz no logra explicar |
| Accesibilidad por tarea | Barreras reales, no solo defectos automáticos |

Visitas, clics y tiempo de permanencia no prueban por sí solos que una experiencia aporte valor.

### 18.3 Evidencia de aprobación

Una funcionalidad de riesgo bajo puede verificarse con revisión experta, pruebas automáticas y recorrido manual. Participación en vivo, acceso, publicación, datos sensibles, cámara, mapa o flujos centrales requieren además prueba con personas y dispositivos reales.

---

## 19. Entrega y gobernanza

### 19.1 Ficha mínima de una funcionalidad

Toda historia o propuesta de interfaz debe incluir:

1. persona, rol y contexto;
2. problema y resultado esperado;
3. familia de interfaz (§5);
4. etapa del recorrido (§4);
5. acción principal y alcance;
6. información esencial, de orientación y bajo demanda;
7. estados y recuperación;
8. comportamiento móvil, escritorio y teclado;
9. copy final, no texto de relleno;
10. privacidad, accesibilidad y rendimiento;
11. evidencia y criterios de aceptación.

### 19.2 Definición de terminado

- [ ] La tarea principal se entiende sin explicación externa.
- [ ] La acción principal es única, concreta y visible en el momento correcto.
- [ ] El marco y el pie corresponden a la familia de interfaz.
- [ ] La jerarquía distingue contexto, objeto, acción y resultado.
- [ ] Existen estados inicial, carga, vacío, éxito, error, permiso y conexión que apliquen.
- [ ] No se pierde información al volver, cambiar de panel o fallar la red.
- [ ] El móvil fue diseñado, no solo reducido, y probado con teclado.
- [ ] Teclado, foco, lector de pantalla, contraste, zoom y movimiento reducido fueron verificados.
- [ ] El copy dice la verdad y nombra la recuperación.
- [ ] La privacidad se explica junto a la decisión correspondiente.
- [ ] El peso de la ruta cumple el presupuesto.
- [ ] La evidencia demuestra el recorrido completo y no solo la vista estática.

### 19.3 Excepciones

Una excepción documenta:

- la necesidad que no cubre la norma;
- la regla de la que se aparta;
- el riesgo y la mitigación;
- la prueba realizada;
- si el patrón debe volver al sistema común.

---

## 20. Aplicación inicial en Dialegu Platform

Esta priorización convierte el manual en cambios verificables sin rediseñar toda la plataforma a la vez.

### Prioridad 0 — Eliminar interferencias y asegurar la participación

1. Crear variantes explícitas de layout: pie completo, compacto y sin pie.
2. Retirar el pie institucional completo de dashboards, asistentes, administración, sesiones y herramientas activas.
3. Inventariar las interfaces de participación y asegurar que su acción contextual permanezca visible en móvil y escritorio.
4. Verificar teclado móvil, áreas seguras, `dvh`, foco y conservación de borradores.

### Prioridad 1 — Hacer coherente el recorrido

1. Clasificar las rutas por familia de interfaz (§5).
2. Normalizar la jerarquía de instrucciones y el vocabulario de acciones.
3. Diseñar todos los estados de las rutas centrales, incluidos sin conexión, permisos y sesión vencida.
4. Corregir mensajes cuya promesa no coincide con el comportamiento real.
5. Definir el patrón común consigna–campo–acción–resultado para participación.

### Prioridad 2 — Consolidar el sistema reusable

1. Documentar componentes con su contrato completo (§14.2).
2. Crear patrones accesibles para tablas, gráficos, hojas móviles y acciones persistentes.
3. Incorporar ejemplos reales al catálogo vivo de `@dialegu/diseno`.
4. Medir rutas clave y convertir los presupuestos provisionales en límites informados.

### Prioridad 3 — Evaluar y aprender

1. Probar los recorridos comunes con personas de distintos roles y experiencia digital.
2. Registrar fricciones y decisiones en el sistema, no solo en incidencias locales.
3. Llevar al núcleo los patrones que se repiten entre Dialegu, Leer y Sistematízame.

---

## 21. Revisión rápida de una pantalla

Antes de aprobar una vista, debe poder responderse **sí** a estas preguntas:

1. ¿Se reconoce dónde se está y qué está ocurriendo?
2. ¿La información visible es la necesaria para este momento?
3. ¿La acción principal se encuentra y comprende sin buscarla?
4. ¿Se sabe qué ocurrirá con los datos o el aporte?
5. ¿El resultado y el siguiente paso quedan claros?
6. ¿El marco institucional acompaña y no compite?
7. ¿Funciona con texto largo, teclado, zoom, red inestable y pantalla pequeña?
8. ¿Los errores conservan el trabajo y permiten recuperarse?
9. ¿La representación elegida —texto, lista, tabla, gráfico, mapa— ayuda a responder una pregunta real?
10. ¿La pantalla se siente Dialegu porque cuida el diálogo, y no solo porque usa sus colores?

Si varias respuestas son negativas, la vista no está terminada aunque coincida visualmente con el catálogo.
