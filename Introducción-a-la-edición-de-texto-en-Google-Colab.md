# Introducción a la edición de texto en Google Colab

El texto en Google Colab se maneja en código _Markdown, Latex_ y _html_.

## Edicción de texto

Para escribir texto en negritas, se encierra el texto entre dobles asteriscos `**texto**`.

El siguiente código _Markdown_

```
**Este es un texto en negritas**
```

arroja:

**Este es un texto en negritas**

Para escribir texto en cursivas, se encierra el texto entre asteriscos `*texto*` o entre guiones bajos `_texto_`.

El siguiente código _Markdown_

```
*Este un texto en cursiva*
_Este un texto en cursiva_
```
arroja:

*Este un texto en cursiva*

_Este en un texto en cursiva_

Para crear un texto que combine fuentes cursivas y negritas, el texto se encierra en entre dobles asteriscos y entre guiones bajos (``**_texto_**``).

El siguiente código _Markdown_

```
**_Este un texto en negrita y cursiva_**
```
arroja:

**_Este un texto en negrita y cursiva_**

### Superíndice y subíndice

Para escribir texto en _superíndice y subíndice_ se usa código _html_. 

+ Para superíndice, se usa el siguiente código `<sup>texto<\sup>`
+ Para subíndice, se usa el siguiente código `<sub>texto<\sub>`

**Ejemplo**

La fórmula del agua se escribe con el siguiente código

```html
H<sub>2</sub>O
```
el cual arroja el siguiente resultado: H<sub>2</sub>O

**Otro ejemplo**

La fórmula del peróxido de hidrógeno se obtiene con el siguiente código html

```html
H<sub>2</sub>O<sub>2</sub>
```

el resultado es H<sub>2</sub>O<sub>2</sub>.

**Uno ejemplo más**

Para escribir X elevado a potencia 2, se usa el siguiente código html

```html
X<sup>2</sup>
```
el resultado es X<sup>2</sup>.

## Listas 

### Listas numeradas

Para crear listas númeradas se usan simplemente números. 

El siguiente código _Markdown_

```
1. Elemento 1
2. Elemento 2
3. Elemento 3
```

arroja la lista numerada:

1. Elemento 1
2. Elemento 2
3. Elemento 3

### Listas con viñetas

Para crear listas con viñetas se usa el símbolo de suma (+)

El siguiente código _Markdown_

```
+. Elemento 1
+. Elemento 2
+. Elemento 3
```
arroja la siguiente lista con viñetas:

+ Elemento 1
+ Elemento 2
+ Elemento 3

### Listas anidadas

Para crear listas anidadas se usa el símbolo de mayor que (>).

El siguiente código _Markdown_

```
+ Elemento 1
> + Elemento 1.1
>> + Elemento 1.1.1
>> + Elemento 1.1.2
>> + Elemento 1.1.3
> + Elemento 1.2
> + Elemento 1.3
+ Elemento 2
> + Elemento 2.1
> + Elemento 2.2
> + Elemento 2.3
+ Elemento 3
```

arroja la siguiente lista anidada:


+ Elemento 1
> + Elemento 1.1
>> + Elemento 1.1.1
>> + Elemento 1.1.2
>> + Elemento 1.1.3
> + Elemento 1.2
> + Elemento 1.3
+ Elemento 2
> + Elemento 2.1
> + Elemento 2.2
> + Elemento 2.3
+ Elemento 3

## Creación de listas usando código html

### Listas ordenadas personalizadas 

Se usa el siguiente código hmtl

```html
<ol type="Opcion">
  <li>Elemento 1</li>
  <li>Elemento 2</li>
  <li>Elemento 3</li>
  <li>Elemento 4</li>
  <li>Elemento 5</li>
</ol>
```
Donde *type = opción* puede ser:
+ type = "1", para listas decimales
+ type = "a", para listas alfabéticas en minúsculas
+ type = "A", para listas alfabéticas en mayúsculas
+ type = "i", para listas en romanos minúsculas
+ type = "I", para listas en romanos mayúsculas.

**Ejemplo**

El siguiente código muestra una lista con números.

```html
<ol type="1">
  <li>Julio</li>
  <li>Carmen</li>
  <li>Ignacio</li>
  <li>Elena</li>
  <li>America</li>
</ol>
```
<ol type="1">
  <li>Julio</li>
  <li>Carmen</li>
  <li>Ignacio</li>
  <li>Elena</li>
  <li>America</li>
</ol>

El siguiente código muestra una lista con letras mayúsculas.
```html
<ol type="A">
  <li>Julio</li>
  <li>Carmen</li>
  <li>Ignacio</li>
  <li>Elena</li>
</ol>
```
<ol type="A">
  <li>Julio</li>
  <li>Carmen</li>
  <li>Ignacio</li>
  <li>Elena</li>
</ol>

### Lista de definiciones

Se usa el siguiente código hmtl:

```html
<dl>
  <dt>Palabra 1</dt>
  <dd>Definición de Palabra 1</dd>
  <dt>Palabra 2</dt>
  <dd>Definición de Palabra 2</dd>
  <dt>Palabra 3</dt>
  <dd>Definición de Palabra 3</dd>
  <dt>Palabra 4</dt>
  <dd>Definición de Palabra 4</dd>
</dl>
```

**Ejemplo**

El siguiente código muestra una lista de definiciónes

```html
<dl>
  <dt>Pizpireta</dt>
  <dd>Dicho de una mujer: Viva, pronta y aguda.</dd>
  <dt>Polular</dt>
  <dd>Dicho de las personas, animales o cosas: Abundar y bullir en un lugar.</dd>
  <dt>Concupiscencia</dt>
  <dd>En la moral católica, deseo de bienes terrenos y, en especial, apetito desordenado de placeres deshonestos.</dd>
</dl>
```

El resultado es

<dl>
  <dt>Pizpireta</dt>
  <dd>Dicho de una mujer: Viva, pronta y aguda.</dd>
  <dt>Polular</dt>
  <dd>Dicho de las personas, animales o cosas: Abundar y bullir en un lugar.</dd>
  <dt>Concupiscencia</dt>
  <dd>En la moral católica, deseo de bienes terrenos y, en especial, apetito desordenado de placeres deshonestos.</dd>
</dl>

## Edición de ecuaciones 

Para editar ecuaciones se usa código _Latex_. Existen dos formas en las cuales se pueden presentar las ecuaciones en Google colab, a saber:

+ Modo linea: 
> Para usar modo linea, el código _Latex_ se encierra entre signos de pesos `$fórmula$`.
+ Modo presentación: 
> Para usar modo presentación, el código _Latex_ se encierra entre dos signos de pesos `$$fórmula $$`.

**Ejemplo**:

La ecuación más famosa de Albert Einstein es `$E = mc^2$` <a href="https://www.codecogs.com/eqnedit.php?latex=E&space;=&space;mc^2" target="_blank"><img src="https://latex.codecogs.com/gif.latex?E&space;=&space;mc^2" title="E = mc^2" /></a>, la ecuación de la relatividad.

La fórmula general para resolver ecuaciones del tipo `$aX^2+bX + c$` <a href="https://www.codecogs.com/eqnedit.php?latex=aX^2&plus;bX&space;&plus;&space;c" target="_blank"><img src="https://latex.codecogs.com/gif.latex?aX^2&plus;bX&space;&plus;&space;c" title="aX^2+bX + c" /></a> 
es:

`$$x = \dfrac{-b\pm\sqrt{b^2-4ac}}{2a}$$`
<a href="https://www.codecogs.com/eqnedit.php?latex=x&space;=&space;\dfrac{-b\pm\sqrt{b^2-4ac}}{2a}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?x&space;=&space;\dfrac{-b\pm\sqrt{b^2-4ac}}{2a}" title="x = \dfrac{-b\pm\sqrt{b^2-4ac}}{2a}" /></a>

Consulte [Overleaf](https://es.overleaf.com/learn/latex/Mathematical_expressions) para mayores detalles de cómo editar expresiones matemáticas.

### Edición de ecuaciones químicas

Para escribir ecuaciones químicas se usa estilo de fuente _mathrm_ dentro código _Latex_.

**Ejemplo**

El siguiente código _Latex_

```latex
$$\mathrm{H_2O\rightleftarrows H_2 + \frac{1}{2}O_2}$$
$$\mathrm{CH_4 + 2\,O_2\rightarrow CO_2 + 2\,H_2O}$$
```
muestra las reacciones químicas

$$\mathrm{H_2O\rightleftarrows H_2 + \frac{1}{2}O_2}$$
$$\mathrm{CH_4 + 2\,O_2\rightarrow CO_2 + 2\,H_2O}$$

<a href="https://www.codecogs.com/eqnedit.php?latex=\mathrm{H_2O\rightleftarrows&space;H_2&space;&plus;&space;\frac{1}{2}O_2}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\mathrm{H_2O\rightleftarrows&space;H_2&space;&plus;&space;\frac{1}{2}O_2}" title="\mathrm{H_2O\rightleftarrows H_2 + \frac{1}{2}O_2}" /></a>

<a href="https://www.codecogs.com/eqnedit.php?latex=\mathrm{CH_4&space;&plus;&space;2\,O_2\rightarrow&space;CO_2&space;&plus;&space;2\,H_2O}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\mathrm{CH_4&space;&plus;&space;2\,O_2\rightarrow&space;CO_2&space;&plus;&space;2\,H_2O}" title="\mathrm{CH_4 + 2\,O_2\rightarrow CO_2 + 2\,H_2O}" /></a>


También funciona en modo linea, por ejemplo, la fórmula del agua es $\mathrm{H_2O}$.

## Edición de tablas

Para crear tablas, los campos (celdas) y cabeceras se separan con una barra vertical |.

El siguiente código _Markdown_

```
Cabecera 1 | Cabecera 2
---        | ---
Celda 1,1  | Celda 1,2
Celda 2,1  | Celda 2,2
```

muestra la siguiente tabla:

Cabecera 1 | Cabecera 2
---        | ---
Celda 1,1  | Celda 1,2
Celda 2,1  | Celda 2,2

### Alineación de texto en tablas

La alineación de texto en cada columna se hace mediante la adición de dos puntos a las líneas de separación.
+ Dos puntos a la izquierda de la línea punteada (`:---`) hará que la columna esté alineada a la izquierda.
+ Dos puntos a la derecha de la línea punteada (`---:`) hará que la columna esté alineada a la derecha.
+ Dos puntos en ambos lados de la línea punteada (`:---:`) significa que la columna se alinea al centro.

El siguiente código _Markdown_

```
Cabecera 1                     | Cabecera 2      | Cabecera 3
:---                           | :---:           | ---:
Texto alineado a la izquierda  | Texto centrado  | Texto alinaeado a la derecha
Celda 2,1                      | Celda 2,2       | Celda 2,3
Celda 3,1                      | Celda 3,2       | Celda 3,3
```

muestra la siguiente tabla:

Cabecera 1                     | Cabecera 2      | Cabecera 3
:---                           | :---:           | ---:
Texto alineado a la izquierda  | Texto centrado  | Texto alinaeado a la derecha
Celda 2,1                      | Celda 2,2       | Celda 2,3
Celda 3,1                      | Celda 3,2       | Celda 3,3

### Fórmulas matemáticas y químicas en tablas

Para escribir fórmulas matemáticas y químicas dentro de tablas, se usa el modo en linea para representar ecuaciones en _Latex_.

El siguiente código _Markdown_

```
Fórmula química | Fórmula matemática
---             | ---
$\mathrm{H_2O}$   |$E = mc^2$
```

muestra la siguiente tabla con fórmulas químicas y matemáticas:

Fórmula química | Fórmula matemática
---             | ---
$\mathrm{H_2O}$ | $E = mc^2$  

### Tablas usando código html

#### Tablas por filas

Se usa el siguiente código html
 
 ```html
 <table class="egt">
  <tr><td>Fila 1</td><td>Elemento 1 Fila 1</td><td>Elemento 2 Fila 1</td><td>Elemento 3 Fila 1</td></tr>
  <tr><td>Fila 2</td><td>Elemento 1 Fila 2</td><td>Elemento 2 Fila 2</td><td>Elemento 3 Fila 2</td></tr>
</table>
 ```

 El resultado del código anterior es:

 <table class="egt">
  <tr><td>Fila 1</td><td>Elemento 1 Fila 1</td><td>Elemento 2 Fila 1</td><td>Elemento 3 Fila 1</td></tr>
  <tr><td>Fila 2</td><td>Elemento 1 Fila 2</td><td>Elemento 2 Fila 2</td><td>Elemento 3 Fila 2</td></tr>
</table>

**Ejemplo**


```html
<table class="egt">
  <tr><td>Tiempo $t(s)$</td> <td>$15$</td><td>20</td><td>22</td></tr>
  <tr><td>Velocidad $v(m/s)$</td><td>365</td><td>520</td><td>600</td></tr>
</table>
```

<table class="egt">
  <tr><td>Tiempo $t(s)$</td> <td>$15$</td><td>20</td><td>22</td></tr>
  <tr><td>Velocidad $v(m/s)$</td><td>365</td><td>520</td><td>600</td></tr>
</table>

#### Tablas encabezado

Para generar tablas con encabezado, se usa el siguiente código:

```html
<table>
  <tr>
    <th>Cabecera 1</th>
    <th>Cabecera 2</th>
    <th>Cabecera 3</th>
  </tr>
  <tr>
    <td>Fila 1 Columna 1</td>
    <td>Fila 1 Columna 2</td>
    <td>Fila 1 Columna 3</td>
  </tr>
</table>
```
el cual arrroja la tabla que se muestra a continuación

<table>
  <tr>
    <th>Cabecera 1</th>
    <th>Cabecera 2</th>
    <th>Cabecera 3</th>
  </tr>
  <tr>
    <td>Fila 1 Columna 1</td>
    <td>Fila 1 Columna 2</td>
    <td>Fila 1 Columna 3</td>
  </tr>
</table>

#### Tablas con título
Para generar tablas con título, se usa el siguiente código:

```html
<table class="egt">
  <caption>Título de la tabla</caption>
  <tr><th scope="col">Cabecera 1</th><th>Cabecera 2</th><th>Cabecera 3</th><th>Cabecera 4</th></tr>
  <tr><th>Celda 1,1</th><td>Celda 1,2</td><td>Celda 1,3</td><td>Celda 1,4</td></tr>
  <tr><th>Celda 2,1</th><td>Celda 2,2</td><td>Celda 2,3</td><td>Celda 2,4</td></tr>
</table>
```
el cual arrroja la tabla que se muestra a continuación

<table class="egt">
  <caption>Título de la tabla</caption>
  <tr><th scope="col">Cabecera 1</th><th>Cabecera 2</th><th>Cabecera 3</th><th>Cabecera 4</th></tr>
  <tr><th>Celda 1,1</th><td>Celda 1,2</td><td>Celda 1,3</td><td>Celda 1,4</td></tr>
  <tr><th>Celda 2,1</th><td>Celda 2,2</td><td>Celda 2,3</td><td>Celda 2,4</td></tr>
</table>

## Inserción de imágenes

### Desde _Google drive_

Se usan los siguientes pasos:

**Paso 1**: Dirigirse a la carpeta en _Google drive_ donde se desea subir la imágen.

**Paso 2**: Subir al _Google drive_ la imágen que se desea insertar.

**Paso 3**: Seleccionar la imágen con el botón derecho del mouse. Se abrirá un menú.

**Paso 4**: Seleccionar la opción _Obtener vínculo_.

**Paso 5**: Cambiar la opción de _Restringido_ a _Cualquier personal que tenga el vínculo_.

**Paso 6**:  Dar clic a _Copiar vínculo_.

**Paso 7**: Pegar el vínculo en un editor de texto. El vículo tendrá una forma similar al siguiente ejemplo

`https://drive.google.com/file/d/1YCaUgY5ziIR_P7DGoXwx-_Epqfdk--QY/view?usp=sharing`

**Paso 8**: Del vínculo pegado, seleccionar y copiar el texto entre `https://drive.google.com/file/d/` hasta `/view?usp=sharing`

**Paso 9**: Se obtendrá un _código_ como el siguiente `1YCaUgY5ziIR_P7DGoXwx-_Epqfdk--QY`

**Paso 10**: El código obtenido en el paso anterior se reemplaza por la palabra código en 

```html
<img src="https://drive.google.com/uc?id=código&export=download" width="70%">
```
Quedando de la forma siguiente

```html
<img src="https://drive.google.com/uc?id=1YCaUgY5ziIR_P7DGoXwx-_Epqfdk--QY&export=download" width="40%">
```
El resultado obtenido es el siguiente:

<img src="https://drive.google.com/uc?id=1YCaUgY5ziIR_P7DGoXwx-_Epqfdk--QY&export=download" width="40%">

**Paso 11**: Para cambiar el tamaño de la imagen, hay que modificar el valor de `width = "valor"` al que usted desee.

### Desde la web

Se usan los siguientes pasos:

**Paso 1**: Buscar la imágen en la web.

**Paso 2**: Selecionar con el botón derecho del mouse la imagen deseada. se abrirá un menú.

**Paso 3**: Seleccionar _Copiar dirección de imagen_. 

**Paso 4**: Reemplazar en el siguiete código _html_ la palabra vínculo con dirección obtenida en el **Paso 3**. La dirección cotiene un código muy extenso. ¡No se preocupe!

```html
![](vínculo)
```

**Ejemplo**

![](data:image/jpeg;base64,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)