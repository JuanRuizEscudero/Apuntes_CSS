## 0. Fundamentos HTML para CSS

Antes de estilizar, debemos entender qué estamos estilizando. [cite_start]HTML no programa, solo **estructura**[cite: 453].

### Elementos de Bloque vs. Elementos de Línea

1.  **Elementos de Bloque (Block Elements):**
    * Ocupan **todo el ancho** disponible.
    * Siempre empiezan en una **línea nueva** (generan un salto de línea).
    * *Ejemplos:* `<div>`, `<h1>`...`<h6>`, `<p>`, `<blockquote>`.
2.  **Elementos de Línea (Inline Elements):**
    * Solo ocupan el ancho necesario para su contenido.
    * Se muestran en la misma línea, uno al lado del otro.
    * **Ojo:** Propiedades como `width`, `height`, `margin-top` o `margin-bottom` a veces no funcionan como esperas en estos elementos.
    * *Ejemplos:* `<span>`, `<a>`, `<strong>`, `<img>`.

> **Nota sobre `<span>` vs `<div>`:**
> * Un `<div>` es una caja genérica de bloque (para dividir secciones).
> * Un `<span>` es una caja genérica de línea (para dar estilo a una palabra dentro de un párrafo sin romper el flujo) [cite: 515-516].
## 1. Contexto Histórico y Evolución

### ¿Por qué nació CSS?
Para entender CSS, primero debemos entender las limitaciones originales de la web. [cite_start]En sus inicios, **HTML era muy sencillo y fácil de aprender**[cite: 2]. Su única función era estructurar información textual; no tenía capacidad para gestionar recursos gráficos ni diseños complejos[cite: 2].

Sin embargo, a medida que la web crecía, surgió una necesidad imperiosa: los desarrolladores querían sitios más atractivos[cite: 3].

**El problema:** Para lograr efectos visuales, se empezaron a incluir nuevas etiquetas HTML destinadas exclusivamente a la estética[cite: 4]. [cite_start]Esto provocó una mezcla entre la estructura y la presentación del documento[cite: 7].
**La solución:** Para evitar que HTML cargara con la responsabilidad estética, se idearon las hojas de estilo y el lenguaje **CSS (Cascading Style Sheets)**[cite: 5].

### La filosofía de la separación
Hoy en día, la regla de oro es la separación de responsabilidades:

**HTML:** Estructura el documento e indica la función de cada elemento (un vínculo, un título...)[cite: 6].
**CSS:** Da instrucciones al navegador sobre cómo mostrar un elemento (estilo, espaciado, posición...)[cite: 6].

**Nota:** CSS no es un lenguaje de programación (como JavaScript) ni un lenguaje de etiquetas (como HTML)[cite: 8].

### Cronología de versiones (Timeline)
Lo que hoy usamos es el fruto de décadas de estandarización por parte del W3C:

**1994:** Håkon Wium Lie propone *Cascading HTML Style Sheets (CHSS)*[cite: 10].
**1996:** Se publica **CSS Level 1** como estándar[cite: 11].
**1998:** Se publica **CSS Level 2**[cite: 12].
**2008:** Se lanza la revisión **CSS 2.1**[cite: 12].
**Actualidad (CSS3):** Hoy trabajamos con **CSS3**. [cite_start]Está dividido en módulos independientes (colores, selectores, etc.), algunos ya son estándares y otros siguen en desarrollo[cite: 13].

---

## 2. Ventajas y Desafíos del uso de CSS

Implementar CSS transformó la web por varias razones clave[cite: 20]:

### Las grandes ventajas
**Mantenibilidad:** Permite mantener el código más fácilmente[cite: 22].
**Potencia visual:** A nivel de diseño, CSS es más potente que las etiquetas de diseño de HTML[cite: 23].
**Simplicidad:** Es un lenguaje sencillo[cite: 24].
**Adaptabilidad:** Se pueden definir diferentes hojas de estilo para un solo documento (por ejemplo, una para pantalla y otra para imprimir)[cite: 25].
**Reutilización:** Se pueden reutilizar desde diferentes documentos HTML[cite: 26].

### El gran inconveniente
No todo es perfecto. [cite_start]El principal problema es que **no todos los navegadores se comportan de la misma forma** ante una hoja de estilo, ya que algunos no cumplen los estándares establecidos[cite: 27]. [cite_start]Esto obliga al programador a crear diferentes hojas de estilo o soluciones específicas[cite: 28].

---

## 3. Arquitectura y Ubicación

Existen tres formas de asociar estilos a los elementos HTML[cite: 30]:

### 1. Estilo "Inline" (En línea)
Se añaden las propiedades CSS directamente en el elemento usando el atributo `style`[cite: 32, 36].
* **Ejemplo:**
html
    <p style="text-align:center; color:red">Párrafo rojo</p>


### 2. Estilo "Interno" (En cabecera)
Se colocan las propiedades dentro del elemento `<style>`, que a su vez va dentro del `<head>` del documento[cite: 33, 40].
* **Ejemplo:**
    ```html
    <head>
        <style>
            p { text-align:center; color:red; }
        </style>
    </head>
    ```
    [cite: 44, 46, 54]

### 3. Estilo "Externo" (La forma profesional)
Se colocan las propiedades en un documento externo con extensión `.css`. [cite_start]Se enlaza desde el HTML con la etiqueta `<link>` dentro del `<head>`[cite: 34, 61].
* **Sintaxis:**
    ```html
    <link rel="stylesheet" href="estils.css" type="text/css" />
    ```


---

## 4. La Cascada y la Prioridad (Especificidad)

CSS significa *Cascading Style Sheets*. [cite_start]La prioridad determina qué estilo gana cuando hay reglas contradictorias[cite: 65].

### ¿Quién manda aquí? (Orden de Prioridad)
**Estilo Externo:** Se comprueba primero[cite: 66].
**Estilo Interno:** Si existe en el HEAD, tiene prioridad sobre la hoja externa en caso de contradicción[cite: 68, 69].
**Estilo Inline:** Tiene prioridad sobre los anteriores si hay contradicción[cite: 70].

**Regla general de posición:** Si hay declaraciones en el mismo ámbito que no son contradictorias, tienen más prioridad las situadas **más abajo** en el documento[cite: 71].

### El sistema de puntos: La Especificidad
Se calcula un sistema de puntuación para decidir el ganador[cite: 73]:

| Selector | Puntos | Ejemplo |
| :--- | :--- | :--- |
| **Inline** | 1000 | `style="..."` |
| **ID** | 100 | `#header` |
| **Clase / Atributo / Pseudo-clase** | 10 | `.menu`, `[type="text"]`, `:hover` |
| **Elemento / Pseudo-elemento** | 1 | `h1`, `::before` |
| **Universal** | 0 | `*` |

**Ejemplo de cálculo:**
* `h1` = 1 punto.
* `.box h1` = 11 puntos (10+1).
`#main h1` = 101 puntos (100+1) -> **Ganador**[cite: 73].

### La "Bomba Nuclear": `!important`
[cite_start]Una regla con `!important` sobrescribe cualquier otra regla, independientemente de la especificidad[cite: 73, 95].
* **Ejemplo:** `h1 { color: red !important; }`[cite: 85].

---

## 5. Sintaxis Básica: Anatomía de una Regla
Una hoja de estilos es un conjunto de reglas[cite: 98]. Cada regla tiene:

**Selector:** Define a qué elemento(s) aplicamos la regla[cite: 99, 101].
**Declaración:** Formada por una **propiedad** y su **valor**[cite: 100].

```css
/* Selector */
p {
    /* Propiedad: Valor; */
    font-size: 10pt;
    background-color: gray;
}

6. Maestría en Selectores
Selectores Básicos

Selector de Elemento: Selecciona por nombre de etiqueta (ej. p, h1).

Selector de ID (#): Corresponde a elementos con un atributo id específico. El ID debe ser único.

Ejemplo: #example { ... }.

Selector de Clase (.): Corresponde a elementos con un atributo class específico. Se pueden reutilizar.

Ejemplo: .example { ... }.

Selectores de Atributos
Seleccionan elementos en función de sus atributos.


img[alt]: Elementos img con atributo alt.


img[src="alert.gif"]: Especificando el valor exacto.

Selectores de Jerarquía
Hijos Directos (>): Selecciona hijos directos de un elemento.

Ejemplo: div > em (no afecta a nietos).

Nota: :nth-child(orden) selecciona un hijo específico por su número.

Descendientes (Espacio): Selecciona elementos en cualquier punto de la jerarquía (hijos, nietos...).

Ejemplo: div em.


Hermanos Adyacentes (+): Elemento que aparece directamente después de otro al mismo nivel.

Ejemplo: h1 + h2.

Pseudoclases (Estados)
Definen estilos para los estados de los elementos.


:link: Enlace normal (no visitado).


:visited: Enlace visitado.


:focus: Elemento con el foco (ej. cursor dentro).


:hover: Ratón sobre el elemento.

7. El Modelo de Caja (Box Model)
Todos los elementos HTML se pueden considerar como cajas. Se compone de las siguientes partes (de dentro hacia fuera) :

Content (Contenido).

Padding (Relleno).

Border (Borde).

Margin (Margen).

Margen (margin)
Es el área transparente que rodea la caja y la separa de elementos contiguos.

Propiedades: margin-top, margin-right, margin-bottom, margin-left .

Valores: píxeles (2px), em, rem, porcentaje (%), auto .


Nota: En elementos de línea (<span>), los márgenes verticales son ignorados.

Atajos (Shorthand)
Para padding y margin, el orden de valores sigue las agujas del reloj:


4 valores: Arriba, Derecha, Abajo, Izquierda.


3 valores: Arriba, Derecha/Izquierda, Abajo.


2 valores: Arriba/Abajo, Derecha/Izquierda.


1 valor: Todos los lados iguales.

### Recorte de Texto (`text-overflow`)
A veces usamos `overflow: hidden` pero el corte del texto queda brusco. Para hacerlo más elegante usamos `text-overflow`:

* `clip`: (Por defecto) Corta el texto tal cual.
* `ellipsis`: Corta el texto y añade automáticamente **tres puntos suspensivos (...)** al final para indicar que hay más contenido.

**Ejemplo típico para tarjetas de noticias:**
```css
.tarjeta-texto {
    white-space: nowrap;      /* Obliga al texto a estar en una sola línea */
    overflow: hidden;         /* Oculta lo que sobra */
    text-overflow: ellipsis;  /* Añade los "..." */
}

8. Posicionamiento y Visualización
Display
Determina cómo se comporta el elemento.


block: Ocupa todo el ancho y rompe la línea.

inline: Ocupa solo su contenido.

Box-sizing
content-box (default): Ancho = width + padding + border. Problema: desajusta diseños.

border-box: Ancho = width (incluye padding y border). Solución recomendada.

Desbordamiento (Overflow)
Controla qué pasa si el contenido no cabe en la caja.


visible: Se ve todo (se sale de la caja).


hidden: Se corta y oculta el sobrante.


scroll: Pone barras de desplazamiento siempre.


auto: Pone barras solo si hace falta.

# Diseño Responsive (Fundamentos)

Aunque el capítulo específico de Diseño Responsive apenas se introduce en el documento, los conceptos clave para lograr que una web se adapte a diferentes dispositivos están dispersos en las secciones de sintaxis y composición. Aquí tienes los pilares fundamentales encontrados en el texto.

## 1. El Viewport
Para que una web sea responsive, el navegador necesita instrucciones sobre cómo escalar el contenido en dispositivos móviles. Esto se hace mediante la etiqueta `<meta>` en la cabecera del HTML.

* **Código esencial:**
    ```html
    <meta name="viewport" content="width=device-width, initial-scale=1">
    ```
    Esta etiqueta se encuentra en la estructura básica del documento HTML. Sin ella, los móviles renderizarían la web como si fueran una pantalla de escritorio alejada (zoom out).

## 2. Unidades de Medida Flexibles
El uso de unidades fijas (píxeles) suele romper el diseño en pantallas pequeñas. El documento destaca el uso de unidades relativas en la sección de márgenes:

* **Porcentajes (`%`):** El tamaño es proporcional al elemento padre. Fundamental para columnas fluidas.
* **`em`:** Relativo al tamaño de fuente (`font-size`) del elemento actual.
* **`rem`:** Relativo al tamaño de fuente del elemento raíz (`<html>`). Esto asegura una escala consistente en toda la web.
* **`auto`:** Permite al navegador calcular el espacio automáticamente.

## 3. Control del Modelo de Caja (`box-sizing`)
Uno de los mayores problemas en el diseño responsive es que, por defecto, el `padding` y el `border` aumentan el ancho total de una caja, lo que puede causar que los elementos se salgan de la pantalla en móviles.

* **El problema (`content-box`):** El ancho se calcula sumando `width + padding + border`.
* **La solución (`border-box`):** Hace que el padding y el borde se incluyan *dentro* del ancho definido.
* **Buena práctica:** Es común usar `box-sizing: border-box` y `body { margin: 0 }` para simplificar el maquetado y asegurar que el contenido se ajuste correctamente a todo el "viewport" (la ventana visible del dispositivo).

## 4. Tipos de Medios (Media Types)
El diseño responsive no es solo ajustar tamaños, sino adaptarse al contexto. CSS permite definir hojas de estilo diferentes según el dispositivo.

## 9. Flexbox (`display: flex`)

El sistema de posicionamiento antiguo (floats, inline-block) era tosco. [cite_start]Para solucionar la maquetación moderna nació **Flexbox** [cite: 1068-1069]. Es un sistema unidimensional (fila o columna) donde los elementos se "flexibilizan" para llenar el espacio.

### Conceptos Clave
Para usar Flexbox, necesitas distinguir dos roles:
1.  **Contenedor (Padre):** Es el elemento que tiene `display: flex`.
2.  **Items (Hijos):** Son los elementos directos dentro del contenedor.

### Los dos Ejes
Flexbox no trabaja con "izquierda/derecha", sino con ejes [cite: 1078-1081]:
* **Eje Principal (Main Axis):** Por defecto es horizontal (fila). Define la dirección del flujo.
* **Eje Secundario (Cross Axis):** Es perpendicular al principal (por defecto vertical).

### Propiedades del PADRE (Contenedor)

1.  **`flex-direction`:** Decide la dirección del eje principal [cite: 1090-1094].
    * `row` (defecto): Fila horizontal.
    * `column`: Columna vertical.
    * `row-reverse` / `column-reverse`: Lo mismo pero invertido.
2.  **`justify-content`:** Alineación en el **Eje Principal** (horizontal por defecto) [cite: 1086, 1104-1108].
    * `flex-start`: Al inicio.
    * `center`: Al centro.
    * `flex-end`: Al final.
    * `space-between`: Pega el primero al inicio, el último al final, y reparte el espacio sobrante en medio.
    * `space-around`: Reparte el espacio alrededor de todos los items (incluyendo los extremos).
3.  **`align-items`:** Alineación en el **Eje Secundario** (vertical por defecto) [cite: 1114-1121].
    * `stretch` (defecto): Estira los hijos para que ocupen todo el alto del padre.
    * `center`: Los centra verticalmente.
    * `flex-start` / `flex-end`: Arriba o abajo.
4.  **`flex-wrap`:** Controla si los hijos deben saltar de línea si no caben [cite: 1095-1097].
    * `nowrap`: Intenta meterlos todos en una línea aunque se encojan.
    * `wrap`: Si no caben, saltan a la línea siguiente.

### Propiedades de los HIJOS (Items)

**`flex-grow`:** Un número que dicta cuánto debe crecer un item respecto a los demás si sobra espacio. [cite_start]`0` (no crece), `1` (crece) [cite: 1101-1102].
**`flex-shrink`:** Dicta cuánto debe encogerse si falta espacio.
**`align-self`:** Permite a un hijo concreto romper la regla `align-items` del padre y alinearse diferente[cite: 1130].
