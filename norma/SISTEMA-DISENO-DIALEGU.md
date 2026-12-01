# Sistema de diseño Dialegu

> **Origen:** este documento vivía en `docs/` de Web-Dialegu y se trasladó al Referente el 30-11-2026 (última versión allí: 12-10-2026). Desde ahora se edita aquí. Las rutas `docs/…` que aparecen abajo se refieren a Web-Dialegu, salvo que se indique otra cosa.

> Versión 0.8 · 29-09-2026 · **En adopción**
> Alcance: la web y la plataforma Dialegu (dialegu.com), Leer Dialegu (leer.dialegu.com) y Sistematízame (sistematiza.dialegu.com).
> Implementación: paquete `@dialegu/diseno`, publicado en https://github.com/Vialgusi/dialegu-diseno (v0.7.0), y su catálogo vivo.
> Experiencia e interfaz: [Manual integral de experiencia e interfaz Dialegu](MANUAL-EXPERIENCIA-INTERFAZ-DIALEGU.md), revisión 0.1.
> Ilustración: [Personas pequeñas, acciones compartidas](DIALEGU-ESTILO-ILUSTRACIONES.md), familia A/C, referencias oficiales y prompts para Encuentros y la comunicación del ecosistema.
> Aplicación al producto Encuentros: [Definición integral de producto y viaje](FLUJO-Y-EXPERIENCIA-OPTIMA-ENCUENTROS.md), propuesta v0.2.1 del 11-10-2026. Consolida recorrido, información por rol, ambientación funcional y criterios de entrega; sus propuestas están pendientes de revisión y no modifican las reglas vigentes de este sistema.
> Diagnóstico de partida: `AUDITORIA-SISTEMA-DISENO-ECOSISTEMA-2026-09-25.md`.
>
> **Cambios de la 0.8:** se versionan las decisiones R10 a R17, que ya estaban aplicadas en Sistematízame y Leer pero solo existían en una copia local del documento. Las herramientas que comparten los productos pasan a tener una ficha con su tabla de paridad (§6.6).
>
> **Cambios de la 0.7:** el sistema deja de reducirse a identidad y componentes: incorpora como norma operativa el manual integral de experiencia e interfaz, con recorridos, familias de superficie, participación, contenido, estados, móvil, accesibilidad y criterios de aceptación. La documentación y el paquete adquieren versiones independientes.
>
> **Cambios de la 0.6:** Fraunces vuelve a ser variable, con tamaño óptico, y el paquete incorpora EB Garamond como fuente opcional para Leer.
>
> **Cambios de la 0.5:** la mesa de Encuentros sirve desde el propio dominio los mismos pesos de Fraunces, Instrument Sans y Shantell Sans que antes pedía a Google Fonts.
>
> **Cambios de la 0.4:** se adoptan Dialegu Escolar, el repositorio público y la cartulina de cuatro colores; revisión de cobertura de la tipografía de diálogo; evaluación de salir de Google Fonts; primera adopción en la proyección viva; mesa de noche.
>
> **Cambios de la 0.3:** la «a» escolar y lo escrito a mano pasan a ser criterio del sistema; toda decisión se justifica desde el viaje de la persona; gobernanza ágil de pregunta y respuesta; el código se comparte como dependencia de Git con versión; foco verificado en los sitios publicados; primer paquete y catálogo.

---

## 1. Para qué existe

Dialegu funciona en sitios separados, con repositorios y públicos distintos. Este sistema no busca que se vean iguales. Busca que la persona:

1. **Reconozca que está en Dialegu** en cualquiera de sus sitios: la misma voz, la misma manera de aportar, el mismo cuidado por la accesibilidad.
2. **Encuentre en cada producto lo que lo hace propio**: la tríada de pilares de la web, la calidez literaria de Leer y la accesibilidad como identidad de Sistematízame.
3. **Aporte de la misma forma en todas partes.** Venimos de la facilitación con tarjetas (Metaplan). Donde un grupo lee, conversa o construye, aparece la misma mesa: cartulinas, lo escrito a mano y la «a» escolar.

### 1.1 Criterio rector: el viaje de la persona

**Toda decisión de este sistema pasa por el viaje y la experiencia de quien lo usa.** La estética es un valor agregado que facilita lo que proponemos, no un fin. Cada regla dice qué momento del viaje sirve:

| Momento | Qué necesita la persona | Qué decide el sistema |
|---|---|---|
| **Llegar** | Saber dónde está y en qué producto | Identidad del tema, marca, título |
| **Entender** | Saber qué se le pide y con qué criterio decidir | Voz, consigna, tipografía legible |
| **Aportar** | Escribir sin fricción y sentir que es su voz | Modo mesa: un solo gesto, lo escrito a mano |
| **Ver que llegó** | Confirmar que su aporte está y dónde | Estados, aviso breve, postit en la mesa |
| **Leer a los demás** | Recorrer muchos aportes sin ruido | Muro tipo corcho, filtros de cartulina, tipo escrito |
| **Volver** | Encontrar su lugar otra vez, en cualquier dispositivo | Consistencia entre productos, foco, estados |

Una regla que no sirve a ningún momento sobra. Una propuesta estética que estorba a un momento se descarta aunque sea bella.

---

## 2. Tres capas

| Capa | Qué contiene | Momento que protege |
|---|---|---|
| **Núcleo** | Lo que la persona lleva de un producto a otro: papeles tipográficos, estados, foco, contraste, radios, movimiento, voz, rendimiento | Entender, ver que llegó, volver |
| **Temas** | Lo que diferencia a cada producto: paleta, familia de sitio, carácter de los títulos, ilustración, componentes propios | Llegar |
| **Modo mesa** | La capa de participación: papel, cartulina, lo escrito a mano, la «a» escolar y los objetos para aportar | Aportar, leer a los demás |

### Qué es común y qué puede variar

| Elemento | Común | Puede variar por producto | Por qué, desde el viaje |
|---|---|---|---|
| Tipografía de diálogo (§4.2) | Mano (Shantell Sans) y diálogo con «a» escolar | — | Aportar se siente igual en todas partes |
| Tipografía de sitio | Token `--dlg-font-interfaz`, Instrument Sans por defecto | Un tema la sobrescribe para todo el producto, con motivo. Hoy: Sistematízame con Atkinson Hyperlegible | Llegar: cada producto tiene su voz |
| Títulos | Fraunces en sitio | Peso y escala | Llegar |
| Estados | Valores fijos (§4.3) | — | Quien se equivoca reconoce el error en cualquier producto |
| Foco | Regla y pares autorizados; tinta fija en la mesa | Color en sitio, dentro de los pares | Quien navega con teclado nunca se pierde |
| Texto, superficies, acción | Nombres de los tokens | Valores | Llegar: identidad del producto |
| Cartulina | Material: cuatro colores con su tinta | Significado de cada color | Aportar: el mismo objeto con el sentido de cada actividad |
| Forma, movimiento, voz | Reglas del núcleo | Momentos de firma | Entender y volver |

---

## 3. Arquitectura de marca

| Producto | Relación con Dialegu | Cómo se firma |
|---|---|---|
| Web y plataforma | **Marca madre** | Logo Dialegu |
| Leer Dialegu | **Submarca** | Logo Dialegu con «Leer» como producto |
| Sistematízame | **Marca respaldada** | Logo propio, con «una iniciativa de Dialegu» en el pie y en el acceso |

**Juego de logos (D1).** Hoy hay cinco archivos de logo en la plataforma y otro en Leer, sin reglas. Hace falta un juego oficial con estas variantes:
- color sobre claro;
- una tinta;
- invertido;
- reducido para móvil;
- favicon y SVG maestro.

Cada variante lleva su zona de protección y su tamaño mínimo.

---

## 4. Núcleo

### 4.1 Principios

1. **El viaje de la persona decide** (§1.1).
2. **Claridad antes que espectáculo.** Dónde estoy, qué puedo hacer, cuál es el siguiente paso.
3. **Calidez con rigor.** Cercanía de lo escrito a mano, confianza institucional y precisión editorial.
4. **Ningún aporte es menor.** Lo propio junto a lo colectivo.
5. **El color nunca comunica solo.** Tipos y estados llevan siempre texto.

### 4.2 Tipografía

**Criterio del ecosistema:** en las superficies de diálogo usamos **la «a» escolar**, la de círculo y palito que se aprende a escribir en la escuela latinoamericana. Además, **lo que escribe una persona se ve escrito a mano**, como una tarjeta de Metaplan. Da cercanía y nostalgia de lo manuscrito, y le habla a familias, docentes y lectores iniciales con la letra que conocen. El sistema de fuentes es homogéneo dentro de esas superficies.

**Superficies de diálogo:** todo lugar donde se lee en común, se conversa o se cocrea:
- el lector de colecciones y las páginas de cocreación de Leer;
- la mesa y la vista de participante de Encuentros;
- la proyección viva;
- los muros y herramientas colectivas de Sistematízame.

Las páginas institucionales, las landings, los paneles y la administración son **superficies de sitio**.

**Qué fuentes tienen la «a» escolar** (verificado dibujando cada una):

| «a» escolar | «a» de imprenta |
|---|---|
| Shantell Sans, Andika, Playpen Sans, Patrick Hand, Comic Neue, Edu SA Beginner | Instrument Sans, Atkinson Hyperlegible, Fraunces, EB Garamond, Lexend, Nunito |

**Hallazgo:** en la mesa de hoy conviven las dos. El aporte en Shantell Sans usa la escolar; los botones, filtros y contadores en Instrument Sans usan la de imprenta. Ninguna de las fuentes de interfaz actuales trae la «a» escolar como alternativa.

**Papeles tipográficos:**

| Papel | Familia | Qué lleva | Dónde | Token |
|---|---|---|---|---|
| **Mano** | Shantell Sans (400, 600) | Lo que escribe una persona: aportes, tarjetas, rótulos, títulos de la mesa en 400 | Diálogo | `--dlg-font-mano` |
| **Diálogo** | **Dialegu Escolar** (400, 700) — adoptada (R5) | Lo que se pulsa o se lee como dato en una superficie de diálogo: botones, filtros, contadores, etiquetas | Diálogo | `--dlg-font-dialogo` |
| **Interfaz de sitio** | Instrument Sans (400, 600, 700) por defecto; Atkinson Hyperlegible en Sistematízame | Botones, navegación y datos en páginas de sitio | Sitio | `--dlg-font-interfaz` |
| **Títulos** | Fraunces (400, 600) | La voz pública | Solo sitio | `--dlg-font-titulo` |
| **Lectura larga** | EB Garamond | Manifiestos y textos extensos de Leer | Sitio de Leer | `--leer-font-lectura` |

**Dialegu Escolar** es Andika (SIL International), diseñada para personas que aprenden a leer: «a» y «g» escolares, I, l y 1 bien diferenciadas, y cifras del mismo ancho por defecto, así que los contadores no bailan. Es solo un 3 % más ancha que Instrument Sans, con la misma altura de letra, así que reemplaza sin rehacer la maquetación. Se renombró porque la licencia OFL reserva el nombre «Andika» para la fuente sin modificar, y el recorte a latín cuenta como modificación. Limitación: solo tiene pesos 400 y 700.

**Opciones para la interfaz de diálogo (D12):**

| Opción | Qué implica | A favor | En contra |
|---|---|---|---|
| **A · Dialegu Escolar en superficies de diálogo** *(recomendada)* | Mano y diálogo con «a» escolar; el sitio conserva su fuente | Homogeneidad donde la persona aporta y lee en común; cambio acotado | Dos sistemas de «a» en el ecosistema, separados por tipo de superficie |
| **B · Dialegu Escolar en todo el ecosistema** | También en sitio, reemplazando Instrument y Atkinson | Máxima homogeneidad | La web y Sistematízame pierden su voz propia; conviene probarla con personas antes |
| **C · Sin cambio** | Instrument Sans en la interfaz de la mesa | Nada que migrar | Mezcla de «a» en la misma superficie |

**Decisión (R5): opción A.** Dialegu Escolar en todas las superficies de diálogo. La opción B se evaluará con una prueba de usabilidad cuando A esté en uso.

#### 4.2.1 ¿Responde a todas las necesidades del diálogo?

Revisado contra los caracteres que usan hoy las vistas de Leer, Encuentros y Sistematízame, y contra lenguas indígenas escritas en latín:

| Necesidad | Dialegu Escolar | Shantell Sans (mano) | Cómo queda resuelto |
|---|---|---|---|
| Español y portugués (ñ, tildes, ¿¡, «», —) | Sí | Sí | Recorte latino, siempre cargado |
| Lenguas indígenas en latín: vocales nasales (ẽ ĩ ũ ỹ), largas (ā ē ī ō ū) | Sí | Sí | Recorte extendido, **solo se descarga si la página lo usa** |
| La ɨ (embera y otras) | Sí | **No** | Cuando falta en Shantell, la dibuja Dialegu Escolar, que también tiene la «a» escolar |
| Signos que usan las vistas: ≥ ≤ ≠ ∞ √ | Sí | Parcial | Incluidos en el recorte latino |
| Cifras del mismo ancho para contadores | **Sí, por defecto** | Con `tnum` | Sin configuración extra |
| Personas que aprenden a leer (I, l y 1 distintas; «a» y «g» escolares) | Diseñada para eso | «a» escolar | — |
| Pesos | 400 y 700 | 400 y 600 | En superficies de diálogo se usan 400 y 700. Un 600 se ve como 700 |
| Cursiva | No incluida | No incluida | Se separa por peso, no por cursiva (la misma regla que ya usa Leer para el contraste) |
| Símbolos «＋» ancho, ①, ❶, ℹ, ⟳ | **No** | **No** | Se reemplazan por «+» común o íconos en SVG. Hoy los dibuja otra fuente del sistema |
| Proyección a distancia | Altura de letra 0,51 | 0,49 | Legible; verificado en la proyección viva |

**Peso en una superficie de diálogo en español:** unos 87 KB de fuentes (Dialegu Escolar 400 y 700, y Shantell 400), en caché después de la primera visita.

**Reglas:**
- Máximo dos familias en una superficie de diálogo (mano y diálogo) y tres en una de sitio.
- En la mesa, los títulos van en mano y peso 400. La jerarquía la marca el tamaño.
- Solo se cargan los pesos que se usan. Hoy Leer pide Fraunces 900 y no lo carga.
- Ningún estilo global de encabezados con negrita obligatoria.
- **Fuentes autoalojadas** desde el paquete (§7.3), recortadas a latín. Sin Google Fonts (D2). Una superficie de diálogo descarga unos 83 KB de fuentes.

### 4.3 Color

| Token | Para qué | ¿Quién fija el valor? | Por qué, desde el viaje |
|---|---|---|---|
| `--dlg-texto` · `--dlg-texto-suave` | Texto | Cada tema | Llegar: el tono del producto |
| `--dlg-fondo` · `--dlg-superficie` · `--dlg-borde` | Lienzo, tarjetas, líneas | Cada tema | Llegar |
| `--dlg-accion` · `--dlg-accion-texto` | Acción principal | Cada tema, con par AA | Entender: una acción clara por pantalla |
| `--dlg-foco` · `--dlg-foco-sobre-oscuro` | Foco | Cada tema, dentro de los pares de §4.6. **En la mesa, fijo** | Volver y navegar con teclado sin perderse |
| `--dlg-exito` · `--dlg-aviso` · `--dlg-error` · `--dlg-info` | Estados | **El núcleo, fijo** | Ver que llegó y corregir: el mismo significado en todas partes |

**Estados del núcleo** (texto sobre blanco · sobre su fondo suave):

| Estado | Color | Fondo suave | Contraste |
|---|---|---|---|
| Error | `#8E2437` | `#FCF1F2` | 8,54 · 7,73 |
| Aviso | `#8A5A00` | `#FBF4E4` | 5,93 · 5,41 |
| Éxito | `#435C31` | `#F1F5EC` | 7,46 · 6,76 |
| Información | `#1F3A5F` | `#EEF3F8` | 11,48 · 10,29 |

**Contraste:**
- Texto normal ≥ 4,5:1.
- Texto grande y elementos gráficos ≥ 3:1.
- Un color que no llega a 4,5 con blanco se usa como fondo o decoración, nunca en un botón con texto normal.

### 4.4 Forma

**Radios con nombre:**

| Token | Valor | Para qué |
|---|---|---|
| `--dlg-radio-control` | 8 px | Campos y botones |
| `--dlg-radio-tarjeta` | 12 px | Paneles y tarjetas |
| `--dlg-radio-marca` | 4 px | Estados y etiquetas |
| `--dlg-radio-media` | 2 px | Imágenes y mapas |

En la mesa, los papeles llevan esquinas asimétricas pequeñas (`0 0 3px 8px`).

**Sombras:** teñidas, nunca negras. Contacto en tinta y elevación en relato.

### 4.5 Movimiento

- Breve (150–600 ms) y con sentido físico: un libro que se saca del estante sube y se endereza, no crece.
- Un momento de firma por producto.
- `prefers-reduced-motion` desactiva lo no esencial.
- Nada de filtros sobre superficies que se animan o se repintan.

### 4.6 Accesibilidad y foco

- **Áreas táctiles de 44 px.**
- **Foco de 3 px con separación de 3 px.** El anillo se dibuja sobre el fondo que rodea al control y se mide contra ese fondo: **mínimo 3:1**.

**Pares autorizados** (verificados en `scripts/verificar.py` del paquete):

| Fondo alrededor del control | Foco | Contraste |
|---|---|---|
| Blanco, hoja, papel, piedra-50, slate-50 | Tinta `#1F3A5F` | 10,23–11,48 |
| Blanco, hoja, papel, piedra-50 (Sistematízame) | Pizarra `#2C5563` | 7,23–8,12 |
| Blanco, hoja, papel (sitio de Leer) | Encuentro `#A94E1E` | 4,93–5,53 |
| Cualquiera de las cuatro cartulinas | **Tinta** | 6,54–8,10 |
| Tinta, noche y otros fondos oscuros | Blanco | 11,48–18,19 |
| Anillo sin separación dentro de un botón de acción | Blanco | 5,18–5,59 |

- **En la mesa, el foco es siempre tinta.** El encuentro también pasa sobre cartulina, pero apenas (3,15–3,90); la tinta duplica el margen.
- **Prohibido:** tinta o pizarra sobre fondos de acción u oscuros (1,0–2,2), y blanco sobre fondos claros o cartulinas (1,02–1,75).

**Estado en los sitios publicados** (25-09-2026, recorrido con teclado real):

| Sitio | Resultado | Qué falta |
|---|---|---|
| Lector de colecciones de Leer | **15 de 15 controles con foco visible** (3 px, encuentro) | Su CSS declara tinta, pero una regla global con `!important` lo cambia a encuentro. Al adoptar el modo mesa pasa a tinta |
| Portada de dialegu.com | **14 de 23** con foco propio (3 px, slate oscuro) | La navegación de pilares, «Ingresar» y «Contáctanos» dependen del foco nativo del navegador (1 px, 2,4:1) |
| Sistematízame | Regla correcta en código (3 px, pizarra, separación 3 px) | En producción la hoja de estilos da 404 fuera de la portada, y fuera de ella no hay foco propio |

### 4.7 Voz

- La promesa es literalmente cierta.
- El error nombra la acción que lo resuelve, con el rótulo visible.
- Antes de pedir un dato, se dice con qué criterio decidir; después de una acción, qué pasó y dónde quedó.
- Se nombra el trabajo colectivo: «Compartir aporte», «Mi parte», «El conjunto».
- Cada audiencia tiene su vocabulario de estados, nunca el valor de la base de datos.

La lista de verificación completa está en `DISENO-COPY-Y-SISTEMA-VISUAL.md` §10.

### 4.8 Iconos, imagen e ilustración

- Iconos de trazo simple.
- **No emojis como marcadores de interfaz.** Hoy aparecen en la navegación de la web («🔵 Aprender»).
- Imágenes con contexto real, integradas con el fondo.
- Estilo de ilustración por tema.

### 4.9 Rendimiento

- CSS y JS por ruta.
- **Presupuesto por archivo**, que es la alarma temprana. El paquete lo verifica en `scripts/verificar.py`, y Leer con `check-asset-budget.mjs`.
- **Presupuesto por ruta**: peso transferido, comprimido y con caché vacía. Valores iniciales: CSS 50 KB · JS 120 KB · fuentes 120 KB · imágenes visibles 400 KB. **Son provisionales (D10)** hasta medir la línea base.

### 4.10 Nombres

| Prefijo | Capa |
|---|---|
| `--dlg-*` | Núcleo |
| `--web-*` · `--leer-*` · `--sis-*` | Temas |
| `--mesa-*` | Modo mesa |

---

## 5. Temas: lo que diferencia a cada producto

### 5.1 Web Dialegu (dialegu.com)

**Carácter:** institucional sin rigidez. La puerta al ecosistema.

| Rasgo | Decisión |
|---|---|
| **Firma** | La **tríada de pilares**: Facilitar en naranja, Aprender en azul, Innovar en violeta |
| **Tipografía** | Instrument Sans y Fraunces en home y landings |
| **Neutro** | Uno solo (D5); hoy conviven cuatro |
| **Acción** | Tinta en la home y el tono de texto del pilar en cada landing |

**Pilares con dos tonos**, uno para fondo o decoración y otro para texto y botones (D8):

| Pilar | Fondo o decoración | Texto y botones | Contraste |
|---|---|---|---|
| Facilitar | `#F97316` (2,8 con blanco) | `#C2410C` | 5,18 |
| Aprender | `#3B82F6` (3,68) | `#1D4ED8` | 6,70 |
| Innovar | `#A855F7` (3,96) | `#7E22CE` | 6,98 |

Hoy ningún botón de pilar con texto blanco pasa AA. El botón verde «Contáctanos» (3,3) tampoco, y no pertenece a ningún pilar.

### 5.2 Leer Dialegu (leer.dialegu.com)

**Carácter:** editorial vivo. La lectura como experiencia, con calidez, juego y seriedad cultural.

| Rasgo | Decisión |
|---|---|
| **Firma** | Papel, tinta y objetos de lectura: el libro plegable, el estante, el fanzine. El viaje del libro del estante a la mesa |
| **Paleta** | Tinta `#1F3A5F`, Encuentro `#E86F2D` / `#A94E1E` (texto y botones, 5,53), Papel, Hoja, Territorio, Relato |
| **Tipografía** | EB Garamond para lectura larga; Fraunces expresiva en portada y catálogo. **El lector y la cocreación son superficies de diálogo** |
| **Ilustración** | Crayón editorial, serigrafía geométrica y crayón minimal. La paleta de `ESTILOS-EDITORIALES` es solo de ilustración (D7) |
| **Por limpiar** | Alias duplicados, gris crudo, negrita global de encabezados y el `!important` del foco |

### 5.3 Sistematízame (sistematiza.dialegu.com)

**Carácter:** cercano y sereno. La fábula del elefante: lo propio y lo colectivo.

| Rasgo | Decisión |
|---|---|
| **Firma** | Fragmento y conjunto: la síntesis tiene peso de acción principal |
| **Paleta** | Piedra, Arcilla (`#A54F2C`, 5,59), Savia y Pizarra (la actual «tinta» renombrada, D6) |
| **Tipografía de sitio** | **Atkinson Hyperlegible**: la accesibilidad como identidad, única sobrescritura vigente de `--dlg-font-interfaz`. Sus muros y herramientas colectivas usan el modo mesa |
| **Componentes** | Primitivas `x-ui.*`: la referencia del ecosistema para componentes base |
| **Disciplina** | Colores prohibidos en vistas y pares de contraste publicados: el modelo de cumplimiento |

---

## 6. Modo mesa: la capa de participación

### 6.1 Cuándo se usa

En toda superficie de diálogo (§4.2). Es la ratificación de la «mesa como modo sesión» (V1 de `DISENO-COPY`).

### 6.2 Material

| Token | Valor | Qué es |
|---|---|---|
| `--mesa-papel` | `#F7F1E8` | La mesa |
| `--mesa-hoja` | `#FFFDF7` | Papeles y objetos |
| `--mesa-tinta` | `#1F3A5F` | Texto, foco y sombra de contacto |
| `--mesa-tinta-suave` | `#51483B` | Rótulos secundarios |
| `--mesa-relato` | `#B07A4F` | Sombra difusa |

### 6.3 La cartulina Bristol (D3)

Cuatro colores, cada uno con su tinta. Los hexadecimales son **de pantalla**:

| Cartulina | Fondo | Tinta | Contraste |
|---|---|---|---|
| Verde | `#AECBB0` | `#2E4B33` | 5,51 |
| Amarilla | `#F4D774` | `#5C4400` | 6,49 |
| Azul | `#A9DCE3` | `#17505A` | 6,02 |
| Roja | `#F3B79C` | `#7A3A16` | 4,94 |

**El material es común; el significado es de cada producto:**
- **Leer:** verde, roja y azul = «Me gustó», «Me hizo pensar», «Una idea».
- **Encuentros y proyección viva:** `mint` → verde, `sand` → amarilla, `sky` → azul, `coral` → roja.
- **Sala física:** verde, amarilla y azul.

El tipo **siempre va escrito**.

#### 6.3.1 Equivalencia física (D11)

| Soporte | Referencia |
|---|---|
| Pantalla | Los hexadecimales de §6.3 |
| Cartulina comprada | Muestra maestra: pliego comercial por color, identificado por proveedor, referencia y gramaje |
| Impresión | CMYK obtenido con prueba de impresión y aprobado contra la muestra maestra. Pantone solo si hay tinta directa |
| Tolerancia | ΔE00 ≤ 5 con espectrofotómetro; si no hay, aprobación visual lado a lado con luz de día |

### 6.4 Reglas de composición

Tomadas del lector de Leer:

1. Sobre la mesa solo hay objetos, nada de paneles.
2. Cada control es un objeto: pestaña de papel, trocito de cartulina, hoja suelta, corcho.
3. Dos familias: mano y diálogo (§4.2). Títulos en mano 400.
4. Inclinaciones pequeñas (−1,6° a 1,8°) que se enderezan al señalar.
5. Esquinas de papel asimétricas.
6. Sombras de tinta y relato.
7. El título en su propia fila, con los controles debajo.

### 6.5 Los objetos para aportar

| Objeto | Qué hace por la persona | Clase |
|---|---|---|
| Hoja «Compartir aporte» | Aportar en un solo gesto: primero escribe, señalar el lugar es opcional | `.feedback-write-button` |
| Redactor | Una hoja suelta donde el borrador sobrevive y descartar pide dos toques | `.feedback-composer` |
| Marca fantasma | Muestra dónde quedará el aporte mientras se escribe | `.feedback-ghost-pin` |
| Postit | El aporte, con su tipo escrito, su autoría y su lugar | `.feedback-note` |
| Filtros | Trocitos de cartulina para leer por tipo | `.feedback-legend` |
| Aviso | Un papelito que dice qué pasó | `.feedback-toast` |
| Observador | Muro tipo corcho: la letra según el largo, filtros y resumen | `.observer-board` |

El paquete ya trae la hoja, los filtros, el postit, el aviso y el observador (`mesa/mesa.css`, 10,7 KB). Conservan los nombres de clase de Leer y traen alias de sus variables, para que Leer lo adopte sin cambiar su marcado. El redactor y la marca fantasma siguen en Leer hasta la próxima versión.

### 6.6 Herramientas compartidas: ficha y paridad

Una misma herramienta (muro de aportes, muro de presentación, galería) vive en más de un producto. Sin un lugar común, cada producto la mejora por su lado y la mejora no vuelve: el muro de presentación nació en la mesa de Encuentros, Sistematízame lo pasó al modo mesa (R15) y Encuentros siguió con el diseño anterior hasta Vialgusi/Web-Dialegu#158.

Por eso cada herramienta compartida tiene **una ficha** en `dialegu-diseno/herramientas/`, junto al código del paquete:

- **Para qué sirve y en qué momento del viaje**, quién hace qué, y la anatomía de lo que se ve.
- **Comportamientos comunes**: lo que toda implementación debe hacer (buscar, ordenar, leer completo, proyectar, privacidad, estados).
- **Tabla de paridad**: qué tiene hoy cada producto, con la fuente verificada en el código.
- **Brechas y siguiente paso**, y las decisiones que la afectan.

Reglas:
1. Quien cambia una herramienta en un producto actualiza su ficha en el mismo trabajo, o abre la brecha en la tabla de paridad.
2. Lo que ya se probó en un producto se trae a los otros desde la ficha; no se rediseña.
3. Cuando dos productos comparten el mismo aspecto, el objeto pasa al paquete (como `.muro` y `.nota` en la 0.7.0).

---

## 7. Cómo decidimos y cómo se comparte

### 7.1 Ciclo de decisión ágil

1. **Propuesta como preguntas.** Quien propone presenta las decisiones como preguntas, cada una con su recomendación y el momento del viaje que sirve.
2. **Respuesta.** La persona responsable de Dialegu responde, orienta o comparte percepciones, en la conversación o en un comentario.
3. **Registro.** Lo decidido se anota en §8.2 con fecha y versión, y la pregunta sale de §8.1.
4. **Implementación.** Se aplica en el paquete o en el producto y se verifica: contraste, peso y recorrido.

Sin plazos de consulta ni aprobaciones formales. El registro deja la trazabilidad.

### 7.2 Dónde viven la norma y las reglas

- **Este documento define el núcleo visual, los temas y la gobernanza.** El [manual integral de experiencia e interfaz](MANUAL-EXPERIENCIA-INTERFAZ-DIALEGU.md) define cómo se recorren y se usan las interfaces. Los dos forman la norma común; los documentos de cada producto son anexos (§9).
- **La precedencia** es: necesidad y seguridad de la persona → propósito y recorrido → manual integral → este sistema → tema del producto → patrón local documentado.
- Mientras un cambio no se fusione, la versión vigente es la última aprobada en §8.2.
- **Las reglas se escriben donde viven**: junto al código, con causa, medida y lo probado y descartado.
- **El catálogo vivo** muestra el sistema funcionando y sirve para decidir viendo.

### 7.3 Cómo se comparte el código (D4 y D13)

Se evaluaron cuatro vías pensando en que funcione, sea fácil de usar y escale:

| Vía | Funciona | Uso diario | Escala | Veredicto |
|---|---|---|---|---|
| Copiar archivos con `.lock` y un script propio de verificación (la 0.2) | Sí | Hay que mantener el script y el CI en tres repositorios | Mal: cada producto repite la tubería | Descartada |
| Repositorio **privado** + paquete en GitHub Packages | Sí | Exige un token de lectura en cada CI y en cada equipo | Bien | Posible, con fricción |
| **Repositorio público `dialegu-diseno` + dependencia de Git con versión** | Sí | `npm install` y `npm update`, nada más | Bien: Dependabot propone las subidas, y el lockfile fija el commit y verifica la integridad | **Recomendada** |
| Monorepo con los tres productos | Sí | Cambia la forma de trabajar de tres equipos | — | Desproporcionada |

**Por qué público:** todo lo que contiene el paquete ya es público en producción, porque el CSS y las fuentes los descarga cualquier visitante. No hay secretos que proteger, y un repositorio público evita tokens en los tres CI (los tres repositorios de producto son privados y compilan con `npm ci` en GitHub Actions).

**Cómo se instala:**
```json
"@dialegu/diseno": "github:Vialgusi/dialegu-diseno#semver:^0.6.0"
```

Con esto:
- `npm` fija el commit exacto en `package-lock.json` y comprueba su integridad en cada instalación, sin scripts propios;
- los productos no editan el paquete: lo propio va en su tema;
- el paquete sigue la regla mayor, menor y parche y versiona la implementación técnica; este documento y el manual versionan sus decisiones de forma independiente e indican con qué versión del paquete son compatibles;
- el repositorio corre `scripts/verificar.py` en GitHub Actions en cada cambio y comprueba que la etiqueta coincida con la versión.

**Verificado:** `npm` guarda la dirección SSH en el lockfile, pero `npm ci` sigue funcionando sin clave SSH (probado con SSH desactivado), porque para un repositorio público de GitHub cae solo a HTTPS. No hace falta configuración extra en los CI.

### 7.4 Revisión de cada cambio visual

- [ ] ¿Qué momento del viaje sirve?
- [ ] ¿A qué familia de interfaz pertenece y cuál es su acción dominante?
- [ ] ¿Distingue contexto, objeto, acción y resultado?
- [ ] ¿La acción principal permanece disponible en el momento y dispositivo correctos?
- [ ] ¿Diseña carga, vacío, éxito, error, permiso, conexión y recuperación cuando aplican?
- [ ] ¿El marco, la cabecera y el pie corresponden a la tarea o interfieren con ella?
- [ ] ¿Usa tokens con prefijo y no colores crudos?
- [ ] ¿Cumple sus pares de contraste y de foco?
- [ ] En una superficie de diálogo, ¿usa mano y diálogo con la «a» escolar?
- [ ] ¿Carga solo los pesos que usa?
- [ ] ¿Tiene áreas de 44 px y movimiento reducible?
- [ ] ¿Fue probado en móvil con teclado, área segura, zoom y conexión inestable?
- [ ] ¿Cabe en el presupuesto de su archivo y de su ruta?
- [ ] ¿El copy pasa la lista de verificación?

---

## 8. Decisiones

### 8.1 Preguntas abiertas

| ID | Pregunta | Recomendación |
|---|---|---|
| **D16** | ¿La web completa toma sus fuentes del paquete en vez de Bunny? | Sí: evita que la mesa descargue Instrument Sans dos veces y deja un solo proveedor |
| **D15** | ¿Reemplazamos los símbolos que ninguna fuente cubre («＋» ancho, ①, ❶, ℹ, ⟳)? | Sí, por «+» común o íconos en SVG |
| **D1** | ¿Quién prepara el juego oficial de logos? | Un SVG maestro y cinco variantes |
| **D5** | ¿Qué neutro único usa la web? | `slate` |
| **D6** | ¿Renombramos la «tinta» de Sistematízame a «pizarra»? | Sí |
| **D7** | ¿La paleta de `ESTILOS-EDITORIALES` es solo de ilustración? | Sí |
| **D8** | ¿Adoptamos los dos tonos por pilar en la web? | Sí (§5.1) |
| **D10** | ¿Medimos la línea base de las rutas clave para fijar presupuestos? | Sí, antes de volverlos bloqueantes |
| **D11** | ¿Quién elige la muestra maestra de cartulina y la prueba de impresión? | El equipo de facilitación, con la imprenta habitual |

### 8.2 Registro de decisiones

| ID | Fecha | Decisión | Origen | Versión |
|---|---|---|---|---|
| R1 | 25-09-2026 | Toda decisión del sistema pasa por el viaje y la experiencia de la persona; la estética es valor agregado | Orientación de la persona responsable de Dialegu | 0.3 |
| R2 | 25-09-2026 | En Leer, la cocreación y todo ejercicio de construcción participativa: «a» escolar y sensación de escrito a mano, en la tradición de las tarjetas de Metaplan | Orientación de la persona responsable | 0.3 |
| R3 | 25-09-2026 | Gobernanza ágil: preguntas con recomendación, respuesta de la persona responsable, registro e implementación (§7.1). Resuelve D9 | Orientación de la persona responsable | 0.3 |
| R4 | 25-09-2026 | Se permiten elementos que diferencien a Sistematízame, Leer y la web dentro del núcleo común | Orientación de la persona responsable | 0.2 |
| R5 | 25-09-2026 | **Dialegu Escolar** es la fuente de diálogo en todas las superficies de diálogo (opción A). Resuelve D12 | Aprobado por la persona responsable | 0.4 |
| R6 | 25-09-2026 | **Repositorio público** `Vialgusi/dialegu-diseno`, instalado como dependencia de Git con versión. Publicado con la etiqueta v0.4.0. Resuelve D4 y D13 | Aprobado por la persona responsable | 0.4 |
| R7 | 25-09-2026 | **Cartulina de cuatro colores** (verde, amarilla, azul, roja) con su tinta. Resuelve D3 | Aprobado por la persona responsable | 0.4 |
| R8 | 25-09-2026 | **La mesa de Encuentros sale de Google Fonts** (etapa 1 de D2), con las fuentes del paquete 0.6.0 y Fraunces variable con tamaño óptico. Los PR #112 y #111 quedaron fusionados en `develop` | Aprobado por la persona responsable | 0.6 |
| R9 | 25-09-2026 | El sistema gobierna de forma integral usabilidad, recorridos, experiencia, contenido e interfaces —incluidos móvil, participación, estados y marco institucional— mediante el manual operativo relacionado. El pie completo se reserva para exploración y cierre públicos; se retira de tareas activas | Orientación de la persona responsable | 0.7 |
| R10 | 25-09-2026 | **Sistematízame sale de Google Fonts** (etapa 3 de D2, cierra D2) y **el paquete sirve las fuentes de cada tema** (resuelve D14): `fuentes-sistematiza.css` con Atkinson Hyperlegible, paquete 0.7.0. Núcleo y mesa entran en las capas de Tailwind (`base` y `components`) | Orientación de la persona responsable («optimicemos el sistema de diseño de Sistematiza») | 0.5 |
| R11 | 25-09-2026 | **El muro de aportes de Sistematízame usa el modo mesa**, con lo probado en la mesa de trabajo de Encuentros: notas de cartulina a mano, «Leer completo», búsqueda sin tildes, «Ordenar», actualización cada 30 s mientras está abierto, y proyección para la docente (de día o de noche; lo oculto nunca se proyecta). Los objetos `.muro` y `.nota` pasan al paquete 0.7.0 | Orientación de la persona responsable («fortalezcámoslo con lo desarrollado en las herramientas de encuentro») | 0.5 |
| R12 | 25-09-2026 | **Muro de aportes con preguntas** (resuelve D17): hasta tres preguntas por muro, cada una con su cartulina; el muro se filtra por pregunta y quitar una pregunta conserva sus notas. Configuración en `config_json` del bloque, sin esquema nuevo. Vialgusi/Sistematizame-Platform#19 | Aprobado según la recomendación | 0.6 |
| R13 | 25-09-2026 | **Retirar el propio aporte** (resuelve D18): queda oculto, la docente lo ve marcado sin su texto y solo su autora o autor lo republica. #19 | Aprobado según la recomendación | 0.6 |
| R14 | 25-09-2026 | **Autoría visible u oculta** (resuelve D19), visible por defecto: sin nombres, el grupo y la proyección leen sin firma; la docente los ve. #19 | Aprobado según la recomendación | 0.6 |
| R15 | 25-09-2026 | **Muro de presentación en modo mesa** (resuelve D20): hoja con franja de cartulina, foto como polaroid, proyección y mesa de noche. Vialgusi/Sistematizame-Platform#20 | Aprobado según la recomendación | 0.6 |
| R16 | 25-09-2026 | **Ruta y módulos que orientan**: un siguiente paso visible, módulo en curso destacado, orientación según el tipo de paso, muro en la columna del recorrido, contenido desde h2 sin saltos ni título repetido (#21). **Catálogo v2** de textos con estructura y forma corregidas, a aplicar por sincronización con aprobación editorial (#22) | Orientación de la persona responsable («la organización, estructura y jerarquía de los textos de los módulos genera fricciones») | 0.6 |
| R17 | 25-09-2026 | **Leer sale de Google Fonts** (etapa 2 de D2; aprobada antes que R10, se registra como R17 porque R9 ya estaba publicada) con el paquete 0.6.0: Fraunces variable fiel a Google y EB Garamond desde `fuentes-leer.css`. La CSP deja de autorizar a Google. Vialgusi/A-leer#18 | Aprobado por la persona responsable («sigue con Leer») | 0.5 |
| R18 | 29-09-2026 | **Una ficha por herramienta compartida, con tabla de paridad** (§6.6), en `dialegu-diseno/herramientas/`. Primera ficha: muro de presentación. Lo probado en un producto se trae a los otros desde la ficha | Orientación de la persona responsable («guardar la ficha de herramienta con su tabla de paridad») | 0.8 |

---

## 9. Qué pasa con los documentos actuales

| Documento | Nuevo papel |
|---|---|
| `Dialegu-Platform/docs/MANUAL-EXPERIENCIA-INTERFAZ-DIALEGU.md` | Norma operativa de experiencia e interfaz: recorridos, familias, contenido, estados, adaptación y criterios de aceptación |
| `Dialegu-Platform/docs/DIALEGU-FRONTEND-STYLE.md` | Anexo Web |
| `Dialegu-Platform/docs/DISENO-COPY-Y-SISTEMA-VISUAL.md` | Fuente de la voz (§4.7) |
| `Dialegu-Platform/docs/ADOPCION-ESTILO-MESA-DESDE-LECTOR.md` | Plan de adopción del modo mesa en Encuentros |
| `Lectura Dialegu/Plataforma/DESIGN-SYSTEM.md` | Anexo Leer: «el tema de Leer», no «la dirección visual de Dialegu» |
| `Lectura Dialegu/ESTILOS-EDITORIALES-LEER-DIALEGU.md` | Anexo de ilustración de Leer |
| `Lectura Dialegu/Plataforma/resources/css/{aportes,collection-reader}.css` | Origen del modo mesa, con sus reglas en comentarios |
| `Sistematizame-Platform/docs/diseno/paleta-sistematizame.md` | Anexo Sistematízame; declara la sobrescritura de `--dlg-font-interfaz` |
| `dialegu-diseno/` (paquete) | Implementación: `nucleo/`, `mesa/`, `fuentes/`, `catalogo/`, `scripts/verificar.py` |
| `dialegu-diseno/herramientas/` | Una ficha por herramienta compartida, con su tabla de paridad entre productos (§6.6) |

**Primer consumidor:** la proyección viva de Encuentros, incorporada inicialmente con el PR #108. Los PR #111 y #112, ya fusionados en `develop`, añadieron el paquete compartido (fuentes de diálogo, cartulinas con su tinta y foco del núcleo) y retiraron Google Fonts de la proyección y de la mesa.

---

## 10. Salir de Google Fonts: evaluación (D2)

**Estado actual:**
- **Leer:** sirve sus fuentes desde el propio dominio, con EB Garamond desde `fuentes-leer.css` (R17).
- **Sistematízame:** sirve sus fuentes desde el propio dominio, con Atkinson Hyperlegible desde `fuentes-sistematiza.css` (R10).
- **Mesa y proyección viva de Encuentros:** sirven sus fuentes desde el propio dominio mediante `@dialegu/diseno` 0.6.0.
- **La web** usa Bunny; migrarla al paquete queda como decisión D16.

| Criterio | Qué pasa con Google Fonts | Con las fuentes del paquete | Momento del viaje |
|---|---|---|---|
| **Privacidad** | Cada visita envía la IP, el navegador y la página de origen a Google. Trabajamos con familias, niñas y niños, docentes y organizaciones de memoria y víctimas (Ley 1581 de 2012 y transferencia internacional de datos) | Ningún dato sale del dominio del producto | Llegar con confianza |
| **Velocidad** | `@import` dentro del CSS encadena tres pasos: la hoja, luego la de Google, luego las fuentes. Son dos dominios más, cada uno con su DNS y su TLS. Desde 2020 los navegadores separan la caché por sitio, así que ya no hay ventaja por «tenerla en caché de otro sitio» | Mismo dominio, mismas conexiones y archivos con huella que se guardan en caché para siempre | Entender rápido |
| **Fiabilidad** | Depende de un tercero y de redes institucionales que a veces bloquean dominios externos, algo común en colegios y en conexiones rurales | Si carga la página, cargan sus letras | Aportar sin interrupciones |
| **Control** | Google actualiza las fuentes sin aviso; el recorte es genérico | Versión fija, recortes con lenguas indígenas y la «a» escolar | Leer lo propio |
| **Costo** | Ninguno directo | Unos 87 KB por superficie de diálogo desde el propio hosting, una sola vez por visitante | — |
| **Riesgo** | — | Hay que publicar también las fuentes en cada despliegue. **El 404 del CSS de Sistematízame muestra que la verificación posterior al despliegue debe incluir las fuentes** | — |

**Conclusión: es pertinente salir, y conviene hacerlo por etapas:**
1. **Mesa de Encuentros** — *hecho (R8, PR #112)*. Mismo aspecto, sin Google.
2. **Leer** — *hecho (R17, Vialgusi/A-leer#18)*. EB Garamond desde `fuentes-leer.css`; las fuentes viajan con su `public/build`, compilado en Linux por el CI.
3. **Sistematízame** — *hecho (R10)*. El 404 de su CSS ya no ocurre (verificado el 25-09-2026). Atkinson desde `fuentes-sistematiza.css`. `deploy/verify-build.php` comprueba cada archivo del manifest, fuentes incluidas.

En cada etapa, la verificación posterior al despliegue descarga por HTTP el CSS, el JS **y al menos una fuente** que enlaza la página, y comprueba su estado y su tipo de contenido.
