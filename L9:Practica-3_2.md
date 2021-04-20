![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L08/Portada/Portada.png)

# Sesión Laboratorio 9: Práctica 3-2

* **Tiempo**: 2h
* **Fecha**: Martes, 20 de Abril de 2021
* **Objetivos de la sesión**:
  * Añadir movimiento de la raqueta con las teclas
  * Añadir sonidos del rebote de la pelota en la raqueta y las paredes

## Contenido

* [Introducción](#introducci%C3%B3n)
* TODO
* [¡A practicar!](#a-practicar)
* [Resumen de tareas a realizar](#resumen-de-tareas-a-realizar)  
* [Conclusiones](#conclusiones)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Introducción

Continuamos con el video juego retro: El Breakout. El objetivo de esta sesión de laboratorio es que implementes el **control de la raqueta mediante teclas**, y añadas **sonidos** cuando la pelota choca contra la raqueta y las paredes. Al cargar el juego no habrá bola en juego, pero ya se debe pintar el escenario (puntuaciones, ladrillos, etc...). La raqueta se puede controlar con las teclas

Al apretar la tecla 'S' (start) aparece una nueva bola y comienza la partida. Aunque haya ladrillos, de momento la bola los atravesará (en la próxima sesión implementaremos la destrucción de los ladrillos). De momento nos centraremos en que nos funcione como un juego **del frontón**

Si la bola llega a la parte inferior y no le damos con la raqueta habremos perdido el punto y se nos resta una vida. El juego se queda esperando a que nuevamente pulsemos la tecla de Start

## ¡A practicar!


### Ejercicio 1: Escenario

Implementa funciones para dibujar el escenario: Los puntos, las vidas, los ladrillos, la raqueta, la bola... Así te harás una idea de cómo va quedando y practicarás con el canvas

### Ejercicio 2: Bola rebotando

En este escenario inicial, implementa la animación de una bola que rebote en las paredes. De momento haz que sólo rebote en las paredes límites del juego (ni en los ladrillos ni en la raqueta)

### Ejercicio 3: Saque con un botón de start

Añade un botón de saque que inicie el movimiento de la bola y elimina el rebote en la parte inferior. Puedes hacer que inicialmente la bola arranque hacia arriba. Cuando la bola alcance la parte inferior se vuelve al punto inicial: hasta que no se pulse el botón no se lanza la siguiente bola. Piensa en cómo programar este comportamiento

### Ejercicio 4: Botones de movimiento de la raqueta

Añade un par de botones que te permitan mover la raqueta con ellos (más adelante lo moveremos con las teclas, pero de momento hazlo con los botones que ya sabes manejar). ¿Eres capaz de implementar el rebote de la bola en la raqueta? ¡Inténtalo! ¡Piénsalo!

### Ejercicio 5: Contador de vidas

Modifica el ejemplo anterior para que cada vez que la bola rebase la parte inferior se decremente el contador de vidas en 1, y se dibuje en la pantalla 

## Resumen de tareas a realizar

- [ ] Haz los ejemplos de la [Sesión 6 de Teoría: Animaciones 2D](https://github.com/myTeachingURJC/2020-2021-CSAAI/wiki/S6:-Animaciones-2D) en P3/S6
- [ ] Súbelos al repo y compruébalos desde el ordenador y el teléfono móvil
- [ ] Haz los ejercicios del 1 al 5 propuestos en esta sesión (L8). Súbelos con los nombres que quieras al directorio P3/L8
- [ ] Con lo que llevas hecho, piensa cómo podrías implementar las partes que quedan del juego


## Conclusiones

Ya sabemos **hacer animaciones** en javascript, y tenemos una ligera idea de cómo usarlas para crear un juego sencillo. Pintar en el canvas ya no tiene secretos...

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
