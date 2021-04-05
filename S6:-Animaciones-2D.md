![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/S06/Portada/Portada.png)

# Sesión 6: Animaciones

* **Tiempo**: 2h (50 + 50min)
* **Fecha**: Martes, 6-Abril-2021 
* **Objetivos de la sesión**:
  * TODO

## Contenido

* [Introducción](#introducci%C3%B3n)  
* [Animaciones](#animaciones)  
  * [Fases](#fases)  
  * [Ejemplo: Cálculo de los frames por segundo](#ejemplo-c%C3%A1lculo-de-los-frames-por-segundo)  
* [Elemento Canvas: Dibujando gráficos 2D](#elemento-canvas-dibujando-gr%C3%A1ficos-2d)
  * [Ejemplo 1: Creando el canvas](#ejemplo-1-creando-el-canvas)  
  * [Ejemplo 2: Dibujando el trazo de un rectángulo](#ejemplo-2-dibujando-el-trazo-de-un-rect%C3%A1ngulo)  
  * [Ejemplo 3: Trazos y relleno](#ejemplo-3-trazos-y-relleno)  
  * [Ejemplo 4: Tirando líneas](#ejemplo-4-tirando-l%C3%ADneas)  
  * [Ejemplo 5: Dibujando círculos](#ejemplo-5-dibujando-c%C3%ADrculos)  
  * [Ejemplo 6: Poniendo textos](#ejemplo-6-poniendo-textos)  
  * [Ejemplo 7: Poniendo imágenes](#ejemplo-7-poniendo-im%C3%A1genes)  
* [Programando animaciones en Javascript](#programando-animaciones-en-javascript)  
  * [Bucle principal: requestAnimationFrame()](#bucle-principal-requestanimationframe)  
* TODO
* [El Rincón Friki](#el-rinc%C3%B3n-friki)
* [Autor](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Introducción

## Animaciones

Las **animaciones** se realizan dibujando **elementos** en cada **fotograma**. Si estos fotogramas se muestran con una **frecuencia** suficientemente alta, se obtendrá una **animación suave**. Si la frecuencia no es tan alta, la animación irá "a saltos".

Seguro que alguna vez has hecho una **animación** en las **hojas de un cuaderno**. Basta con pintar en cada una de ellas un dibujo, y que entre dos hojas consecutivas el personaje o elemento **cambie ligeramente de posición**. Luego  al pasar las hojas rápidamente se nos genera la ilusión de la animación

En este [(cutre) vídeo](https://www.youtube.com/watch?v=dep0qnVeh-s) puedes ver un ejemplo

[![Click to see the youtube video](http://img.youtube.com/vi/dep0qnVeh-s/0.jpg)](https://www.youtube.com/watch?v=dep0qnVeh-s)

Esto mismo lo podemos hacer **digitalmente**. Basta con hacer una serie de **dibujos**, generar las **imágenes** correspondientes y **visualizarlas** una detrás de otra. Por ejemplo, podemos tener la siguiente secuencia de imágenes:

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/S06/Images/anim-fotogramas-2.svg)

A partir de ellas podemos tener un **gif animado**, o las podemos **reproducir manualmente**

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/S06/Images/anim-fotograma-3.gif)

### Fases

El proceso para hacer **animaciones**, y que se aprecie cómo los objetos se mueven **suavemente** por la pantalla consiste en estos pasos:

* **Actualizar** las posiciones de los objetos. Cada objeto móvil tendrá unas coordenadas que van evolucionando con el tiempo. Hay que **calcular** sus nuevas posiciones
* **Borrar** la pantalla
* **Pintar** en la pantalla todos los objetos visibles
* **Repetir**

Este proceso se debe realizar al menos **60 veces** por segundo (frecuencia de 60Hz). Es decir, que se dispone de unos **17ms** para realizar los **cálculos** y pintar el **nuevo frame**

Si nuestra escena a animar requiere de **muchos cálculos** (hay muchos elementos que se mueven), podría ocurrir que se no se tenga suficiente tiempo con 17ms para recalcularlo todo y pintarlo. Si eso ocurre la frecuencia de la animación (frames/seg) será menor de 60 y el movimiento no se verá tan fluido

### Ejemplo: Cálculo de los frames por segundo

Un **juego** programado en javascript tarda los siguientes tiempos en realizar una serie de acciones:

* **Cálculo de la física del juego**: posiciones, velocidades y acelaraciones de los objetos: 10ms
* **Borrado de la pantalla**: 4ms
* **Pintar cada frame**: 6ms

¿Cuáles será la frecuencia de referesco? (fps)

#### Solución:

El tiempo total que se requiere para obtener cada frame es de: 10 + 4 + 6 = 20ms. Por tanto, la frecuencia de refresco será de 1/20ms = 0.05Khz = 50Hz

## Elemento canvas: Dibujando gráficos 2D

En **HTML** disponemos de un elementos para hacer dibujos en él: **El canvas** (Lienzo). Dentro de un canvas podemos realizar el dibujo que queramos, incluir texto, figuras geométricas, rectas, curvas, imágenes...

Aprenderemos a usarlo mediante **ejemplos**

### Ejemplo 1: Creando el canvas

Comenzaremos creando un **canvas vacío**. Como siempre, lo definimos en el documento HTML, dándole un identificador (display en nuestro ejemplo). En el **documento HTML** situamos el elemento y su identificador, pero **NO** establecemos su tamaño ni su estilo. El canvas se define mediante la **etiqueta \<canvas\>**

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <script src="canvas-01.js" defer></script>
    <link rel="stylesheet" href="canvas-01.css">
    <title>Canvas 01</title>
</head>
<body>
    <h2>Canvas</h2>
    <canvas id="canvas"></canvas>
</body>
</html>

``` 

En el fichero **canvas-01.css** definimos su **estilo**: lo bordeamos con una línea negra y establecemos el color de su fondo a azul, para distinguirlo. También redondeamos sus esquinas

```css
/* Estilo del canvas
  Lo bordeamos con una línea negra y le damos fondo
  azul para distinguirlo
*/

canvas {
    background-color: lightblue;
    border-style: solid;
    border-width: 1px;
    border-color: black;
    border-radius: 5px;
  }

```
En el **código javascript** obtenemos el elemento canvas y fijamos sus **dimensiones** a **200x100**

```js
console.log("Ejecutando JS...");

const canvas = document.getElementById("canvas");

//-- Definir el tamaño del convas
canvas.width = 300;
canvas.height = 100;
```
Esto es lo que nos aparece al abrirlo en el **navegador**:

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/S06/Images/canvas-01.png)

### Ejemplo 2: Dibujando el trazo de un rectángulo

Vamos a dibujar un **rectángulo** en el interior del canvas. Utilizaremos el mismo HTML y CSS que en el ejemplo anterior, pero cambiamos el código **javascript**

Para poder dibujar en el canvas hay que obtener un **objeto HTML especial** que permite hacer dibujos, que denominamos el **contexto**. El contexto lo obtenemos mediante el método **getContext("2d")** del canvas:

```javascript
const ctx = canvas.getContext("2d");
```

Ahora ya podemos dibujar usando los **métodos del contexto**. Cada una de los objetos a dibujar los delimitaremos por los métodos `ctx.beginPath()` y `ctx.closePath()`. Para definir un **rectángulo** invocamos al método **rect()**, pasándole como parámetros las **cordenadas x**,**y** de la esquina superior izquierda, su **anchura** y su **altura**. En este ejemplo pintaremos el trazado de un rectángulo de **dimensiones 100x50**, y cuya esquina superior izquierda está situada en la **coordenada (5,5)**.  El **origin de coordenadas** (0,0) está situado en la **esquina superior izquierda** del canvas

```javascript
ctx.rect(5,5, 100, 50);
```

Cada elemento tiene una parte interna: el relleno (fill) y un trazo (stroke). Para mostrar el interior usamos el método `ctx.fill()` y para mostrar el trazo el método `ctx.stroke()`

El **código javascript** completo es el siguiente:

```javascript
console.log("Ejecutando JS...");

const canvas = document.getElementById("canvas");

//-- Definir el tamaño del convas
canvas.width = 200;
canvas.height = 100;

//-- Obtener el contexto del canvas
const ctx = canvas.getContext("2d");

//-- Cada objeto a dibujar lo delimitaremos 
//-- por los métodos beginPath() y closePath()
ctx.beginPath();
  //-- Definir un rectangulo de dimensiones 100x50,
  //-- cuya esquina superior izquierda está en (5,5)
  ctx.rect(5,5, 100, 50);

  //-- Color de relleno del rectángulo
  ctx.fillStyle = 'blue';

  //-- Mostrar el relleno
  ctx.fill();

  //-- Mostrar el trazo del rectángulo
  ctx.stroke();
ctx.closePath();
```

Y al **ejecutarlo** en el **navegador** nos aparece el **rectángulo** dentro del canvas:

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/S06/Images/canvas-02.png)

### Ejemplo 3: Trazos y relleno

Es posible dibujar tanto el **relleno** como el **trazo**, y cambiar sus propiedades. En este ejemplo modificamos el grosor del trazo para que sea mayor, utilizando la propiedad `lineWidth`

```javascript
//-- Cambiar el tamaño de la linea del trazo
  ctx.lineWidth = 4;
```

El **programa completo** es el siguiente. Primero se dibuja el relleno, con el **método fill()** y luego el contorno, con el **método stroke()**

```javascript
//-- Obtener el contexto del canvas
const ctx = canvas.getContext("2d");


ctx.beginPath();
    //-- Definir un rectangulo de dimensiones 100x50,
    //-- cuya esquina superior izquierda está en (5,5)
    ctx.rect(5,5, 100, 50);

    //-- Dibujar
    ctx.fillStyle = 'red';

    //-- Cambiar el tamaño de la linea del trazo
    ctx.lineWidth = 4;

    //-- Rellenar
    ctx.fill();

    //-- Dibujar el trazo
    ctx.stroke()
    
ctx.closePath()


```
El **resultado** es este:

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/S06/Images/canvas-03.png)

### Ejemplo 4: Tirando líneas

Para dibujar **líneas** en el canvas se usan los **métodos moveTo()** y **lineTo()**. Con el primero se define el **punto inicial** de la línea. Y con el segundo se **pinta la línea** hasta el punto destino. El **grosor de los trazos** de las líneas se define con la **propiedad lineWidth** y el **color** con **strokeStyle**

En este ejemplo se tiran **3 líneas**. La primera es una **horizontal**. La siguiente es una **horizontal** seguida de una **vertical**, unidas

```javascript
console.log("Ejecutando JS...");

const canvas = document.getElementById("canvas");

//-- Definir el tamaño del convas
canvas.width = 200;
canvas.height = 100;

//-- Obtener el contexto del canvas
const ctx = canvas.getContext("2d");


ctx.beginPath();
    //-- Línea horizontal
    ctx.moveTo(10, 20);
    ctx.lineTo(100, 20);

    //-- Línea horizontal y vertical, unidas
    ctx.moveTo(10, 80);
    ctx.lineTo(150,80);
    ctx.lineTo(150,20);

    ctx.strokeStyle = 'blue';
    //-- Cambiar el tamaño de la linea del trazo
    ctx.lineWidth = 4;

    //-- Dibujar el trazo
    ctx.stroke()
    
ctx.closePath()

```

Este es el **resultado**:

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/S06/Images/canvas-04.png)

### Ejemplo 5: Dibujando círculos

Para dibujar **círculos**, **circunferencias** y **arcos** usamos el **método arc()**. Primero hay que invocar el **método beginPath()**, y luego se dibujan las curvas. En este ejemplo se dibuja un **círculo** con relleno **amarillo** y **trazo azul**

```javascript
console.log("Ejecutando JS...");

const canvas = document.getElementById("canvas");

//-- Definir el tamaño del convas
canvas.width = 200;
canvas.height = 100;

//-- Obtener el contexto del canvas
const ctx = canvas.getContext("2d");


ctx.beginPath();
    //-- Dibujar un circulo: coordenadas x,y del centro
    //-- Radio, Angulo inicial y angulo final
    ctx.arc(100, 50, 10, 0, 2 * Math.PI);
    ctx.strokeStyle = 'blue';
    ctx.lineWidth = 3;
    ctx.fillStyle = 'yellow';

    //-- Dibujar el trazo
    ctx.stroke()

    //-- Dibujar el relleno
    ctx.fill()
    
ctx.closePath()

```

El **resultado** es:

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/S06/Images/canvas-05.png)

### Ejemplo 6: Poniendo textos

En el canvas podemos colocar **dos tipos de texto**, igual que el resto de objetos: **Texto sólido** (que está rellenado) y **texto** definido sólo por su **trazo** exterior (sin rellenado). En este ejemplo se escriben en el canvas ambos texto. Usamos los métodos **fillText()** y **strokeText()**. Con la propiedad **font** establecemos el **tamaño** y el **tipo de letra**

```javascript
console.log("Ejecutando JS...");

const canvas = document.getElementById("canvas");

//-- Definir el tamaño del convas
canvas.width = 200;
canvas.height = 100;

//-- Obtener el contexto del canvas
const ctx = canvas.getContext("2d");

//-- Texto solido
ctx.font = "25px Arial";
ctx.fillStyle = 'yellow'
ctx.fillText("Texo sólido", 10, 30);

//-- Texto trazo
ctx.strokeStyle = 'blue';
ctx.font = "35px Arial";
ctx.strokeText("Texto trazo", 5, 80);
```

Este es el **resultado**:

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/S06/Images/canvas-06.png)

### Ejemplo 7: Poniendo imágenes

Dentro del canvas también podemos meter **imágenes**. Las imágenes las colocamos dentro del **fichero HTML**, pero cambiamos sus **propiedades de estilo** modificadas para que estén **deshabilitadas** y NO se muestren. Desde el programa javascript accedemos a esas imágenes y las insertamos en el canvas. En este ejemplo insertamos una única imágen. El **fichero HTML** es el siguiente:

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <script src="canvas-07.js" defer></script>
    <link rel="stylesheet" href="canvas-07.css">
    <title>Canvas 07</title>
</head>
<body>
    <h2>Canvas</h2>
    <canvas id="canvas"></canvas>
    <img src="logo-urjc.png" alt="No encontrada" id="logo-urjc">
    <p>Texto de prueba</p>
</body>
</html>
```

En el **fichero de estilo** hemos cambiado la **propiedad display** de la imagen a **none**, para que **no aparezca**:

```css
/* Estilo del canvas
  Lo bordeamos con una línea negra y le damos fondo
  azul para distinguirlo
*/

canvas {
    background-color: lightblue;
    border-style: solid;
    border-width: 1px;
    border-color: black;
    border-radius: 5px;
  }

/* Imagen deshabilitada
   Se usa para leerla desde js y
   meterla en el canvas */
   #logo-urjc {
    display: none;
  }
```

Desde el fichero **javascript** accedemos al elemento **imagen** y usando el método **drawImage()** lo insertamos en el **canvas**, haciendo que la esquina superior izquierda de la imagen esté en la **coordenada (15, 18)** 

```javascript
console.log("Ejecutando JS...");

const canvas = document.getElementById("canvas");

//-- Definir el tamaño del canvas
canvas.width = 500;
canvas.height = 250;

//-- Obtener el contexto del canvas
const ctx = canvas.getContext("2d");

//-- Leer la imagen del documento html
//-- Esta deshabilitada
var logo = document.getElementById("logo-urjc");

logo.onload = ()=> {
  //-- Insertar la imagen en el canvas, una vez que
  //-- ya esté cargada!
  ctx.drawImage(logo, 15,18);
};

```

Este es el **resultado** en el **navegador**:

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/S06/Images/canvas-07.png)

## Programando animaciones en Javascript

Como ya sabemos pintar en el **canvas**, podemos empezar a hacer **animaciones**, y **mover objetos** por el canvas

### Bucle principal: requestAnimationFrame()

En el **bucle principal** de la animación se tienen que realizar las tareas comentadas en el apartado inicial, que recordamos aquí:

1. **Actualizar las posiciones** de los elementos: Cálculos relativos a la **fisica** del movimiento
2. **Borrar el canvas**
3. **Pintar los elementos visibles**
4. **Repetir**

En el **objeto window** que nos proporciona la **interfaz del navegador** existe un método llamado `requestAnimationFrame()` al que se le pasa como parámetro la **función** que hace de bucle principal, que típicamente la denominamos la función de **update** (actualización)

Este método se encarga de **garantizar** que la actualización se hace a una frecuencia de 60Hz (siempre que sea posible)

El esqueleto de nuestros programas de animación será siempre así:

```javascript
//-- Declaración de variables y objetos

//-- Obtención del canvas y de los elementos HTML a usar

//-- Función principal de actualización
function update() 
{
  //-- Implementación del algoritmo de animación:

  //-- 1) Actualizar posicion de los elementos

  //-- 2) Borrar el canvas

  //-- 3) Pintar los elementos en el canvas

  //-- 4) Repetir
  requestAnimationFrame(update);
}

//-- Otras funciones....

//-- ¡Que comience la fiesta! Hay que llamar a update la primera vez
update();
```


--------

Con el canvas se pueden realizar **animaciones**, por ejemplo para hacer **videojuegos 2D**. Para hacer las animaciones es necesario actualizar el canvas a una **frecuencia de 50Hz** o más, o lo que es lo mismo, **refrescarlo cada 20ms** o menos

El **algoritmo** para hacer las animaciones es el siguiente:

* **Borrar el canvas**, usando la función **clearRect()** (especificando el rectángulo a borrar)
* **Actualizar** la posición de los objetos
* **Dibujar** los objetos
* Estas acciones se deben **repetir** cada **20 ms**, usando **setInterval()**

### Ejemplo 9: Movimiento horizontal de un rectángulo

Como ejemplo de **animación**, haremos que un **rectángulo rojo** se mueva hacia la derecha, con una cierta velocidad al apretar el **botón de start**. Al llegar al final, el objeto vuelve a su posición inicial

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S06-Audio-video/anim-01.gif)

El **fichero HTML** es este:

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Animación 1</title>
    <link rel="stylesheet" href="anim-01.css">
    <script src="anim-01.js" defer></script>
  </head>
  <body>
    <h2>canvas</h2>
    <canvas id="canvas"></canvas>
    <br>
    <button id="start">Go!</button>
  </body>
</html>
```
En el programa en **javascript** se define el objeto "objeto", que es el elemento que se quiere animar. Entre sus propiedades está su posición (x,y) y su velocidad. Se han definido **4 métodos**: para inicializarlo (init), dibujarlo (draw), actualizar su posición (update) y volver a su posición inicial (reset)

Además se ha definido otro objeto: el **tablero**. Es el que contiene el **canvas**, el **botón de start** y el **temporizador**. Una vez definidos los objetos, se inicializan, invocando a sus métodos **init()** y se **dibuja el objeto** en su posición inicial

```javascript

//-- Objeto a mover
var objeto = {
  x : 10,   //-- Coordenada x
  y : 40,   //-- Coordenada y
  vx: 4,    //-- Velocidad en x
  ctx : null,  //-- Contexto
  done: false, //-- Si el objeto ha llegado al final

  //-- Inicializar el objeto
  init : function (ctx) {
    this.ctx = ctx;
  },

  //-- Dibujar el objeto
  draw : function () {
    this.ctx.fillStyle = 'red';
    this.ctx.fillRect(this.x, this.y, 20, 20)
    this.ctx.strokeRect(this.x, this.y, 20, 20)
  },

  //-- Actualizar la posicion del objeto y redibujar
  update : function () {
    this.x += this.vx;
    if (this.x > (tablero.canvas.width - 30))
      this.done = true;
    this.draw()
  },

  //-- Objeto a su estado inicial
  reset : function () {
    this.x = 10;
    this.done = false;
  }
}

//-- Objeto tablero
var tablero = {
  canvas : document.getElementById("canvas"),
  start : document.getElementById("start"),
  ctx : null,
  timer : null,

  //-- Actualizar el tablero
  update : function () {
    this.clear();
    objeto.update();

    //-- Si objeto ha llegado al fial
    if (objeto.done) {

      //-- Eliminar el timer
      clearInterval(this.timer);
      this.timer = null;

      //-- Resetea objeto
      objeto.reset();

      //-- Borrar tablero
      this.clear();

      //-- Dibujar objeto en el origen
      objeto.draw();

    }
  },

  //-- Borrar el tablero
  clear : function () {
    this.ctx.clearRect(0, 0, this.canvas.width, this.canvas.height);
  },

  //-- Inicializar el tablero
  init : function () {
    this.ctx = this.canvas.getContext("2d");
    this.canvas.width = 300;
    this.canvas.height = 100;

    //-- Cuando se pulsa el botón de start
    //-- se actualiza el tablero cada 20ms
    this.start.onclick = () => {
      if (!this.timer) {
        this.timer = setInterval(()=>{tablero.update()},20);
      }
    }
  },

}

//-- Inicializar tablero
tablero.init()

//-- Inicializar el objeto
objeto.init(tablero.ctx)

//-- Dibujar el objeto
objeto.draw()

```
Al apretar el **botón de start** se desencadena todo el proceso: se **activa** el temporizador que invoca a la función **update()** del tablero cada **20ms**. Esta función **borra el canvas**, **actualiza** la posición del objeto y lo **dibuja**. También comprueba si el objeto ha llegado al **final**. Si es así se inicializa y se elimina el temporizador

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



# El rincón Friki

TODO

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
