![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/S07/Portada/Portada.png)

# Sesión 7: HTML (Parte 2)

* **Tiempo**: 2h (50 + 50min)
* **Fecha**: Martes, 15-Abril-2021 
* **Objetivos de la sesión**:
  * TODO

## Contenido

* [Introducción](#introducci%C3%B3n)  
* [Elementos de interfaz con el usuario](#elementos-de-interfaz-con-el-usuario)  
  * [Botones](#botones)  
    * [Botones normales](#botones-normales)  
    * [Botones de verificación ✅️](#botones-de-verificaci%C3%B3n-%EF%B8%8F)  
    * [Botones de radio](#botones-de-radio)  
    * [Ejemplo 1: Probando los tipos de botones](#ejemplo-1-probando-los-tipos-de-botones)  
  * [Entradas de texto](#entradas-de-texto)  
    * [Texto normal](#texto-normal)  
    * [Texto oculto (passwords)](#texto-oculto-passwords)  
    * [Ejemplo 2: Entradas de texto](#ejemplo-2-entradas-de-texto)  
  * [Entradas de números](#entradas-de-n%C3%BAmeros)  
    * [Números en caja de texto](#n%C3%BAmeros-en-caja-de-texto)  
    * [Deslizadores](#deslizadores)  
    * [Ejemplo 3: Introduciendo números](#ejemplo-3-introduciendo-n%C3%BAmeros)  
* [El Rincón Friki](#el-rinc%C3%B3n-friki)
* [Autor](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Introducción

En esta sesión veremos **más elementos de HTML** y ejemplos de **cómo usarlos desde Javascript**: elementos para interfaces de control (checkboxes, sliders, teclas...), gráficos en **formato vectorial** (SVG) y reproduccion de **Audio** y **vídeo**

## Elementos de interfaz con el usuario

En HTML existen **elementos de interfaz** para que el **usuario** introduzca datos y los reciban nuestras **aplicaciones Javascript**. Ya conocemos uno de ellos: los **botones**. Con ellos el usuario introduce los **números** y **operaciones** en la calculadora de la práctica 2. Pero existen otros elementos: entradas de texto, de color, de fichero, de números, deslizadores, selectores... Sólo veremos ejemplos de algunos de ellos. Se utilizan con las etiquetas `<input>` y `<select>`.  Puedes encontrar más información en [esta pagina de documentación de Mozilla](https://developer.mozilla.org/es/docs/Web/HTML/Element/input)

Con la etiqueta `<input>` se utiliza el atributo `type` cuyo valor determina el **tipo de elemento de entrada** a utilizar

### Botones

Estos son algunos de los botones que podemos usar en nuestras interfaces

#### Botones normales

Son los que hemos usado hasta ahora. La cadena asignada al atributo `value` es la que se muestra al renderizar el botón

* **Atributo type**: button
* **Evento**: click
* **Documentación**: [MDN Web: Button](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/button)
* **Ejemplo**:

```html
<input type="button" value="Botón">
```
![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/S07/Images/input-01.png)  

#### Botones de verificación ✅️

Son elementos que pueden estar en **dos estados**: Verificado o no. Al pinchar con el ratón su estado cambia. En el estado verificado el botón queda marcado con tìpico símbolo: ✅️. No tiene cadena de texto asociada. La tenemos que colocar nosotros como un elemento separado

* **Atributo type**: checkbox
* **Evento**: change. Se genera cada vez que el botón cambia de estado
* **Documentación**: [MDN Web: Checkbox](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/checkbox)
* **Ejemplo**: Dos botones de verificación, uno activado y otro no

```html
<input type="checkbox">
<input type="checkbox">
```

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/S07/Images/input-02.png)

#### Botones de Radio

Son botones que sólo pueden estar en **dos estados**, como los de verificación, pero **sólo uno de ellos puede estar activado**. Al pinchar sobre otro difente se activa el nuevo y se desactiva el anterior, estando siempre sólo uno activo. Para que varios botones pertenezcan al **mismo grupo** (y por tanto que sólo uno pueda estar activado a la vez) se les debe asignar el mismo nombre en el atributo `name`

* **Atributo type**: radio
* **Evento**: change. Se genera cada vez que se ha activado un botón diferente
* **Documentación**: [MDN Web: radio](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/radio)
* **Ejemplo**: Tres botones de radio que pertenecen al mismo grupo (grupo1). El primero está seleccionado inicialmente

```html
    <input type="radio" name="grupo1" checked>
    <input type="radio" name="grupo1">
    <input type="radio" name="grupo1"> 
```

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/S07/Images/input-03.png)

#### Ejemplo 1: Probando los tipos de botones

En este ejemplo se colocan **botones de los tres tipos**: normales, de verificación y radio, para compararlos. Este es el código HTML:

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <script src="Ej-01.js" defer></script>
    <title>Ejemplo 1: Botones</title>
</head>
<body>
    <h2>Ej-1: Tipos de botones</h2>
    <hr>
    <h3>Tipo Button</h3>
    <p> <input type="button" value="Boton" id="button"> <span id="button-test">Test</span></p>

    <h3>Tipo Checkbox</h3>
    <p> <span id="c1_test">c1</span> <input type="checkbox" id="checkbox1" > 
        <span id="c2_test">c2</span> <input type="checkbox" id="checkbox2"> </p>

    <h3>Tipo Radio</h3>
    <p>
        b1 <input type="radio" name="grupo1" value=1 id="radio1" checked>
        b2 <input type="radio" name="grupo1" value=2 id="radio2">
        b3 <input type="radio" name="grupo1" value=3 id="radio3">
        b4 <input type="radio" name="grupo1" value=4 id="radio4">
    </p>
    <p id="radio_display"></p>
    <hr>
        
</body>
</html>
```

En esta **animación** se muestra su funcionamiento:

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/S07/Images/input-04.gif)

Este es el fichero **Javascript**:

* **Fichero**: Ej-01.js

```js
//-- Boton normal
const button = document.getElementById("button");
const button_test = document.getElementById("button-test");

//-- Checkbox
const c1 = document.getElementById("checkbox1");
const c2 = document.getElementById("checkbox2");
const c1_test = document.getElementById("c1_test");
const c2_test = document.getElementById("c2_test");

//-- Botones radio
const r1 = document.getElementById("radio1");
const r2 = document.getElementById("radio2");
const r3 = document.getElementById("radio3");
const r4 = document.getElementById("radio4");
const r_disp = document.getElementById("radio_display");

//-- Boton normal
button.onclick = () => {
    //-- Cambiar de color el texto
    if (button_test.style.color == "") {
        button_test.style.color = "green";
    } else {
        button_test.style.color = "";
    }
}

//---- Botones checkbox
c1.onchange = () => {
    if (c1.checked) {
        c1_test.style.color = "red";
    } else {
        c1_test.style.color = "";
    }
}

c2.onchange = () => {
    if (c2.checked) {
        c2_test.style.color = "red";
    } else {
        c2_test.style.color = "";
    }
}

//-- Botones radio

r1.onchange = () => {
    r_disp.innerHTML = "b1";   
}

r2.onchange = () => {
    r_disp.innerHTML = "b2";   
}

r3.onchange = () => {
    r_disp.innerHTML = "b3";   
}

r4.onchange = () => {
    r_disp.innerHTML = "b4";   
}

```

### Entradas de texto

Mediante estos elmementos el usario puede introducir **cadenas de texto** de diferentes maneras

#### Texto normal

El usuario puede introducir cualquier cadena de caracteres. Una vez que ha terminado debe pulsar la tecla ENTER. El atributo `placeholder` permite establecer el número de caracteres máximo que se pueden introducir. El atributo `placeholder` se usa para introducir un valor de ejemplo dentro de la caja del texto, o un comentario sobre algo. El atributo `size` establece la anchura visible de la entrada, en caracteres

* **Atributo type**: text
* **Eventos**: 
  * Change. Se genera cada vez que se pulsa *enter* para indicar que el texto se ha finalizado
  * Input. Se emite cada vez que el usuario inserta un carácter o lo borra
* **Documentación**: [MDN Web: text](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/text)
* **Ejemplo**: Dos entradas de texto. La segundo está limitada a 30 caracteres e incluye un comentario en su interior

```html
    <p> <input type="text"> </p>
    <p> <input type="text" maxlength=20 placeholder="máximo 30 caracteres"> </p>
```

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/S07/Images/input-04.png)  

También se pueden añadir valores opcionales, que podrá seleccionar el usuario, en vez de escribirlos. Esto se hace con el atributo `list`. Hay que asignarle el identificador de la etiqueta `datalist` que contiene las opciones

#### Texto oculto (passwords)

Cuando el usuario tiene que introducir una clave (password) o cierta información sensible que no queremos que se vea, utilizamos las entradas de texto de tipo `password`. Cada vez que se añade un carácter en la entrada se mostrará un `*` o un punto (●)

* **Atributo type**: password
* **Eventos**: 
  * Change. Se genera cada vez que se pulsa *enter* para indicar que el texto se ha finalizado
  * Input. Se emite cada vez que el usuario inserta un carácter o lo borra
* **Documentación**: [MDN Web: password](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/password)
* **Ejemplo**: Introduciendo una clave

```html
    <p> <input type="text"> </p>
```

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/S07/Images/input-05.png) 

#### Ejemplo 2: Entradas de texto

Se colocan 4 entradas de texto para comprobar su funcionamiento. La **primera** es una entrada normal, en la que no se usa ningún atributo adicional. Se asocia a sus dos eventos: **input** y **change**. Cuando se escribe o borra un carácteer aparece la cadena **Escribiendo...** a su derecha, y al apretar **ENTER** se escribe su valor final

La **segunda entrada** está limitada a 10 caracteres. Se usa el evento **change** para escribir su valor en la derecha

La **tercera entrada** es también texto normal, pero se han definido 3 opciones que el usuario puede elegir, si quiere: Opción 1, Opción 2 y Opción 3. Con cada una de ella se introduce el texto "1", "2" ó "3"

Por último, la cuarta es una entrada de texto tipo `password` en la que no se ve lo que se introduce. Al apretar ENTER se muestra el valor en la derecha, para comprobar que se ha introducido correctamente

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <script src="Ej-02.js" defer></script>
    <title>Ejemplo 2: Entradas de texto</title>
</head>
<body>
    <h2>Ej-2: Entradas de texto</h2>
    <hr>
    <h3>Normal</h3>
    <p> Text <input type="text" id="text1"> <span id="text1_disp"></span></p>
    <p> Text <input type="text" id="text2" maxlength=10 placeholder="Max. 10 caracteres"> 
        <span id="text2_disp"></span>
    </p>
    <p>
        Text
        <input type="text" id ="text3" list="items" placeholder="Con valores predefinidos...."/>
        <span id="text3_disp"></span>
            <!-- Lista de opciones -->
            <datalist id="items">
                <option value="1">Opción 1</option>
                <option value="2">Opción 2</option>
                <option value="3">Opción 3</option>
            </datalist>
    </p>
    <h3>Oculto</h3>
    <p>password <input type="password" maxlength=10 id="passw"> <span id="passw_disp"></span>  </p>
        
</body>
</html>
```

* **Fichero Javascript**: Ej-02.js

```js
//-- Entradas de texto 1,2 y 3 con sus párrafos de visualización
const text1 = document.getElementById("text1");
const text1_disp = document.getElementById("text1_disp");
const text2 = document.getElementById("text2");
const text2_disp = document.getElementById("text2_disp");
const text3 = document.getElementById("text3");
const text3_disp = document.getElementById("text3_disp");

//-- Entrada de texto tipo password y su display asociado
const passw = document.getElementById("passw");
const passw_disp = document.getElementById("passw_disp");

//-- Retrollamadas de la entrada 1
text1.oninput = () => {
    text1_disp.innerHTML = "Escribiendo..."
}

text1.onchange = () => {
    text1_disp.innerHTML=text1.value;
}

//-- Retrollamada de la entrada 2
text2.onchange = () => {
    text2_disp.innerHTML = text2.value; 
}

//-- Retrollamada de la entrada 3
text3.onchange = () => {
    text3_disp.innerHTML = text3.value; 
}

//-- Retrollamada de la entrada 4
passw.onchange = () => {
    passw_disp.innerHTML = passw.value;
}
```

En esta **animación** se muestra el funcionamiento:

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/S07/Images/input-05.gif)

### Entradas de números

Hay dos tipos de entradas `input` que nos permiten introducir números: `number`y `range`. En el primero el usuario escribe el número en la caja de texto. En el segundo se usa un deslizador

#### Números en caja de texto

Es una entrada de texto normal, pero que sólo genera el evento **change** si lo que se ha introducido es un **número válido**. El usuario puede introducir cualquier carácter, pero sólo se acepta si son números. Con los atributos `min` y `max` se establecen los valores mínimo y máximo válidos, respectivamente. Con el atributo `step` se indica la precisión. For defecto es 1, por lo que sólo se pueden introducir números enteros. Para introducir número decimales habría que ponerlo a 0.1 ó 0.01

En la parte derecha aparecen una fechas que nos permite incrementar o decrementar el número actual la cantidad `step`

* **Atributo type**: number
* **Eventos**: 
  * Change. Se genera cada vez que se pulsa *enter* y lo introducido es un **número válido**
  * Input. Se emite cada vez que el usuario inserta un carácter o lo borra
* **Documentación**: [MDN Web: number](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/number)
* **Ejemplo**: Introduciendo un número

```html
    <p> <input type="number"> </p>
```

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/S07/Images/input-06.png) 


#### Deslizadores

Los deslizadores permiten introducir números de forma **aproximada** y muy rápida, dentro de un rango. Se usan por ejemplo para controlar el volumen, la luminosidad, el brillo, el contraste, etc... Visualmente son diferentes a las entradas de texto numéricas anteriores, pero el funcionamiento es similar: usa los mismos atributos `min`, `max` y `step`

* **Atributo type**: Range
* **Eventos**: 
  * Change. Se genera cada vez que hay un valor final en el deslizador (cuando se deja de arrastrar el deslizador)
  * Input. Se emite cada vez que el usuario mueve el desplizador (con el botón del ratón apretado)
* **Documentación**: [MDN Web: range](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/range)
* **Ejemplo**: Deslizador genérico

```html
    <p> <input type="range"> </p>
```

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/S07/Images/input-07.png) 

#### Ejemplo 3: Introduciendo números

Se coloca una **caja de texto numérica** y un **deslizador**. Cada vez que se introduce un número válido en la caja se muestra en la parte derecha. Al mover el deslizador se muestra el valor actual en la parte derecha. Al dejar de moverlo se visualiza también el valor final. Para ello se capturan los dos eventos: `input` y `change`

Código html:

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <script src="Ej-03.js" defer></script>
    <title>Ejemplo 3: Entrada de números</title>
</head>
<body>
    <h2>Ej-3: Entrada de números</h2>
    <hr>
    <h3>Caja de texto</h3>
    <p> Number <input type="number" id="num1"> <span id="num1_disp"></span></p>
    <h3>Deslizador</h3>
    <p>Range <input type="range" id="range"> <span id="range_disp"></span>  
        Valor final: <span id="range_disp2"></span>
    </p>
        
</body>
</html>
```

* **Fichero Javascript**: Ej-03.js

```js
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <script src="Ej-03.js" defer></script>
    <title>Ejemplo 3: Entrada de números</title>
</head>
<body>
    <h2>Ej-3: Entrada de números</h2>
    <hr>
    <h3>Caja de texto</h3>
    <p> Number <input type="number" id="num1"> <span id="num1_disp"></span></p>
    <h3>Deslizador</h3>
    <p>Range <input type="range" id="range"> <span id="range_disp"></span>  
        Valor final: <span id="range_disp2"></span>
    </p>
        
</body>
</html>
```

En esta **animación** se muestra el funcionamiento:

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/S07/Images/input-06.gif)

-----------------


### Manejando un deslizador

Los **deslizadores** son **elementos de entrada** que nos permiten introducir muy rápidamente un **número** dentro de un rango determinado. Nosotros los usaremos para establecer los umbrales de color entre 0 y 255

Los **deslizadores** se crean con la **etiqueta \<input\>** indicando el valor "range" en el atributo **type**:

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>DESLIZADOR 1</title>
    <script src="deslizador.js" defer></script>
  </head>
  <body>
    <input type="range" id="deslizador" min="0" max="255" value="0"/>
    <p id="display">00</p>
  </body>
</html>
```

En este ejemplo colocamos un **deslizador**, y debajo pondremos su **valor**. Cada vez que se mueve con el ratón, se activará el **evento input**, que podemos capturar desde nuestros programas javascript:

```js
console.log("Deslizador... main")

const deslizador = document.getElementById('deslizador')
const display = document.getElementById('display')

deslizador.oninput = () => {
    display.innerHTML = deslizador.value
}
```

El **valor del deslizador** se encuentra en el atributo **value**. Cada vez que lo movemos, situamos su valor en el párrafo **display** para visualizarlo:

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/L011-Practica-5-1/filtro-07.gif)


-----------------

## Elemento Vídeo

Los **vídeos** se insertan en nuestras páginas web utilizando la etiqueta **\<Video\>**. Con los atributos width y height establecemos el tamaño del vídeo. Con la etiqueta \<source\> se indica el **fichero de vídeo**

### Ejemplo 10: Autoreproducción de un vídeo

Con **atributo autoplay** el vídeo comenzará a reproducirse al cargar la página

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Video 1</title>
  </head>
  <body>
    <h2>Vídeo</h2>
    <video width="300" height="200" autoplay>
      <source src="test.mp4">
     </video>
    <p>Vídeo con autoplay. Al cargar la página arranca</p>
  </body>
</html>
```

En el **navegador** vemos esto:

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S06-Audio-video/video-01.png)

Al cargar la página, o recargarla se **activa el vídeo**. En esta **animación** lo vemos en acción:

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S06-Audio-video/video-02.gif)

### Ejemplo 11: Vídeo con controles

Introduciendo el atributo **controls** dentro de la etiqueta vídeo, nos aparecen unos **controles básicos** para manejar el vídeo: play/pause, control de volumen, línea de tiempo, etc...

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Video 2</title>
  </head>
  <body>
    <h2>Vídeo</h2>
    <video width="300" height="200" controls>
      <source src="test.mp4" type="video/mp4">
     </video>
    <p>Vídeo con controles</p>
  </body>
</html>
```

Este es el aspecto que tienen los controles en el **navegador**:

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S06-Audio-video/video-03.png)

Y en esta **animación** se muestran en acción:

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S06-Audio-video/video-04.gif)

### Ejemplo 12: Control desde javascript

Los elementos de tipo vídeo también incluyen una **api de javascript** para modificar sus propiedades e interaccionar con ellos. Esto nos permite definir **nuestros propios controles**. En este ejemplo definimos 4 botones: uno para reproducir/detener, dos para cambiar el tamaño del vídeo, y uno para ir al segundo 2. El **HTML** es el siguiente:

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Video 3</title>
    <script src="video-03.js" defer></script>
  </head>
  <body>
    <h2>Vídeo</h2>
    <p>Control desde Javascript</p>
    <video width="300" height="200" id="video">
      <source src="test.mp4" type="video/mp4">
     </video>
     <br>
  <button type="button" id="play">Play/Stop</button>
  <button type="button" id="big">Big</button>
  <button type="button" id="small">Small</button>
  <button type="button" id="time2">Time 0:2</button>
  </body>
</html>
```

En el **fichero javascript** leemos los **elementos de interfaz**. El vídeo lo situamos en el **objeto vídeo**, y sobre el que actuamos. Los **métodos** usados son:

* **play()**: Reproducir el vídeo
* **pause()**: Detener el vídeo

Y las **propiedades** usadas son:

* **width**: anchura del vídeo
* **height**: Altura del vídeo
* **currentTime**: Tiempo actual del vídeo (por donde va la reproducción)
* **paused**: Indica si el vídeo está pausado o no

```javascript
console.log("Ejecutando JS...");

const video = document.getElementById("video");
const play = document.getElementById("play");
const big = document.getElementById("big");
const small = document.getElementById("small");
const time = document.getElementById("time2");

play.onclick = () => {
 if (video.paused)
   video.play()
 else {
   video.pause()
 }
}

big.onclick = () => {
 video.width = 500;
 video.height = 300;
}

small.onclick = () => {
 video.width = 300;
 video.height = 200;
}

time.onclick = () => {
 video.currentTime = 2;
}

```

Al verlo en el **navegador** nos aparece esto:

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S06-Audio-video/video-05.png)

Y en esta **animación** lo vemos en **funcionamiento**:

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S06-Audio-video/video-06.gif)

El código Javascript está en este fichero:

* **Fichero**: Ej-01.js

```js
//-- Boton normal
const button = document.getElementById("button");
const button_test = document.getElementById("button-test");

//-- Checkbox
const c1 = document.getElementById("checkbox1");
const c2 = document.getElementById("checkbox2");
const c1_test = document.getElementById("c1_test");
const c2_test = document.getElementById("c2_test");

//-- Botones radio
const r1 = document.getElementById("radio1");
const r2 = document.getElementById("radio2");
const r3 = document.getElementById("radio3");
const r4 = document.getElementById("radio4");
const r_disp = document.getElementById("radio_display");

//-- Boton normal
button.onclick = () => {
    //-- Cambiar de color el texto
    if (button_test.style.color == "") {
        button_test.style.color = "green";
    } else {
        button_test.style.color = "";
    }
}

//---- Botones checkbox
c1.onchange = () => {
    if (c1.checked) {
        c1_test.style.color = "red";
    } else {
        c1_test.style.color = "";
    }
}

c2.onchange = () => {
    if (c2.checked) {
        c2_test.style.color = "red";
    } else {
        c2_test.style.color = "";
    }
}

//-- Botones radio

r1.onchange = () => {
    r_disp.innerHTML = "b1";   
}

r2.onchange = () => {
    r_disp.innerHTML = "b2";   
}

r3.onchange = () => {
    r_disp.innerHTML = "b3";   
}

r4.onchange = () => {
    r_disp.innerHTML = "b4";   
}
```

## Youtube

Para incluir vídeo de youtube en nuestras páginas html, utilizamos la **etiqueta iframe**. Con el atributo src indicamos la URL del vídeo de youtube, pero con un **formato** diferente:

```
https://www.youtube.com/embed/identificador-youtube
```

Hay que indicar **/embed** y a continuación el identificador del vídeo en youtube. En este fichero HTML se muestra un ejemplo:

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Youtube 1</title>
  </head>
  <body>
    <h2>Víde Youtube</h2>

    <iframe width="420" height="315"
       src="https://www.youtube.com/embed/fLjjrJ7bun8">
   </iframe>
   <p>Vídeo en youtube</p>

  </body>
</html>
```

En el **navegador** se muestra de la siguiente manera:

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S06-Audio-video/youtube-01.png)

Y en esta **animación** se muestra en funcionamiento:

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S06-Audio-video/youtube-02.gif)

## Elemento Audio

El Audio funciona exactamente igual que el vídeo. Para más información y ejemplos se puede consultar este [Tutorial de Audio en el W3School](https://www.w3schools.com/html/html5_audio.asp)

--------

## Manejando las teclas

Todas las **teclas** que se aprietan en la ventana del navegador se pueden detectar desde nuestros programas en javascript accediendo al objeto **window**

Hay dos eventos relacionados con las teclas: **keydown**, cuando se aprieta la tecla y **keyup** cuando se suleta. Así, para que se ejecute un **función de retrollamada** al apretarse una tecla cambiamos el manejador **window.onkeydown**

### Ejemplo 1: Detectando una tecla

En este ejemplo se **cambia el color del fondo** de la página cada vez que se aprieta la **tecla ESPACIO**. El color se modifica al cambiar la activación de la **clase color** 

* Fichero **teclas-01.html:**

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Teclas 01</title>
    <script src="teclas-01.js" defer></script>
    <link rel="stylesheet" href="teclas-01.css">
  </head>
  <body>
    <p>Pulsa la tecla ESPACIO</p>
  </body>
</html>
```

* Fichero **teclas-01.css**:

```css
/*
   Clase color. Cambiar el color
   del fondo
*/
.color {
  background: lightblue;
}
```

* Fichero **teclas-01.js**:

```js
console.log("Ejecutando JS...");

//-- Acceder al cuerpo del documento HTML
//-- Es el primer elemento, porque sólo hay un cuerpo
body = document.getElementsByTagName('body')[0]

//-- Funcion de retrollamada de tecla pulsada
window.onkeydown = (e) => {
  
  //-- Comprobar si la tecla es un espacio
  if (e.key == ' ') {

    //-- Cambiar la activación de la clase color
    body.classList.toggle("color");
  }
}
```
Observa cómo para acceder al **cuerpo** estamos usando el método **getElementsByTagName()**. Devuelve un array con **todos los elementos del DOM** cuya etiqueta es el nombre pasado como argumento. También lo podríamos haber hecho como hasta ahora: identificando el cuerpo y llamando a getElementsById()

La tecla pulsada se detecta comprobando el valor de la propiedad **e.key**. Si es igual a un espacio ' ' entonces cambiamos el color

Fíjate en el método **classList.toggle("color")** aplicado sobre body. La primera vez que se llama, añade el **elemento body** a la **clase css "color"**, por lo que el navegador le aplica las propiedades de esa clase: pone el **fondo azul**. La siguiente vez que se llame hace lo contrario: saca a body de la clase color, y el navegador aplica el estilo por defecto, que es sin color de fondo

En esta **animación** se muestra en funcionamiento. Al apretar la tecla ESPACIO cambia de color el fondo, entre blanco y azul claro

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L08/teclas-01.gif)

### Ejemplo 2: Detectando pulsaciones y liberaciones de teclas

Las **teclas** tienen asignado un **nombre** y un **código**, accesibles a través de las propiedades **e.key** y **e.KeyCode**. Además de detectar cuándo se ha **pulsado una tecla**, también podemos detectar cuándo se **ha liberado**. Esto nos será muy útil para un mejor control de las raqueas del pong

En este **ejemplo** se muestra en un párrafo la información de la tecla pulsada: su nombre y su código, y se elimina en cuanto se libera. Este es su **funcionamiento**:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L08/teclas-02.gif)

* Fichero **teclas-02.html**

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Teclas 2</title>
    <script src="teclas-02.js" defer></script>
  </head>
  <body>
    <p>Pulsa una tecla</p>
    <p id="display"></p>
  </body>
</html>
```

* Fichero: **teclas-02.js**

```js
console.log("Ejecutando JS...");

const display = document.getElementById("display");

//-- Tecla pulsada: Mostrar su información
window.onkeydown = (e)=> {
  display.innerHTML = `Tecla: ${e.key}. Código: ${e.keyCode}`
}

//-- Tecla liberada: Borrar el párrafo
window.onkeyup = (e) => {
  display.innerHTML = ""
}
```
### Pong: Haciendo el saque con la tecla ESPACIO

Partimos de la **última versión** del PONG que teníamos en la sesión anterior. Sustituiremos el **botón de saque** por la **tecla ESPACIO**. Al apretarla, la bola comenzará a moverse. Así es como nos queda:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L08/pong-01.gif)

El **fichero HTML** es similar, pero quitando el botón y colocando un párrafo indicando que se pulse el ESPACIO para sacar

* Fichero **pong-11.html**

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <link rel="stylesheet" href="pong.css">
    <script src="pong-11.js" defer></script>
    <title>PONG 11</title>
  </head>
  <body>
    <h1>PONG!</h1>
    <canvas id="canvas" width="600" height = "400"></canvas>
    <p>Pulsa ESPACIO para sacar</p>
  </body>
</html>
```

En el **fichero javascript** hay que añadir la **función de retrollamada** del teclado. Usamos un *case* porque añadiremos más teclas en las siguientes versiones:

```js
//-- Retrollamada de las teclas
window.onkeydown = (e) => {

  //-- Según la tecla se hace una cosa u otra
  switch (e.key) {

    //-- Tecla ESPACIO: Saque
    case " ":
      bola_x = 50;
      bola_vx = 6;
  }
}
```
Por comodida para hacer las pruebas, aquí está el fichero completo:

* Fichero: **pong-11.js**

```js
console.log("Ejecutando JS...");

//-- Obtener el objeto canvas
const canvas = document.getElementById("canvas");

//-- Sus dimensiones las hemos fijado en el fichero
//-- HTML. Las imprimimos en la consola
console.log(`canvas: Anchura: ${canvas.width}, Altura: ${canvas.height}`);

//-- Obtener el contexto para pintar en el canvas
const ctx = canvas.getContext("2d");

//-- Variables para la bola
let bola_x = 50;
let bola_vx = 0;

//-- Pintar todos los objetos en el canvas
function draw() {

  //----- Dibujar la Bola
  ctx.beginPath();
  ctx.fillStyle='white';

  //-- x,y, anchura, altura
  ctx.rect(bola_x, 200, 10, 10);
  ctx.fill();

  //------- Dibujar las raquetas
  ctx.beginPath();
  ctx.fillStyle='white';

  //-- Raqueta izquierda
  ctx.rect(50, 100, 10, 40);

  //-- Raqueta derecha
  ctx.rect(540, 300, 10, 40);

  //-- Pintar!
  ctx.fill();

  //--------- Dibujar la red
  ctx.beginPath();

  //-- Estilo de la linea: discontinua
  //-- Trazos de 10 pixeles, y 10 de separacion
  ctx.setLineDash([10, 10]);
  ctx.strokeStyle = 'white';
  ctx.lineWidth = 2;
  //-- Punto superior de la linea. Su coordenada x está en la mitad
  //-- del canvas
  ctx.moveTo(canvas.width/2, 0);

  //-- Dibujar hasta el punto inferior
  ctx.lineTo(canvas.width/2, canvas.height);
  ctx.stroke();

  //------ Dibujar el tanteo
  ctx.font = "100px Arial";
  ctx.fillStyle = "white";
  ctx.fillText("0", 200, 80);
  ctx.fillText("1", 340, 80);
}

//---- Bucle principal de la animación
function animacion()
{

  //-- Actualizar las posiciones de los objetos móviles

  //-- Comprobar si la bola ha alcanzado el límite derecho
  //-- Si es así, se cambia de signo la velocidad, para
  // que "rebote" y vaya en el sentido opuesto
  if (bola_x >= canvas.width) {
    //-- Hay colisión. Cambiar el signo de la bola
    bola_vx = bola_vx * -1;
  }

  //-- Actualizar coordenada x de la bola, en funcion de
  //-- su velocidad
  bola_x += bola_vx;

  //-- Borrar la pantalla
  ctx.clearRect(0,0, canvas.width, canvas.height);

  //-- Dibujar el nuevo frame
  draw();
}

//-- Arrancar la animación
setInterval(()=>{
  animacion();
},16);

//-- Retrollamada de las teclas
window.onkeydown = (e) => {

  //-- Según la tecla se hace una cosa u otra
  switch (e.key) {

    //-- Tecla ESPACIO: Saque
    case " ":
      bola_x = 50;
      bola_vx = 6;
  }
}
```

------------------------

### Ejemplo: Botones sonoros

Para probar haremos un programa con **dos botones**. Al pulsarlos, cada uno emitirá un **sonido** obtenido de un **fichero de audio** (mp3)

Los **ficheros de audio** son los siguientes. Descárgarlo y colócalos en el mismo directorio donde esté el fichero html y el javascript

* [click.mp3](https://github.com/Obijuan/2019-2020-CSAAI-Practicas/raw/master/P3/L9/click.mp3)  
* [what.mp3](https://github.com/Obijuan/2019-2020-CSAAI-Practicas/raw/master/P3/L9/what.mp3)

En el **fichero HTML** simplemente se colocan los **botones** y se carga el javascript

* Fichero **sonidos-01.html**

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <script src="sonidos-01.js" defer></script>
    <title>Sonidos 01</title>
  </head>
  <body>
    <p>Prueba de sonidos</p>
    <button id="click">Click</button>
    <button id="what">What</button>
  </body>
</html>
```

Desde javascript obtenemos los botones y creamos dos objetos de audio a partir de los ficheros mp3

* Fichero **sonidos-01.js**

```js
console.log("Ejecutando JS...");

//--Obtener los botones
const click = document.getElementById("click")
const what = document.getElementById("what");

//-- Crear los elementos de sonido
const click_sound = new Audio('click.mp3');
const what_sound = new Audio('what.mp3');

click.onclick = () => {
  click_sound.currentTime = 0;
  click_sound.play();
}

what.onclick = () => {
  what_sound.currentTime = 0;
  what_sound.play();
}
```

Cada vez que se pulsa un botón se **inicializa el tiempo** a 0 (por si ya estuviese reproduciéndose el sonido) mediante el atributo **currentTime** y se llama al método **play()** para que suene

Lo podemos probar directamente desde el **previsualizador del Atom**. Los sonidos se escucharán también

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L09/sonidos-01.png)

## Sonidos de rebote en el pong

Añadiremos los **sonidos del rebote** de la pelota en la raqueta y en las paredes. Los **sonidos del juego original** están en estos archivos (aunque puedes utilizar otros si quieres)

* [Pong-raqueta.mp3](https://github.com/Obijuan/2019-2020-CSAAI-Practicas/raw/master/P3/L9/pong-raqueta.mp3)
* [Pong-rebote.mp3](https://github.com/Obijuan/2019-2020-CSAAI-Practicas/raw/master/P3/L9/pong-rebote.mp3)
* [Pong-tanto.mp3](https://github.com/Obijuan/2019-2020-CSAAI-Practicas/raw/master/P3/L9/pong-tanto.mp3)

El fichero HTML es similar a los de la sesión anterior:

* Fichero **pong-18.html**:

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <link rel="stylesheet" href="pong.css">
    <script src="bola.js"></script>
    <script src="raqueta.js"></script>
    <script src="pong-18.js" defer></script>
    <title>PONG 18</title>
  </head>
  <body>
    <h1>PONG!</h1>
    <canvas id="canvas" width="600" height = "400"></canvas>
    <p>Pulsa ESPACIO para sacar</p>
    <p>Teclas q y a: Mover raqueta izquierda</p>
  </body>
</html>
```

Lo primero es leer los **archivos mp3** con los sonidos:

```js
//-- Obtener Sonidos
const sonido_raqueta = new Audio("pong-raqueta.mp3");
const sonido_rebote = new Audio("pong-rebote.mp3");
```

Luego se reproducen igual que en el ejemplo anterior, usando **currentTime** y **play()**, en el momento adecuado


* Fichero **pong-18.js**

```js
console.log("Ejecutando JS...");

//-- Obtener el objeto canvas
const canvas = document.getElementById("canvas");

//-- Sus dimensiones las hemos fijado en el fichero
//-- HTML. Las imprimimos en la consola
console.log(`canvas: Anchura: ${canvas.width}, Altura: ${canvas.height}`);

//-- Obtener el contexto para pintar en el canvas
const ctx = canvas.getContext("2d");

//-- Obtener Sonidos
const sonido_raqueta = new Audio("pong-raqueta.mp3");
const sonido_rebote = new Audio("pong-rebote.mp3");

//-- Pintar todos los objetos en el canvas
function draw() {

  //----- Dibujar la Bola
  bola.draw();

  //-- Dibujar las raquetas
  raqI.draw();
  raqD.draw();

  //--------- Dibujar la red
  ctx.beginPath();

  //-- Estilo de la linea: discontinua
  //-- Trazos de 10 pixeles, y 10 de separacion
  ctx.setLineDash([10, 10]);
  ctx.strokeStyle = 'white';
  ctx.lineWidth = 2;
  //-- Punto superior de la linea. Su coordenada x está en la mitad
  //-- del canvas
  ctx.moveTo(canvas.width/2, 0);

  //-- Dibujar hasta el punto inferior
  ctx.lineTo(canvas.width/2, canvas.height);
  ctx.stroke();

  //------ Dibujar el tanteo
  ctx.font = "100px Arial";
  ctx.fillStyle = "white";
  ctx.fillText("0", 200, 80);
  ctx.fillText("1", 340, 80);
}

//---- Bucle principal de la animación
function animacion()
{

  //-- Actualizar las posiciones de los objetos móviles

  //-- Actualizar la raqueta con la velocidad actual
  raqI.update();
  raqD.update();


  //-- Comprobar si la bola ha alcanzado el límite derecho
  //-- Si es así, se cambia de signo la velocidad, para
  // que "rebote" y vaya en el sentido opuesto
  if (bola.x >= canvas.width) {
    //-- Hay colisión. Cambiar el signo de la bola
    bola.vx = bola.vx * -1;
    //-- Reproducir sonido
    sonido_rebote.currentTime = 0;
    sonido_rebote.play();
  }

  //-- Comprobar si hay colisión con la raqueta izquierda
  if (bola.x >= raqI.x && bola.x <=(raqI.x + raqI.width) &&
      bola.y >= raqI.y && bola.y <=(raqI.y + raqI.height)) {
    bola.vx = bola.vx * -1;

    //-- Reproducir sonido
    sonido_raqueta.currentTime = 0;
    sonido_raqueta.play();
  }

  //-- Actualizar coordenada x de la bola, en funcion de
  //-- su velocidad
  bola.update()

  //-- Borrar la pantalla
  ctx.clearRect(0,0, canvas.width, canvas.height);

  //-- Dibujar el nuevo frame
  draw();
}

//-- Inicializa la bola: Llevarla a su posicion inicial
const bola = new Bola(ctx);

//-- Crear las raquetas
const raqI = new Raqueta(ctx);
const raqD = new Raqueta(ctx);

//-- Cambiar las coordenadas de la raqueta derecha
raqD.x_ini = 540;
raqD.y_ini = 300;
raqD.init();

//-- Arrancar la animación
setInterval(()=>{
  animacion();
},16);

//-- Retrollamada de las teclas
window.onkeydown = (e) => {

  switch (e.key) {
    case "a":
      raqI.v = raqI.v_ini;
      break;
    case "q":
      raqI.v = raqI.v_ini * -1;
      break;
    case "p":
      raqD.v = raqD.v_ini * -1;
      break;
    case "l":
      raqD.v = raqD.v_ini;
      break;
    case " ":

      //-- Reproducir sonido
      sonido_raqueta.currentTime = 0;
      sonido_raqueta.play();

      //-- Llevar bola a su posicion incicial
      bola.init();

      //-- Darle velocidad
      bola.vx = bola.vx_ini;
    default:
  }
}

//-- Retrollamada de la liberacion de teclas
window.onkeyup = (e) => {
  if (e.key == "a" || e.key == "q"){
    //-- Quitar velocidad de la raqueta
    raqI.v = 0;
  }

  if (e.key == "p" || e.key == "l") {
    raqD.v = 0;
  }
}
```

Puedes **probar** el ejemplo desde este **enlace**, para escucharlo: [https://obijuan.github.io/2019-2020-CSAAI-Practicas/P3/L9/pong-18.html](https://obijuan.github.io/2019-2020-CSAAI-Practicas/P3/L9/pong-18.html)

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L09/pong-01.png)

--------------------


# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/logos-urjc-gsyc-peloto-jderobot.png)

# Creditos

* Creado a partir del contenido generado por el profesor [Jose María Cañas](https://gsyc.urjc.es/jmplaza/)
* Imagen servidor: By George Boukeas, original Gorilla icon theme artwork by Jakub Steiner - Derivative of the computer.svg icon in the Gorilla icon theme., CC BY-SA 3.0, https://commons.wikimedia.org/w/index.php?curid=11882548
* Imagen laptor: By Daniel Clemente - Own work, GPL, https://commons.wikimedia.org/w/index.php?curid=863161

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)
