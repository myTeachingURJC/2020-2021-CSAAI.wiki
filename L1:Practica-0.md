![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L01/Portada/Portada.png)

# Sesión Laboratorio 1: Práctica 0

* **Tiempo**: 2h
* **Fecha**: Jueves, 11 de Febrero de 2021
* **Objetivos de la sesión**:
  * TODO

## Contenido

* [Introducción](#introducci%C3%B3n)  
* [Herramientas](#herramientas)  
  * [Instalando Git](#instalando-git)
  * [Configurando Git](#configurando-git)  
  * [Instalando VSCode](#instalando-vscode)  
* [Introducción a Github](#introducci%C3%B3n-a-github)  
  * [Un paseo por Github](#un-paseo-por-github)  
  * [Wikis](#wikis)
  * [Descargando un repo completo](#descargando-un-repo-completo)  
* [Empezamos con Github](#empezamos-con-github)  
  * [Paso 1: Crea tu cuenta de Github](#paso-1-crea-tu-cuenta-de-github)  
  * [Paso 2: Envíame tu página principal de Github](#paso-2-env%C3%ADame-tu-p%C3%A1gina-principal-de-github)  
  * [Paso 3: Creando el repositorio de trabajo](#paso-3-creando-el-repositorio-de-trabajo)  
* [VSCode y Github](#vscode-y-github)  
  * [Clonando el repositorio](#clonando-el-repositorio)  
* TODO
* [Ejercicios](#ejercicios)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Introducción

En el Laboratorio de la asignatura **Construcción de Servicios y Aplicaciones Audiovisuales en Internet** aprenderemos a usar las **tecnologías web** del lado del **cliente**: HTML, CSS y Javascript 

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/image-01.png)

## Herramientas

Las **herramientas** que usaremos serán el [navegador Firefox](https://www.mozilla.org/es-ES/firefox/), el [entorno de desarrollo VSCode](https://code.visualstudio.com/) y [Github](https://github.com)

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L01/herramientas-01.png)

### Instalando Git

Para manejar los **repositorios** tenemos que tener **instalada** la herramienta [Git](https://es.wikipedia.org/wiki/Git). Comprueba primero si ya la tienes instalada (seguramente ya la hayas usado en otras prácticas). Abre un **terminal de comandos** (en Linux, Mac o Windows) y escribe ```git --version```:

```
$ git --version
git version 2.25.1
```

Si ya lo tienes instalado, al ejecutar este comando te aparecerá la **versión** (cualquier versión nos servirá. Esta es la que tengo yo instalada en mi equipo). Si no lo tienes instalado te aparecerá un **mensaje de error** diciendo algo así como que **El comando git es incorrecto o no se ah encontrado** 

Para **instalarlo** descarga el instalador desde este enlace: [Instalación de GIT](https://git-scm.com/download) para tu plataforma (Linux, Mac, Linux)

Si estás usando **Ubuntu** o **Debian**, lo puedes **instalar muy fácilmente** con el siguiente comando:

```
sudo apt install git
```

Una vez instalado en tu ordenador, realiza la prueba incial: Ejecuta otra vez el comando ```git --version``` para asegurarnos que está funcionando

### Configurando git

Indicaremos a git el **nombre de tu usuario** en github y la **dirección de correo** que tienes como principal en github. Puedes comprobar si ya lo tienes configura abiendo un terminal y ejecutando el comando: ```git config --global -l```

En mi caso, como ya lo tengo configura, obtengo lo siguiente:

```
$ git config --global -l
user.email=obijuan.cube@gmail.com
user.name=Obijuan
```

Si NO lo tienes configurado deberás **ejecutar estos comandos**, sustituyendo las cadenas **TU_USER** y **TU_MAIL** por tu usuario y tu correo respectivamente

```
$ git config --global user.name TU_USER
$ git config --global user.email TU_MAIL
```

Tras la configuración **vuelve a ejecutar** ```git config --global -l``` para confirmar que ahora ya sí que está todo OK

### Instalando VSCode

El **entorno de desarrollo** que vamos a usar en las prácticas es [VSCode](https://code.visualstudio.com/). Para hacer las prácticas valdría cualquiera, pero uno de los objetivos de las prácticas será que aprendáis a usar este entorno

Se trata de un entorno que es **software libre** y **Multiplataforma**. Esto os permitirá usarlo con cualquier sistema operativo (Linux, Max, Windows) y para cualquier proyecto en cualquier empresa, ya que no necesitaréis ni pedir permiso ni adquirir licencias para usarlo.

Es un IDE que está **muy extendido**, y lo usan **muchos desarrolladores**, por eso es importante que lo conozcáis y lo sepáis manejar

* Entra en la [página principal de VSCODE](https://code.visualstudio.com/)

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/L01/VScode-01.png)

* **Descárgate** el Ejecutable para tu plataforma
* **Instala** el entorno

Si usas **Ubuntu**, lo puedes instalar muy fácilmente desde el menú de **Ubuntu Software** (tienda de aplicaciones). Busca vscode e instálalo

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/L01/VScode-02-ubuntu.png)

* **Arranca VScode**. Te aparecerá una pantalla similar a esta:

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/L01/VScode-03-start.png)

Si pulsas en el **menú Help/About** podrás ver la versión instalada, y el sistema operativo

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/L01/VScode-04-about.png)

La versión que se nos ha instalado es la **1.53**. Utilizaremos **esa o una superior** (hay releases con mucha frecuencia)

## Introducción a Github

Los **proyectos** de programación actuales tienen **miles** de líneas de código hechas por **cientos** de desarrolladores. Necesitamos herramientas potentes para gestionarlos, conocidos como [Sistemas de Contol de versiones](https://es.wikipedia.org/wiki/Control_de_versiones). Los proyectos se almacenan en lo que llamamos [Repositorios](https://es.wikipedia.org/wiki/Repositorio)

Dos de los **sistemas** de control de versiones **más utilizados** son [Github](https://github.com/) y [GitLab](https://gitlab.com/). Ambos están basados en la herramienta libre [Git](https://es.wikipedia.org/wiki/Git), Desarrollada en el 2005 por [Linux Torvalds](https://es.wikipedia.org/wiki/Linus_Torvalds), el creador del [Kernel de Linux](https://en.wikipedia.org/wiki/Linux_kernel)

![](https://github.com/myTeachingURJC/2018-19-PNE/raw/master/wiki/s01_tools/github-logo.png)  
![](https://github.com/myTeachingURJC/2018-19-PNE/raw/master/wiki/s01_tools/GitLab_logo.png)

En esta asignatura nos centramos en el uso de **Github**

### Un paseo por Github

Para familiarizarnos con Github, vamos a dar un paseo y a **cotillear** algunos proyectos. Todos los usuarios de github tenemos una **página principal** donde está reflejada nuestra **actividad**. Yo soy el usuario **Obijuan**, y esta es mi **página en Github**: [https://github.com/obijuan](https://github.com/obijuan)

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/L01/github-01.png)

Según el **tema** que tengas activado, lo verás con **fondo oscuro** (dark theme) o con **fondo claro** (Light theme). En la parte superior, hay una pestaña que pone repositorios. Ahí es donde aparecerán todos los **repositorios**, pero en la página índice que se muestra por defecto aparecen los **repositorios más populares**

Vamos a pinchar en el repositorio que pone [3D-parts](https://github.com/Obijuan/3D-parts). Ese es el que uso para subir los diseños que hago en 3D para imprimirlos con al **impresora 3D**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-02.gif)

Los diseños están metidos cada uno en su **carpeta**. Los repositorios los podemos organizar **como queramos**, con todos los directorios que queramos. En la parte inferior se ven **imágenes** y **texto**. Se corresponden con el contenido del fichero **README.md**, que opcionalmente podemos colocar en cada repositorio o carpeta  

Seguimos cotilleando. Vamos a meternos por ejemplo en la carpeta [2017-10-09-urjc-logo](https://github.com/Obijuan/3D-parts/tree/master/2017-10-09-urjc-logo)

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-03.png)

Vemos que hay **3 ficheros** y **3 carpetas**. Muchos de los ficheros son visibles pinchando directamente en ellos. Por ejemplo, vamos a ver el fichero [Logo_URJC.png](https://github.com/Obijuan/3D-parts/blob/master/2017-10-09-urjc-logo/Logo_URJC.png)

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-04.png)

Como es un **fichero png** (imagen), Github nos lo muestra como imagen. Si queremos **bajarlo**, no hay más que pinchar en el botón superior derecho que dice **Download**

Cualquier fichero lo podemos **bajar** del repositorio, y **NO HACE FALTA ESTAR** registrado

Vamos a **visualizar** este otro fichero [logo-urjc.svg](https://github.com/Obijuan/3D-parts/blob/master/2017-10-09-urjc-logo/logo-urjc.svg). Es un dibujo, en formato en formato vectorial [SVG](https://es.wikipedia.org/wiki/Gr%C3%A1ficos_vectoriales_escalables)

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-05.png)

Como se trata de un **fichero de texto** (el formato .svg es un texto plano), en vez del botón de Download nos pararece **RAW**. Para **descargarlo** no hay más que apretar con el **botón derecho** y seleccionar la opción de "Guardar enlace como" (Save link as)

Si entramos en el directorio **stl** y vemos el fichero [urjc-coin.stl](https://github.com/Obijuan/3D-parts/blob/master/2017-10-09-urjc-logo/stl/urjc-coin.stl), como se trata de un diseño 3D, Github nos lo renderiza y nos permite **rotarlo** y verlo desde **diferentes ángulos**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-06.png)

En esta **animación** vemos un **resumen** de este paseo por el repositorio

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-07.gif)

#### Wikis

Junto a cada **repositorio**, de manera **opcional**, se puede crear una **wiki** para añadir **documentación**, y hacer que la información sea más fácil de mostrar a los usuarios. Así, en el repositorio 3D-parts estamos viendo, tengo puesto un pequeño **índice** con algunas de las **piezas 3D**

Para acceder a la wiki hay que pinchar sobre la **pestaña wiki**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-08.png)

También disponemos de su enlace ([https://github.com/Obijuan/3D-parts/wiki](https://github.com/Obijuan/3D-parts/wiki)) para acceder como si fuese una página web cualquier. Tiene un **aspecto** como el siguiente

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-09.png)

Ahora podemos navegar normalmente. Esta documentación que están leyendo, del Laboratorio de Construcción de Servicios y Aplicaciones Audiovisuales está alojada en una **wiki de Github** :-)

Desde la [wiki de los objetos 3D](https://github.com/Obijuan/3D-parts/wiki), accedemos al [llavero/moneda URJC](https://github.com/Obijuan/3D-parts/wiki/Llavero-moneda-URJC). Es la misma carpeta a la que hemos accedido antes, pero ahora está en una forma más sencilla para su uso

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-10.png)

En esta **animación** damos un **paseo** por la wiki

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-11.gif)

### Descargando un repo completo

Además de bajarte ficheros individuales, puedes **descargarlos todos de golpe**. Vamos a hacer una prueba con este repositorio: [RISC-V-FPGA](https://github.com/Obijuan/RISC-V-FPGA) (No usamos el de 3D-parts porque es muy grande y nos llevaría más tiempo)

Desde la **página principal del repositorio** pinchamos en el botón verde que pone **Clone or Donwload**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-15.png)

En la ventana que se despliga, pinchamos en la parte inferior donde pone **DONWLOAD ZIP**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-16.png)

El navegador nos mostrará la ventana con el **fichero a descargar**. Pinchamos en OK

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-17.png)

El proceso lo vemos en esta **animación**: 

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-18.gif)

En la **carpeta de descargas** tendremos el fichero **RISC-V-FPGA.zip** con todos los ficheros y directorios de ese repositorio. Pero **¡OJO!**. ¡Sólo están los ficheros! Lo que nos hemos bajado **NO es el repositorio**, sino su contenido. Toda la información sobre las versiones y cambios no la tenemos

Este fichero lo **descomprimimos** normalmente y ya tenemos acceso a todos los ficheros y carpetas

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-19.gif)

## ¡Empezamos con Github!

En esta asignatura las prácticas las iréis haciendo en un **repositorio de Github**. En el repositorio de cada uno **quedará constancia** del trabajo realizado y cómo las prácticas se han ido haciendo. Esto me permitirá **auditar** vuestro trabajo y **haceros un seguimiento**

### Paso 1: Crea tu cuenta de Github

Empieza creándote una cuenta en [Github](https://github.com/). Puedes utilizar el **nick** que quieras, y asóciala a la **dirección de correo** que usaste para la **configuración de git**

Una vez creada busca tu **página principal de github**, que tendrá una pinta como esta:

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L01/github-usuario-a-fernandezp.png)

Esta es la página de **Alejandro Fernández Pérez*: [https://github.com/a-fernandezp-2016](https://github.com/a-fernandezp-2016), compañero vuestro de clase de este curso 2020-2021

### Paso 2: Envíame tu página principal de Github

Deberás enviarme la dirección de tu página principal de Github. En el caso de Alejandro, esta dirección es: https://github.com/a-fernandezp-2016

He abierto una tarea en Aula virtual para que hagáis el envío. Ve a la parte de Evaluación y ahí pincha en la tarea **Usuario Github**

Este envío es **importante** para que quede **vinculado** tu usuario de **Aula virtual** con el de **Github**. Tu usuario de Github lo usaré para evaluar tus prácticas

### Paso 3: Creando el repositorio de trabajo

En esta asignatura, las prácticas las guardaréis en un **repositorio de Github**. Lo vamos a crear a partir de un **repositorio plantilla** que ya he configurado yo para vosotros

En este repositorio es donde irás haciendo las prácticas. Lo debes crear a partir de este repositorio **plantilla**: [2020-2021-CSAAI-Practicas](https://github.com/myTeachingURJC/2020-2021-CSAAI-Practicas). Entra en su web y pincha en el botón verde que dice **Use this template**

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L01/github-01-repo-trabajo-1.png)

Están las **carpetas** correspondienes a las **prácticas** a realizar, así como el fichero **README.md**. Para crearos vuestro repositorio de trabajo a partir de este, pinchar en el botón que pone **Use this template**, en verde

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L01/github-01-repo-trabajo-2.png)

Como nombre del repositorio usa el **mismo** de la plantilla: **2020-2021-CSAAI** (¡¡ESPECIFICACIÓN!!). Añade una **descripción** y pincha en el botón verde: **Create Repository from Template**

En unos segundos se te creará un repositorio en **tu cuenta de github** con la estructura del repositorio plantilla

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L01/github-01-repo-trabajo-3.png)

¡Ya tenemos nuestro repo listo para trabajar!

Este será tu **repositorio OFICIAL donde hacer las prácticas**. En tu cuenta de Github puedes tener los repositorios que quieras y puedes hacer todas las pruebas que quieras, pero es en ESTE REPOSITORIO donde deberás desarrollar tus prácticas. Es el que se usará para **tu evaluación**

## VSCode y Github

Nuestro **repositorio de github**, con las prácticas, lo **gestionaremos desde VSCode**. También se podría hacer desde el Atom o bien desde la consola (línea de comandos), pero **aprenderemos a usarlo desde VSCode**

### Clonando el repositorio

El repositorio **2020-2021-CSAAI** está alojado en github, que se encuentra en algún lugar de internet, en una **máquina remota**. Para poder trabajar necesitamos tenerlo en nuestra máquina local. Por ello, la primera operación que hacemos se llama **CLONAR**: Bajar el repositorio del **ordenador remoto** y hacer una **copia local**, en **mi máquina**. Esta es una operación que se hace sólo la primera vez. Una vez clonado no habrá que volver a hacerlo (salvo que cambiemos de máquina local en la que trabajar)

Para clonar el respositorio **necesitamos obtener su URL**. Desde el **navegador**, Nos vamos a la **página principal del repositorio**, que en mi caso sería esta:

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/L01/VScode-05-github-clone-1.png)

(**NOTA**. Asegúrate que es TU REPOSITORIO!!  ¡¡NO CLONES EL MIO!! No hay nada que te impida clonarte mi repo, o el de otro estudiante, pero como NO es tu repositorio, NO tendrás permisos para subir ficheros)


## PENDIENTE!!!!


#### Clonando el repositorio de trabajo

Para trabajar con nuestro repositorio necesitamos tener una copia local en nuestro ordenador. Esta operación se denomina **clonar el repositorio**, y se realiza **sólo una vez** por cada máquina en la que vamos a trabajar

Vamos a aprender a **clonar repositorio**s desde el **Atom**. Lo **abrimos** y nos aseguramos que no hay ningún proyecto anterior abierto. Si hubiese algún proyecto que se haya abierto por defecto, pinchamos en **File/New Windows** para que nos aparezca una nueva **ventana limpia**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-01.png)

Como la acción de clonar no se hace con mucha frecuencia (sólo una vez cada vez que trabajamos en un nuevo proyecto), no está disponible de forma directa en la interfaz de Atom. Para acceder a ella hay que hacerlo a través del panel de comandos. Para ello nos vamos a la opción **View/Toggle command Palette** (Ctrl-shit-P)

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-02.png)

Se nos habre una **ventana nueva** y escribirmos **clone**. Nos aparece en la parte inferior la opción **Github:Clone**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-03.png)

**Pinchamos** sobre esa opción, y nos aparece una nueva ventana

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-04.png)

Tenemos que introducir en la línea superior el **identificador del repositorio** que queremos clonar. Para obtenerlos nos vamos a nuestra página de github y entramos en nuestro repositorio de trabajo, que hemos creado en el apartado anterior. Pinchamos en el botón **Clone or Download** y luego en el botón de la derecha para **copiar** el identificador

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-05.png)

**¡¡Asegúrate que es TU REPOSITORIO!!** (y NO el mío!!!!). Para ilustrar este ejemplo estoy usando el repositorio que he creado en mi cuenta, pero debes usar el tuyo. Lo reconocerás porque comenzará con tu nombre del usuario en github (en vez de Obijuan)

Ahora volvemos al **ATOM** y pegamos el identificador en la casilla **Clone**:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-06.png)

**Asegúrate** otra vez que es el **repo de trabajo correcto**. En vez de Obijuan debe estar **tu usuario de github**. en la parte inferior debe poner el lugar donde quieres que se te clone el repositorio. Por defecto te lo guarda en el **directorio github** en tu carpeta de usuario. Yo lo voy a dejar así, pero pon ahí el directorio que quieras. Luego pincha en **clone**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-07.png)

El contenido del repositorio en github se **copia** a tu **ordenador local** y se abre el proyecto en Atom. En la parte de la izquierda podrás ver todos los ficheros del repositorio. Pero ahora están en tu ordenador

El proceso se resume en esta **animación**:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-08.gif)

¡Enhorabuena! ¡Has clonado tu primer proyecto desde Atom! 🙂

#### Modificando un fichero

Vamos a aprender a **modificar un fichero** y **subir** las modificaciones al repositorio de github. Desde el Atom pinchamos en el fichero **README.md** para abrirlo

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-09.png)

**Añadimos** un texto, por ejemplo "*Esto es una frase añadida al fichero Readme.md*", y **guardamos** el fichero (File/Save o dándole a Ctrl-S)

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-10.png)

Vemos que el nombre del fichero **Readme.md** ha **cambiado de color**. Ahora es **naranja**. Esto nos está indicando que ese fichero se ha **modificado** con respecto a la última versión que tenemos en el repositorio

Para **subir** estos cambios al repositorio, pinchamos en el botón **Git** que se encuentra en la parte inferior derecha del Atom. Esto nos abre un **nuevo panel** que se sitúa en la parte de la derecha

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-11.png)

En este panel nos saldrán todos los ficheros que ha sufrido alguna **modificación**. Nosotros sólo tenemos uno. El siguiente paso es hacer **doble-click** en los **ficheros modificados** que **queremos subir** al repositorio. Al hacerlo, el fichero pasará a la parte inferior del panel

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-12.png)

Ahora escribimos un comentario en la caja que pone **Commit message**. Este comentario es **obligatorio**, o de lo contrario no podremos meter el cambio en el repositorio. Ponemos "Mi primera modificación"

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-13.png)

Y pulsamos el botón **Commit to master**. Esto hará que nuestra modificación **entre en el repositorio.** Pero... **¡Ojo!** Sólo en el **repositorio local**. Todavía **NO** está subido a github

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-14.png)

En la parte inferior derecha, veremos el comentario que hemos introducido. Ahora el fichero Readme.md es la última versión, y por tanto ya **NO aparece en Naranja**. ¡Los cambios están en el repositorio!

El último paso es subirlo a Github. Para ello pinchamos en **botón inferior** que pone **Push(1)**. Este 1 entre paréntesis nos indica que tenemos 1 cambio pendiente de subir al repositorio

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-15.png)

Si es la primera vez que accedemos, nos pedirá el **login** y **password** de Github. El resto de veces ya lo recordará y no tendremos que introducirlo de nuevo

Cuando ha terminado, veremos que el botón inferior ha cambiado el nombre a **Fetch** (Si pone Push es que no ha sido capaz de subirlo)

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-16.png)

Nos vamos a la **web de github** a comprobar si el cambio que hemos hecho está subido

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-17.png)

¡Ya hemos subido a github nuestra primera contribución! 🙂

En esta **animación** se muestra el proceso completo, subiendo **otra modificación**:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-18.gif)

#### Descartando cambios

Imagínate que has hecho **cambios** en un fichero, por ejemplo en el Readme.md, y los has grabado.

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-19.png)

 Pero resulta que te **arrepientes**, y quieres volver a la versión que tenías sin esos cambios. Sólo tienes ir al panel de la derecha, pinchar con el **botón derecho**, y seleccionar **Discard Changes**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-20.png)

Se **recuperará** el fichero tal cual estaba en su **última versión**, antes de la modificación. En esta animación se muestra en funcionamiento

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-21.gif)

#### Añadiendo un fichero

Para meter un **fichero nuevo** en el repositorio, primero lo creamos en **local**. Desde el Atom nos vamos a la opción **File/New File**. Metemos cualquier texto, para probar. Por ejemplo: "Este es un fichero nuevo...." y lo guardamos dentro de la **carpeta P1** como **test2.txt**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-22.png)

El fichero nuevo nos aparece en **color Verde**. Esto es para indicar que se trata de un fichero que **NO ESTÁ en el repositorio**. Para subirlo hacemos lo mismo: Hacemos **doble click** en su nombre (en el panel de la derecha) y nos pasa a la zona inferior

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-23.png)

Ahora añadimos un **comentario** y pinchamos en **commit to master** 

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-24.png)

Ahora el fichero **test2.txt** aparece con el **mismo color** que el resto de ficheros del repositorio. Por último, pinchamos en **Push** para subirlo a Github. Nos conectamos a la web para comprobarlo:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-25.png)

¡Hemos añadido nuestro primer fichero! 🙂

### Visualizando un fichero HTML

Las **páginas web** están en **ficheros HTML**. Todavía no sabemos crearlos, pero en el directorio P1 hay uno de ejemplo, muy simple: index.html. Si desde el Atom pinchamos en este fichero, se nos abrirá. Los **elementos HTML** aparecerán **resaltados**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-26.png)

Los ficheros HTML los podemos visualizar directamente desde el Atom. Para ello es necesario instalar la extensión **Atom-html-previw**. Para ello pichamos en **Edit/Preferences**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-27.png)

Pinchamos en la parte inferior donde pone **install** y en la caja de búsqueda escribimos "atom-html"

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-28.png)

Buscamos la extensión llamada **atom-html-preview** y pinchamos en **Install**. Al cabo de unos segundos la tendremos instalada 

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-29.png)

**Cerramos** la pestaña de **Settings** y le damos a la opción **Packages/Preview HTML/Enbable Preview**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-30.png)

Nos aparecerá un **panel nuevo** en la derecha con la **página web** renderizada

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-31.png)

Otra forma de visualizar las páginas web es desde el **gestor de archivos**. Nos vamos a la carpeta P1 y hacemos doble click en el fichero **index.html**. Se nos abrirá directamente en el navegador

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-32.gif)

### Configurar el repositorio como página web

Las **páginas web** que hagamos queremos que sean públicas, y accesibles desde cualquier parte, como cualquier otra web. Para eso tenemos que meterlas en un **servidor web**. Github permite **configurar los repositorios** para se sean páginas webs, y que estén accesible

Para hacerlo vete a tu **repositorio de trabajo** en github y pincha en la opción de Settings que se encuentra en la derecha:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-33.png)

Cambia la opción debajo de Source. Inicialmente está a **None**.  Selecciona **Master branch** y Pulsa **SAVE**

Aparecerá el enlace de la página asociada a tu repositorio:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-34.png)

El enlace de este ejemplo es: https://obijuan.github.io/2019-2020-CSAAI-Practicas/

Para **visualizar la página web** añade al final **P1/index.htm**l. Obtendrás una dirección como esta, pero con tu nombre de usuario en vez de obijuan:  [https://obijuan.github.io/2019-2020-CSAAI-Practicas/P1/index.html](https://obijuan.github.io/2019-2020-CSAAI-Practicas/P1/index.html)

Si pones ese **enlace en el navegador**, verás la **página web**:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-35.png)

¡La página web está en el aire! ¡Cualquier puede acceder a ella! 🙂

## Actividades NO guiadas

Para manejar **VSCode** y **Github** con solturas necesitas "horas de vuelo". La única forma de interiorizar el **flujo de trabajo** y aprender a usar las herramientas es **practicando**. No hay otro secreto. Cuanto más practiques mejor. Además de los ejercicios de esta asignatura, te recomiendo que te crees **tus propios repositorios** para practicar. Haz tus propios proyectos y súbelos a github. Practica con ellos usando VSCode

Estos ejercicios hazlos dentro de la **carpeta P0** de tu repositorio **2020-2021-LTAW-PRACTICAS**

### Ejercicio 1

* a) Crea los ficheros de texto **prueba1.txt**, **prueba2.txt**, **prueba3.txt** y **prueba4.txt** desde el VSCode. Mete en cada uno de ellos un texto cualquiera, de la longitud que quieras

* b) Haz un único commit añadiendo estos 4 ficheros

* c) Sincroniza el repositorio  y comprueba que los 4 ficheros se han subido, y que efectivamente todos forman parte de un único commit

### Ejercicio 2

Sube estas dos imágenes al repositorio, cada una con su propio commit:

* a)  Imagen: [Ejercicio2-img1.gif](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/L01/Ejercicio2-img1.gif)
* b)  Imagen: [Ejercicio2-img2.jpg](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/L01/Ejercicio2-img2.jpg)

### Ejercicio 3

* a) Elimina el fichero prueba4.txt del repositorio, que añadiste en el ejercicio 1
* b) **Mover un fichero** de una carpeta a otra implica dos operaciones: una de **eliminación** y otra de **añadir un fichero nuevo**. Mueve los ficheros **prueba1.txt**, **prueba2.txt** y **prueba3.txt** a la **carpeta Prueba **que deberás crear dentro de P0
  * Consejo: Crea primero el directorio Prueba (Los directorios sueltos, sin ficheros dentro, no son elementos que se puedan subir al repositorio). Mueve los ficheos al nuevo directorio, desde el navegador de archivos. Acepta los cambios en VSCode, haz el commit y luego el push

### Ejercicio 4

* a) Añade en el fichero README.md de la carpeta P0 la siguiente línea al final:

```
![](Ejercicio2-img1.gif)
``` 
(El nombre del fichero debe ser el mismo que el del ejercicio 2)

* b) Haz el commit y súbelo al repositorio

* c) Entra en tu repositorio remoto de github con el navegador, y ve hasta la carpeta P0. Observa lo que ha ocurrido...


## Ejercicios

Como **ejercicios** para practicar haz lo siguiente:

1. **Modifica** el texto de la mini-página web por otro. **Visualiza** la página en local para comprobar que ha cambiado
2. **Súbe el nuevo fichero index.html** al repositorio. **Comprueba** que la Web se ha modificado (A veces github tarda unos minutos en actualizar la web)

## Resumen de tareas a realizar

- [ ] Instalar **Git**
- [ ] Instalar **VSCode**
- [ ] Crearte **cuenta** en Github
- [ ] Enviar por la entrega de **Aula virtual** la URL de tu **usuario de github** (Ej. https://github.com/Obijuan )
- [ ] Crearte el repositorio **2020-2021-CSAI-Practicas** (A partir de [este repositorio plantilla](https://github.com/myTeachingURJC/2020-2021-CSAAI-Practicas) )
- [ ] Hacer las actividades guiadas de la sesión, para aprender
- [ ] Hacer las actividades NO guiadas (Ejercicios) para practicar

## Conclusiones

Tras esta sesión deberías **saber hacer** lo siguiente desde **VSCode** en tu ordenador:

* Añadir ficheros a tu repositorio de prácticas
* Eliminar ficheros del repo
* Mover ficheros entre carpetas del repo
* Modificar ficheros y subir las modificacionese al repo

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
