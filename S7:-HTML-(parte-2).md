![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/S07/Portada/Portada.png)

# Sesión 7: HTML (Parte 2)

* **Tiempo**: 2h (50 + 50min)
* **Fecha**: Martes, 15-Abril-2021 
* **Objetivos de la sesión**:
  * TODO

## Contenido

* [Introducción](#introducci%C3%B3n)  
* [Elementos de interfaz con usuario](#elementos-de-interfaz-con-usuario)
* [El Rincón Friki](#el-rinc%C3%B3n-friki)
* [Autor](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Introducción

En esta sesión veremos **más elementos de HTML** y ejemplos de **cómo usarlos desde Javascript**: elementos para interfaces de control (checkboxes, sliders, teclas...), gráficos en **formato vectorial** (SVG) y reproduccion de **Audio** y **vídeo**

## Elementos de interfaz con usuario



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
