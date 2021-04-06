![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L08/Portada/Portada.png)

# Sesión Laboratorio 8: Práctica 3-1

* **Tiempo**: 2h
* **Fecha**: Jueves, 8 de Marzo de 2021
* **Objetivos de la sesión**:
  * Enunciado de la práctica 3
  * Practicar con las animaciones: bola rebotando

## Contenido

* [Introducción](#introducci%C3%B3n)
* [Enunciado de la práctica 3 (ESPECIFICACIONES)](#enunciado-de-la-pr%C3%A1ctica-3-especificaciones)  
  * [Mejoras](#mejoras)  
* [Comprobando elementos en la consola](#comprobando-elementos-en-la-consola)  
* [Usando el depurador del navegador](#usando-el-depurador-del-navegador)  
* [¡A practicar!](#a-practicar)
* [Resumen de tareas a realizar](#resumen-de-tareas-a-realizar)  
* [Conclusiones](#conclusiones)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Introducción

Para practicar la **generación de animaciones** vamos a implementar un videojuego retro sencillo: una versión del [Breakout](https://en.wikipedia.org/wiki/Breakout_(video_game)), creado por Atari en 1976

En [este vídeo de youtube](https://www.youtube.com/watch?v=hW7Sg5pXAok) puedes ver en funcionamiento el juego original. Está influenciado por el [Pong](https://es.wikipedia.org/wiki/Pong), uno de los primeros videojuegos

[![Click to see the youtube video](http://img.youtube.com/vi/hW7Sg5pXAok/0.jpg)](https://www.youtube.com/watch?v=hW7Sg5pXAok)

El juegador mueve una **raqueta** horizontalmente, que golpea una **pelota** que rebota en las paredes y rompe unos **ladrillos** situados en la parte superior

## Enunciado de la Práctica 3 (ESPECIFICACIONES)

Programar en **javascript**, en el navegador, una versión del juego retro **Breakout**. La raqueta se debe mover con las **flechas** del teclado. Al apretar la **tecla espacio** aparecerá la pelota y comenzará la partida. En esta **versión básica** el ángulo de rebote de la pelota sobre la raqueta se puede dejar constante (por ejemplo a 45 grados)

Deberá haber al menos **9 columnas** de ladrillos, de al menos **5 filas** cada una (un mínimo de 45 ladrillos). La puntuación de cada ladrillo será de 1 (en este versión básica). Se dispondrá en total de 3 vidas. Cada vez que no se consiga golpear la bola el jugador perderá una vida. En la parte superior debe figurar la puntuación y el número de vidas que quedan

En esta versión básica, no hace falta que tenga sonido

Deberás incluir en el fichero **README.md** de la práctica 3 un **manual de usuario básico** indicando el funcionamiento de tu juego e **indicando explícitamente** las **mejoras** que has introducido

El juego deberá está accesible desde la URL: **https://TU-USUARIO-GITHUB.github.io/2020-2021-CSAAI-Practicas/P3/** 

### Mejoras

Puedes introducir las mejoras adicionales que consideres necesarias. Algunas propuestas de mejora son:

* Añadir los sonidos de rebote de la bola y la destrucción de los ladrillos
* Puntuación variable de los ladrillos: Los situados más arriba tendrán puntuaciones mayores que los de las primeras filas
* Cambio del ángulo de rebote: posibilidad de que la pelota salga de la raqueta con un ángulo diferente al de entrada, dependiendo de la parte de la raqueta en la que choque o de la velocidad vertical de la raqueta
* Velocidad y ángulo aleatorios de la bola en el saque: Al sacar, tanto el ángulo como la velocidad de la bola serán aleatorios (dentro de un rango), haciendo el saque más impredecible
* Añadir un cronómetro de la duración del juego: Al sacar se pone en marcha. Con cada vida perdida se para
* ¿Se te ocurren otras mejoras? ¡Adelante! ¡Usa tu creatividad para añadir nuevas funcionalidades a tu juego retro!

## ¡A practicar!

-----

Para practicar con **Javascript** haz desde cero los ejemplos mostrados en la [sesión 4 de teoría](https://github.com/myTeachingURJC/2020-2021-CSAAI/wiki/S4:-Javascript). Guárdalos en **ficheros independientes** y sitúalos en el **directorio P2/S4** de tus prácticas. Comprueba su funcionamiento y estúdialos. **Súbelos** al repositorio

Comprueba también el ejemplo 10 mostrado en esta sesión y practica con el depurador

Para seguir avanzando se proponen los siguientes **ejercicios**:

### Ejercicio 1: Botón

Coloca un botón y haz que se imprima un mensaje en la consola cada vez que se pulse

### Ejercicio 2: Botón y párrafo

Modifica el programa anterior para que se imprima un mensaje en un párrafo HTML

### Ejercicio 3: Botón y dígito 1

Modifica el programa anterior para que se añada un '1' al final del párrafo cada vez que se pulse el botón

### Ejercicio 4: Botón y dígito 2

Coloca otro botón y haz que se añada otro número diferente al pulsarlo (por ejemplo el 2). 

Esto todavía no es una calculadora, pero se va acercando 🙂

## Resumen de tareas a realizar

- [ ] Haz los ejemplos de la [sesión 4 de teoría](https://github.com/myTeachingURJC/2020-2021-CSAAI/wiki/S4:-Javascript) en P2/S4
- [ ] Súbelos al repo y compruébalos desde el ordenador y el teléfono móvil
- [ ] Haz el ejemplo 10
- [ ] Haz los ejercicios del 1 al 4 propuestos en la práctica
- [ ] Con lo que llevas hecho, piensa cómo podrías hacer una calculadora


## Conclusiones

Ya sabemos **ejecutar** nuestros primeros **programas en Javascript** y cómo mostrar información en la consola. Sabemos cómo añadir texto y cómo depurar los programas. Y también hemos aprendido a reaccionar al evento de **onclick**

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/logos-urjc-gsyc-peloto-jderobot.png)

# Creditos

* Creado a partir del contenido generado por el profesor [Jose María Cañas](https://gsyc.urjc.es/jmplaza/)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)
