![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L05/Portada/Portada.png)

# Sesión Laboratorio 5: Práctica 2-1

* **Tiempo**: 2h
* **Fecha**: Martes, 16 de Marzo de 2021
* **Objetivos de la sesión**:
  * Enunciado de la práctica 2
  * TODO

## Contenido

* [Introducción](#introducci%C3%B3n)
* [Enunciado de la práctica 2 (ESPECIFICACIONES)](#enunciado-de-la-pr%C3%A1ctica-2-especificaciones)  
  * [Mejoras](#mejoras)  
* TODO
* [Actividades NO guiadas](#actividades-no-guiadas)
  * [Prepara la plantilla para tu CV](#prepara-la-plantilla-para-tu-cv)
* [Resumen de tareas a realizar](#resumen-de-tareas-a-realizar)  
* [Conclusiones](#conclusiones)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Introducción

Vamos a practicar la creación de **páginas web interactivas** programando una **calculadora en Javascript**

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L05/Images/Intro-01.png)

En esta imagen puedes ver [la calculadora](https://andrealpezr.github.io/2019-2020-CSAAI-Practicas/P2/) creada por [Andres López Recio](Andrea) en el curso 2019-2020. En esta **animación** se muestra su funcionamiento

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L05/Images/Intro-02.gif)

## Enunciado de la Práctica 2 (ESPECIFICACIONES)

Programar una **calculadora** en Javascript. Para la interfaz se usará un fichero **HTML** y otro de estilo **CSS**, y el código **Javascript** estará en otro fichero separado. La calculadora tendrá **botones** para introducir los dígitos 0,1...9, un **display** donde se muestra lo introducido, los botones para realizar las operaciones: **suma**, **resta**, **producto** y **división**, y el **botón de =** para **calcular** el resultado. Deberá haber un botón de **AC** para llevar la calculadora al **estado inicial** (Reset). Habrá un **botón de DEL** para borrar el último carácter introducido

La calculadora deberá disponer de un controlador básico que **impida introducir expresiones erroneas** como por ejemplo "1++2". Todas las expresiones a calcular deberán ser de la forma <Número> <Operador> <Número>. El controlador se encargará de no permitir que se introduzcan otras expresiones. 

Deberás incluir en el fichero **README.md** de la práctica 2 un **manual de usuario básico** indicando el funcionamiento de tu calculadora e indicando explícitamente las mejoras que has introducido

### Mejoras

Puedes introducir las mejoras adicionales que consideres necesarias. Algunas propuestas de mejora son:

* **Botones de cambio de base** para realizar operaciones con números en binario, en hexadecimal o ambos**
* **Creación del teclado** directamente desde javascript, insertando las teclas en el DOM (en vez de tenerlas definidas en el HTHML)


-------------------------------------------


Crea tu currículum (o falso currículum) utilizando **HTML5** y **CSS3**. Debe ser una **página estática** alojada en tu **repositorio de Github**, configurado como **página web** (github pages). Debe estar accesible en la URL: **https://TU-USUARIO.github.io/2020-2021-CSAAI-Practicas/P1/**

La página **deberá contener**, al menos, los siguientes elementos:

* Contenedores genéricos (div)
* Una imagen
* Hoja de estilo en fichero separado
* Lista de elementos
* La información del CV: formación académica, experiencia laboral, contacto, sobre mí...
* **Comentarios**: tanto en el fichero HTML como en el CSS, con explicaciones adecuadas

## Github pages

Para que nuestras páginas sean **visibles** en internet deben estar alojadas en un **servidor web**. Github nos permite **configurar** nuestros repositorios para que los ficheros que tenemos en ellos estén **accesibles via web**

Nos metemos en nuestro repositorio de prácticas: **2020-2021-CSAAI-Practicas** y pinchamos en el botón de **Settings**

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L02/gh-pages-01.png)

Desplazamos la pantalla hacia abajo hasta que encontramos el apartado **GitHub Pages**. Buscamos el desplegable que hay debajo de **Source** que por defecto está a **None**

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L02/gh-pages-02.png)

Este botón nos permite **configurar el rep**o como **página web**, indicando la **rama del repositorio** que queremos utilizar como página: Seleccionamos **main**

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L02/gh-pages-03.png)

Tras hacerlo, esto es lo que nos aparece:

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L02/gh-pages-04.png)

Para **completar** la operación pinchamos en el botón de **Save**

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L02/gh-pages-05.png)

Nuestro repo se configura como servidor web y en la parte superior aparece la **URL** donde estará nuestra página web. En mi caso, como soy el usuario Obijuan, la URL generada es esta: <https://obijuan.github.io/2020-2021-CSAAI-Practicas/>

En tu caso la URL será similar, pero con tu **Nombre de usuario** en vez de Obijuan

Inicialmente, como todavía no hemos añadido ninguna página web, github crea una partir del contenido de tu README. Si entras en la nueva URL verás algo como esto:

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L02/gh-pages-06.png)

**NOTA**: La configuración de un repo como página web puede llevar unos minutos. Es posible que al acceder tu URL te salga un mensaje de error diciendo que la **página no existe**. Sólo hay que esperar unos minutos hasta que aparezca (depende de la carga de trabajo que tengan los servidores de github en ese momento)

## La URL principal de tus prácticas

Si has completado el apartado anterior, ya tienes la URL disponible. La denominaremos: **URL de tus prácticas**, que debe tener esta pinta:

> https://TU-USUARIO.github.io/2020-2021-CSAAI-Practicas/

Deberás realizar **dos acciones** con esta URL

### Añadir la URL a la página principal de tu repositorio

Para que la URL de tus prácticas esté **accesible** para tí o cualquier otra persona que visite tu repo, la colocaremos su página principal. Ve a **tu repositorio** y pincha en el **botón de configuración** que está a la derecha de **About**, en la parte superior derecha

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L02/url-01.png)

Te aparecerá una ventana nueva donde deberás introducir la **URL de tus prácticas** en la entrada de texto que pone **Website**

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L02/url-02.png)

Tras apretar el botón verde de **Save changes** aparecerá tu URL en la zona de la derecha, debajo de About. Ahora ya es visible para cualquiera

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L02/url-03.png)

¡¡¡Ya estamos listos para subir nuestras páginas al MUNDO!!! 😀️

### Envíame la URL de tus prácticas por Aula Virtual

**Envíame** la URL de tus prácticas por **Aula Virtual**. Recuerda que esta URL es la que tiene esta sintáxis: 

> https://TU-USUARIO.github.io/2020-2021-CSAAI-Practicas/

## Poniendo en marcha el hola_mundo

El hola_mundo lo escribimos desde cero y lo probamos en local en la sesión anterior: [Escribiendo el homa mundo desde cero](https://github.com/myTeachingURJC/2020-2021-CSAAI/wiki/S1:-Introducci%C3%B3n-a-las-tecnolog%C3%ADas-web#escribiendo-el-hola_mundo-desde-cero)

Deberás guardar este fichero: **hola_mundo.html** en tu repositorio en la **carpeta P1/S1**

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L02/hello-world-01.png)

Una vez subido, ya será accesible como página web. Abre la URL de tu repositorio, y añade al final el recurso al que quieres acceder: P1/S1/hola_mundo.html. La **URL completa** de tu **hola mundo** será:

> https://obijuan.github.io/2020-2021-CSAAI-Practicas/P1/S1/hola_mundo.html

Desde el **navegador** del ordenador verás algo como esto:

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L02/hello-world-02.png)

¡¡Nuestra primera página web ya está en el aire!! 😀️

Si introducimos la URL en el navegador del **teléfono móvil**, ahí también veremos la página, claro

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L02/hello-world-03.png)

Aunque lo veremos con letra muy pequeña, sobre todo si ponemos el móvil en vertical. Por defecto, si no se indica nada, las páginas web están preparadas sólo para verse bien en las pantallas de los ordenadores. Cuando subamos el **hola_mundo2.html** veremos que esto se soluciona

## Herramientas para desarrolladores en el navegador

Los **navegadores** no sólo nos permiten ver las páginas web, sino que vienen con muchísimas **herramientas** integradas para los **desarrolladores** (¡¡nosotros ahora somos desarrollodres web!!)

### Viendo el código html de las páginas

Abrimos la página del hola mundo en el navegador y al pulsar el **botón derecho** vermos que hay una **opción** que pone **View Page Source**

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L02/devel-01.png)

Al seleccionar esta opción, se abre una **pestaña nueva** donde aparece el código original HTML de la página que se está visualizando. En este caso es una paǵina que hemos hecho nosotros, y el código nos es familiar

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L02/devel-02.png)

Esto lo podemos hacer con **cualquier página**. Por ejemplo, con la página de github de nuestro repositorio:

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L02/devel-03.png)

Si miramos sus **fuentes** saldrá algo como esto:

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L02/devel-04.png)

Sale mucho código, y no entendemos casi nada... bueno, algo sí. Hay etiquetas que son iguales que las de nuestro hola mundo, como por ejemplo la primera (DOCTYPE). En general, el **código html** de las páginas será muy **difícil de entender** porque suele estar **generado por las máquinas**. Son **páginas dinámicas** que se generan al vuelo. No están escritas por un humano

### Viendo las peticiones y respuestas del protocolo HTTP

El navegador nos permite **ver** y **analizar** todas las **peticiones** realizadas al **servidor web**, a través del **protocolo HTTP**, así como sus corresponidenets respuestas

Desde el **menú** de la parte superior derecha del **Firefox**, buscamos el submenú **web developer**

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L02/devel-05.png)

Y dentro de este menú buscamo **Network**

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L02/devel-06.png)

Pinchamos en **Network** y se nos abre **una ventana nueva** (o bien nos aparece un panel nuevo abajo o en el lateral, esto según lo tengamos configurado)

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L02/devel-07.png)

Desde esta nueva ventana es donde veremos las peticiones y las respuestas. Pinchamos en el botón **Disable Caché** para que cada vez que recarguemos la página se hagan las peticiones siempre.  Si no la deshabilitamos, las siguientes peticiones no se realizan, porque el archivo a solicitar ya está disponible en la caché

Para **comenzar**, bien pinchamos en el **botón Reload** que aparece en la ventana Network, o bien le damos al **botón de recargar la página**

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L02/devel-08.png)

Vamos a **analizar** los datos que han aparecido. En la parte inferior izquieda vemos que se han hecho **2 solicitudes**. Cada solicitud se corresponde con una **fila de tabla**. Están ordenadas: la primera fila es la primera solicitud, y luego se hace que está debajo

En la **primera solitud** vemos que el navegador le ha pedido al servidor el fichero **hola_mundo.html**. El resultado de la petición se ve en la primera columna: Un código de 200 significa que todo está OK

En la **segunda solitud** vemos que el navegador pide le pide al servidor el fichero [favicon.ico](https://es.wikipedia.org/wiki/Favicon). Se trata de un icono opcional. Si el servidor lo tiene, el navegador lo usa para colocarlo en la pestaña. En esta foto se muestran varias pestañas de mi navegador. Los **favicons** son las imágenes que están en cada **pestaña**, en la parte de la izquierda

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L02/devel-09.png)

La **petición del favicon** es algo que hace **el navegador** por su cuenta. Nosotros NO lo estamos indicando en ningún lugar de nuestro HTML

Si pinchamos en cualquier lugar de la primera petición, se nos despligue en la derecha un panel con mucha más información

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L02/devel-10.png)

En la primera pestaña, **Headers**, vemos todos los **detalles** de las **cabeceras de petición** y **respuesta**. En la parte superior vemos el método usado (GET) y la URL completa del recurso que se solicita

Si examinamos la cabecera de la respuesta, vemos algunos campos de interés:

* **content-encoding**: Me indica que la información que se devuelve (la página html solicitudad) está comprimida con **gzip**
* **content-length**: Indica la cantidad de bytes que se envían en el cuerpo de la respuesta: **238 Bytes**
* **content-type**: Me indica el tipo de información del cuerpo. En este caso se devuelve un **archivo en HTML**, condificado en **UTF-8**

El número total de **bytes transferidos** son de **900**, de los cuales **662 bytes** son de la **cabecera** y **238** de la **página web** (que recordemos que está comprimida con gzip). El **tamaño total** del archivo recibido es de **350 Bytes**

## Hola Mundo 2

Vamos a crear el fichero **hola_mundo2.html** desde el VSCode, pero en vez de escribirlo etiqueta por etiqueta, vamos a usar la plantilla que nos proporciona VSCode. Es la que siempre utilizaremos para comenzar desde 0. Creamos el fichero en la **carpeta P1/S1**

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L02/hello2-01.png)

Pulsamos las teclas `ht` y elegimos la opción **html:5**

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L02/hello2-02.png)

Nos aparecerá una **plantilla completa** con el **esqueleto** del fichero HTML típico. Por defecto el **cursor** se nos coloca en el campo **device-width**. El valor que viene por defecto indica que, en dispositivos móviles, se establezca un ancho en píxeles igual al del dispositivo ([Más información](https://developer.mozilla.org/es/docs/M%C3%B3vil/Viewport_meta_tag))

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L02/hello2-03.png)

Este valor lo dejamos como está. Pulsamos **TAB** y el cursor nos pasa al siguiente parámetro (initial-scale):

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L02/hello2-04.png)

Este parámetro nos indica el estado inicial del zoom en los dispositivos móviles. Lo dejamos a 1.0. Pulsamos **TAB** de nuevo

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L02/hello2-05.png)

Ahora el cursos se nos vuelve al interior de la etiqueta `<title>`. Escribimos el **título**. Por ejemplo: *Hola Mundo 2* y damos de nuevo al **TAB**

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L02/hello2-06.png)

El cursor se nos sitúa entre las etiquetas `<body>` y `</body>`, listos para introducir el contenido. En este **gif animado** se muestra el proceso completo

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L02/hello2-07.gif)

**Completamos** el Hola Mundo 2 añadiendo una **cabecera H1** y un **párrafo**. Lo **subimos** al repositorio

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L02/hello2-08.png)

Ahora vemos la **nueva página web**, que estará situada en esta URL (con tu nombre de usuario en vez del mío): 

> https://obijuan.github.io/2020-2021-CSAAI-Practicas/P1/S1/hola_mundo2.html

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L02/hello2-09.png)

Si la vemos en el **teléfono móvil**, ahora las letras salen más grandes y se ven mejor que en el ejemplo del Hola mundo inicial. Esto es devido a las nuevas etiquetas `<meta>` que se han añadido

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L02/hello2-10.png)

## Actividades NO guiadas

### Prepara la plantilla para tu CV

* Tu CV debe estar en la URL: 

> https://TU-USUARIO.github.io/2020-2021-CSAAI-Practicas/P1/

Cuando no se indica fichero, el servidor web devuelve **index.html**. Por tanto, tu CV debe estar en ese fichero

* Créalo desde 0 (igual que el hola_mundo2.html), para que se vea bien desde el móvil también

* En el cuerpo mete de momento **etiquetas h1** con los diferentes apartados y **etiquetas p** con los párrafos
* Según vayamos aprendiendo html y css, lo vas completando

## Resumen de tareas a realizar

- [ ] **Configura** tu repositorio de prácticas como página web
- [ ] **Añade** la **URL de tus prácticas** en la página principal de tu repo (About)
- [ ] **Envíame** la **URL de tus prácticas** en la entrega que tienes en **Aula virtual**
- [ ] Prueba el ejemplo Hola mundo 1 y déjalo en **P1/S1/hola_mundo.html**
- [ ] Prueba el ejemplo Hola mundo 2 y déjalo en **P1/S1/hola_mundo2.html**
- [ ] Haz la plantilla de tu CV en **P1/index.html**

## Conclusiones

Ya sabemos cómo configurar nuestro repositorio como servidor web, y colocar fichero html para que sean visibles desde cualquier parte de internet. También tenemos lista la plantilla para hacer nuestro CV, según vayamos aprendiendo html y css

¡¡Ya lo tenemos todo listo para empezar nuestro viaje al mundo web!!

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
