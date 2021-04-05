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

-----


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
