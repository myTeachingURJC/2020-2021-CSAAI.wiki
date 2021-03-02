![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L02/Portada/Portada.png)

# Sesión Laboratorio 4: Práctica 1-3

* **Tiempo**: 2h
* **Fecha**: Jueves, 4 de Marzo de 2021
* **Objetivos de la sesión**:
  * Practicar con CSS y Visual Code
  * Manejar el editor de estilos del navegador
  * Aplicar estilos al CV

## Contenido

* [Introducción](#introducci%C3%B3n)  
* [Hola mundo con estilo desde VSCode](#hola-mundo-con-estilo-desde-vscode)  
* [Modificando el fichero css y viendo los cambios](#modificando-el-fichero-css-y-viendo-los-cambios)  
* [Usando el editor de estilos del navegador](#usando-el-editor-de-estilos-del-navegador)

---------------
* [¡A practicar!](#a-practicar)
* [Actividades NO guiadas](#actividades-no-guiadas)
* [Resumen de tareas a realizar](#resumen-de-tareas-a-realizar)  
* [Conclusiones](#conclusiones)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Introducción

Para dar estilo a nuestras páginas HTML tenemos que crear archivos CSS. Utilizaremos el **VScode** para crearlos y realizar las previsualizaciones. Al crear los archivos CSS tenemos disponible la lista de **todas las propiedades**, con **autocompletado**, lo que nos ayudará mucho

## "Hola mundo" con estilo, desde VSCode

Empezamos escribiendo el **fichero HTML hola mundo**, que ya conocemos. Colocamos un **encabezado H1** y un **párrafo**. Crea la **carpeta S3** dentro de la **carpeta P1** de tu repositorio de prácticas. Llama a este archivo **test-01.html**

```html
<!DOCTYPE html>
<html>

<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Test 01</title>
</head>

<body>
    <h1>Encabezado H1</h1>
    <p>Esto es un párrafo</p>
</body>

</html>
```

Como no hemos definido estilo todavía, al previsualizarlo lo veremos en los **colores por defecto**. En mi caso como tengo el **tema oscuro** se verá en **letras blancas** sobre **fondo negro**, pero en el **navegador** se en **letras negras** sobre **fondo blanco**

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/css-01.png)

Vamos a crear el fichero **test-01.css** que contendrá el **estilo**. Creamos un **fichero nuevo** y lo guardamos como test-01.css. Aprovechamos para poner **comentarios**. En **CSS** se ponen igual que en el **lenguaje C**, comenzando por `/*` y terminando con `*\`

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/css-02.png)

Comenzaremos cambiando el **color del fondo** de la página. Para ello tenemos que asignar un valor a la propiedad **background-color** del **cuerpo** (body). Esta es la **regla**:

```css
body {
  background-color: lightblue;
}
```

Empezamos escribiendo **body**. Antes de terminar nos aparece las sugerencias. La primera es la etiqueta **body**. Es lo que queremos

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/css-03.png)

Le damos al **TAB** y se nos autocompleta. No añade nada más. Al poner la primera llave (**{**) automáticamente nos aparecerá la **llave de cierre** y el cursor se situará entre ellas:

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/css-04.png)

**Pulsamos Enter**. El cursor pasa a la siguiente línea y aplica **automáticamente** un **indentado**. Comenzamos a escribir la **propiedad background-color**, en cuanto hemos escrito las primeras letras nos aparecen las **sugerencias**:

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/css-05.png)

Pulsamos **TAB**. Se coloca automáticamente el carácter `:` y nos aparecen la lista de posibles valores para esta propiedad

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/css-06.png)

Vamos a poner el color **lightblue**. Empezamos a escribirlo hasta que nos aparezca el color en la **primera opción** de las opciones

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/css-07.png)

Pulsamos el **TAB** para que se autocomplete 

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/css-08.png)

Añadimos otra propiedad: **color**, para establecer el color de las letras del cuerpo a azul. Repetimos la operación anterior, pero con el nuevo atributo y su valor

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/css-09.png)

En esta **animación** se muestra el proceso completo

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/css-10.gif)

El siguiente paso es **ligar** este **fichero de estilo** con el **docuento HTML**. Nos vamos al fichero HTML y dentro de la **cabeza** escribimos **link**

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/css-11.png)

Seleccionamos la opción que pone **link:css**

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/css-12.png)

y el cursor se coloca en el **atributo href**. Escribimos el nombre del fichero de estilo: **test-01.css**, le damos al **TAB** y guardamos el fichero

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/css-13.png)

Ahora, con el **fichero html seleccionado** en el editor, le damos a la opción de **previsualización** y veremos cómo nos aparece la página hola mundo con el **fondo cambiado**

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/css-14.png)

¡Hemos aplicado nuestro primer estilo! 🙂

Comprueba que también te funciona correctamente en el navegdor en tu ordenador:

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/css-15.png)

Luego **súbelo** al repositorio remoto y visualízalo como **página web**. Ahora lo podrás ver también desde el **teléfono móvil**

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/css-16.jpg)


## Modificando el fichero css y viendo los cambios

Ahora **activamos** en el editor el fichero css. Vamos a cambiar la **propiedad** de **color** del **encabezado H1**, para que en vez de negro, salga en blanco

Añadimos una **nueva regla**:

```css
h1  {
  color: white;
}
```

Guardamos el fichero (recuerda que se guarda muy fácilmente con el atajo **Control-S**). La previsualización todavía NO se actualiza

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/css-16.png)

Vamos a la pestaña del fichero test-01.html y lo guardamos (o pulsamos **Control-S**). Ahora ya sí que se **actualiza**

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/css-18.png)

En esta **animación** lo podemos ver:

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/css-17.gif)

## Usando el editor de estilos del navegador

Los navegadores integran herramientas para **trabajar con ficheros HTML** y para **examinar** y **editar el estilo**. Vamos a comprobarlo. Abrimos el fichero **box-test7.html** que contiene la última versión del ejemplo del modelo de cajas que usamos en la [sesión de teoría](https://github.com/myTeachingURJC/2020-2021-CSAAI/wiki/S3:-CSS#modelo-de-caja). Se reproducen aquí el fichero **html** y el **css**

* Fichero **box-test7**.html:

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Modelo de caja del párrafo</title>
    <link rel="stylesheet" type="text/css" href="box-test7.css">
  </head>
  <body>
  <p>Estudiando el modelo de caja de un párrafo</p>
  <p>Este es otro párrafo, que se coloca debajo del anterior</p>
  </body>
</html>
```
* Fichero: **box-test7.css**:

```css
/* Propiedades de la caja del cuerpo */
body {
  padding: 5px;  /* relleno */
  margin: 10px;  /* Margen */
  border: solid;
  border-color: red;
}

/*  Propiedades de la caja del párrafo */
p {
  margin: 10px;
  padding: 10px; /* Relleno */
  border:solid;
  border-color: blue;
}
```

Al abrilo en el **navegador** queda así:

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L04/box-01.png)

Entramos en el menú **Web developer** y pinchamos en **Inspector**

-------------------------------------------------------------------------------------------------

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/firefox-01.png)

Pinchamos en el botón del menú de la parte superior derecha y en la ventana que se despliega seleccionamos la opción de **Web developer**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/firefox-02.png)

Y ahora pinchamos en **Inspector**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/firefox-03.png)

Nos aparece un **panel inferior** con las **herramientas de desarrollo**. A mi particularmente me gusta más tener este panel en **la zona de la derecha**. Para **moverlo** hay que apretar en el **botón** que tiene **los tres puntos**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/firefox-04.png)

Y en la nueva ventana pinchamos en **Dock to right**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/firefox-05.png)

Ahora ya nos aparece en la derecha. Fíjate que la pestaña que está activa es al del **Inspector**. Debajo vemos el código HTML y tenemos **seleccionada** la **etiqueta body**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/firefox-06.png)

En la parte **inferior derecha** nos aparece el **modelo de caja** del elemento seleccionado, en este caso el **cuerpo**. Vemos que el **margen** vale **5**, y está dibujado en amarillo. Si pasamos el ratón por esa zona veremos **resaltado** el margen en la página web

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/firefox-07.png)

Lo mismo con el **borde** del cuerpo. Si ponemos el ratón encima, se resalta en la página web. Vemos que el borde tiene un **ancho** de **3 píxeles**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/firefox-08.png)

Repetimos para el **relleno** del cuerpo, que es de **10 píxeles**. Ponemos el ratón encima y vemos el resaltado

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/firefox-09.png)

En esta **animación** lo vemos en acción

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/firefox-10.gif)

Si colocamos el cursor en el panel de la izquierda del modelo de caja vemos la regla que se está aplicando al estilo del cuerpo. Podemos **activar** y **desactivar** las **asignación** a las propiedades, así como cambiar sus valores

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/firefox-11.png)

**Desactivamos** el **borde del cuerpo**, pinchando en la **casilla de verificación** correspondiente

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/firefox-12.png)

También podemos **editar** el **código css** desde el navegador. Para ello pinchamos en la pestaña **Style Editor**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/firefox-13.png)

Se nos abre un editor donde vemos el css. La **línea 6** está **comentada**: es porque hemos **deshabilitado** el borde del cuerpo anteriormente

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/firefox-14.png)

**Modificamos** el **color** del borde los párrafos. Lo ponemos por ejemplo en **verde**, cambiando la propiedad **border-color** directamente en el css. Vemos cómo cambia en el navegador

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/firefox-15.png)

Ahora lo grabamos, pinchando en **Save**, y comprobamos que también se nos actualiza en el **Atom**. Si pulsamos **Control-S** se actuliza el previsualizador

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/firefox-16.png)

De esta forma podemos trabajar en **paralelo** con el **Atom** y el **navegador**

## Actividades NO guiadas

Continua con la creación de tu CV. Ya tienes todos los ingredientes. Tienes esta semana para terminar la práctica 1





-------------------------------------------------------------------------------

## ¡A practicar!

Para **practicar** con las **etiquetas HTML** haz desde cero los ejemplos mostrados en la [sesión 2 de teoría](https://github.com/myTeachingURJC/2020-2021-CSAAI/wiki/S2:-HTML). Guárdalos en **ficheros independientes** y sitúalos en el **directorio P1/S2** de tus prácticas. Comprueba su funcionamiento con la **previsualización** de VSCode y **súbelos** al repositorio

Comprueba que se ven correctamente tanto desde el **ordenador** como desde tu **teléfono móvil**

Haz una **página índice** de todos los ejemplos y guárdala en el fichero **P1/S2/index.html**. Esta página debe tener una lista ordenada con los enlaces a todos los ejemplos

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L03/html-index-01.png)

Esta página te permitirá probar fácilmente los ejemplos tanto desde el ordenador como desde el móvil. Así es como se ve en un teléfono móvil:

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L03/html-index-02.png)

Continua con tu **práctica del CV**. Todavía no sabemos cómo darle estilo, pero ya puede añadir imágenes y estructura


## Resumen de tareas a realizar

- [ ] Haz los ejemplos de la [sesión de teoría](https://github.com/myTeachingURJC/2020-2021-CSAAI/wiki/S2:-HTML) en P1/S2
- [ ] Súbelos al repo y compruébalos desde el ordenador y el teléfono móvil
- [ ] Crea una página índice con enlaces a todos los ejemplos: P1/S2/index.html
- [ ] Continua trabajando en tu práctica del CV

## Conclusiones

Ya sabemos utilizar las **etiquetas básicas** de HTML y poner **enlaces** entre las páginas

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
