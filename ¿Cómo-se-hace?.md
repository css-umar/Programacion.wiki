# Notas al pie en html
Aquí un ejemplo de nota al pie <a id="footnote-1-ref" href="#footnote-1">[1]</a>.

Otro ejemplo más <a id="footnote-2-ref" href="#footnote-2">[2]</a>.

# Listas ordenadas personalizadas

type = 1(listas decimales), a(listas alfabéticas en minúsculas), A(listas alfabéticas en mayúsculas), i(listas romanos minúsculas), I (listas romanos mayúsculas)


<ol type="I">
  <li>Julio</li>
  <li>Carmen</li>
  <li>Ignacio</li>
  <li>Elena</li>
</ol>

## Listas en orden inverso

<ol reversed>
  <li>Julio</li>
  <li>Carmen</li>
  <li>Ignacio</li>
  <li>Elena</li>
</ol>

## Listas desordenadas

<ul reversed>
  <li>Julio</li>
  <li>Carmen</li>
  <li>Ignacio</li>
  <li>Elena</li>
</ul>

## Listas de definiciones

<dl>
  <dt>Pizpireta</dt>
  <dd>Dicho de una mujer: Viva, pronta y aguda.</dd>
  <dt>Polular</dt>
  <dd>Dicho de las personas, animales o cosas: Abundar y bullir en un lugar.</dd>
  <dt>Concupiscencia</dt>
  <dd>En la moral católica, deseo de bienes terrenos y, en especial, apetito desordenado de placeres deshonestos.</dd>
</dl>



# Mostrar imagen desde github

<img src="https://raw.githubusercontent.com/css-umar/M-todos-Num-ricos/master/Ejercicio1.PNG" width="40%">

# Mostrar imagen desde Google drive

<img src="https://drive.google.com/uc?id=1Fx9rfFpzdvQETVfYFRIjk_xEYjSDq_2v&export=download" width="70%">

# Escribir reacciones químicas

$$\mathrm{H_2O\rightleftarrows H_2 + \frac{1}{2}O_2}$$

$$\mathrm{CH_4 + 2\,O_2\rightarrow CO_2 + 2\,H_2O}$$

# Tablas en html

<table class="egt">
  <tr><td>Tiempo $t(s)$</td> <td>$15$</td><td>20</td><td>22</td></tr>
  <tr><td>Velocidad $v(m/s)$</td><td>365</td><td>520</td><td>600</td></tr>
</table>

## Con encabezado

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

### Ejemplo

<table class="egt">
  <tr><th>Hoy</th><th>Mañana</th><th>Domingo</th></tr>
  <tr><td>Soleado</td><td>Mayormente soleado</td><td>Parcialmente nublado</td></tr>
  <tr><td>19°C</td><td>17°C</td><td>12°C</td></tr>
  <tr><td>E 13 km/h</td><td>E 11 km/h</td><td>S 16 km/h</td></tr>
</table>

## Con titulo

<table class="egt">
  <caption>Consumo de combustible de los autos a lo largo de las pruebas de manejo</caption>
  <tr><th scope="col">Car</th><th>Enero</th><th>Febrero</th><th>Marzo</th></tr>
  <tr><th>Chevrolet Camaro</th><td>1254 lts</td><td>1582 lts</td><td>685 lts</td></tr>
  <tr><th>Lamborghini Aventator</th><td>1854 lts</td><td>1978 lts</td><td>1502 lts</td></tr>
</table>



## Superíndice y subíndice en html

x<sup>2</sup>

H<sub>2</sub>O


## Sección de notas al pie en html
<p id="footnote-1">
   1. Nota al pie. <a href="#footnote-1-ref">&#8617;</a> 
</p>
<p id="footnote-2">
   2. Otra nota al pie. <a href="#footnote-2-ref">&#8617;</a>
</p>


```python

```
