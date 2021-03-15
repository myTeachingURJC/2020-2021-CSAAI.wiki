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
* [Comprobando elementos en la consola](#comprobando-elementos-en-la-consola)  
* [Usando el depurador del navegador](#usando-el-depurador-del-navegador)  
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

Deberás incluir en el fichero **README.md** de la práctica 2 un **manual de usuario básico** indicando el funcionamiento de tu calculadora e **indicando explícitamente** las **mejoras** que has introducido

### Mejoras

Puedes introducir las mejoras adicionales que consideres necesarias. Algunas propuestas de mejora son:

* **Botones de cambio de base** para realizar operaciones con números en binario, en hexadecimal o ambos
* **Creación del teclado** directamente desde javascript, insertando las teclas en el DOM (en vez de tenerlas definidas en el HTHML)

## Comprobando elementos en la consola

La **consola del navegador** nos permite **ver el contenido** de todos los **elementos** creados y **modificar** sus valores. Vamos a probar el [Ejemplo 5 de la sesión S4](https://github.com/myTeachingURJC/2020-2021-CSAAI/wiki/S4:-Javascript#ejemplo-5-leyendo-un-p%C3%A1rrafo)

Abrimos la consola del navegador (Ctrl-Shift-K) y tecleamos `test`

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L05/Images/consola-01.png)

Nos indica que el **elemento test** es un párrafo (tipo p). Si pasamos le curso por encima se resalta el párrafo en el navegador y si se pincha sobre él se abre la pestaña de **Inspector** y tenemos acceso a su estilo

Desde la consola tenemos acceso a **todas las propiedades** del párrafo test. Si escribimos `test.innerHTML` vemos en la consola el contenido del párrafo

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L05/Images/consola-02.png)

Si **asignamos** un valor nuevo a esta propiedad, el párrafo cambiará:  `test.innerHTML="Párrafo cambiado!!!!"`

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L05/Images/consola-03.png)

Utilizando el operador `+=` de Javascript podemos añadir otra cadena: `test.innerHTML+="Trozo añadido"`

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L05/Images/consola-04.png)

Y por supuesto también podemos **cambiar** directamente **la propiedades del estilo**. Por ejemplo vamos a poner **fondo amarillo**: `test.style.background="yellow"`

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L05/Images/consola-05.png)

## Usando el depurador del navegador

El navegador incorpora un **depurador** (Debugger) de Javascript que nos permite **ejecutar las instrucciones paso a paso** y comprobar qué está sucenciendo. Es una **herramienta clave** para entender cómo funcionan nuestros programas y sobre todo **encontrar los fallos**

Para mostrar su uso vamos a usar esta **página HTML**, que guardamos en el **fichero Ej-10.html**

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ejemplo 10</title>
    <script src="Ej-10.js" defer></script>
</head>
<body>
    <p id="test">Haz click en este Párrafo...</p>
</body>
</html>
```

 Y su correspondiente Javascript en el **fichero Ej-10.js**

```js
console.log("Ejecutnado JS...");

//-- Obtener el párrafo
const test = document.getElementById('test');

//-- Funcion de retrollamada de la pulsación del párrafo
test.onclick = () => {
    console.log("Click!");

    //-- Cambiar el color del fondo...
    //-- Si no tenía color asignado ponemos amarillo
    if (test.style.backgroundColor == "") {
        test.style.backgroundColor = "yellow";
    }
    //-- Si ya tiene color se lo quitamos
    else {
        test.style.backgroundColor = "";
    }

}
```

Cada vez que **pulsemos sobre el párrafo**, se **cambia el color del fondo**. Se alterna entre blanco y amarillo. En esta **animación** lo vemos en funcioamiento

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L05/Images/debug-01.gif)

Con el ejemplo anterior cargado, si **pinchamos** en el nombre del programa en js, en la parte de la derecha o bien en la pestaña **Debugger** aparece el **depurador**

![](https://github.com/myTeachingURJC/2020-2021-CSAAI/raw/main/L05/Images/debug-02.png)

En el **panel central** vemos el **código javascript**. Al hacer **clicks** en los **números de línea** se establecen **puntos de ruptura** (Breakpoints). Son los luegares donde queremos que la ejecución se detenga y entre en modo paso a paso. **Ponemos uno** en la **línea 8**



-------------------------------------------


## ¡A practicar!

TODO

## Resumen de tareas a realizar

TODO

- [ ] **Configura** tu repositorio de prácticas como página web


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
