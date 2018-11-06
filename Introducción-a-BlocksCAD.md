# Introducción a [BlocksCAD](https://www.blockscad3d.com/)

**BlocksCAD** no es más que una interfaz web de  [OpenSCAD](http://www.openscad.org) basada en bloques tipo [Scratch](http://scratch.mit.edu). Evidentemente, solo tiene implementados bloques muy básicos, por lo que la funcionalidad es limitada. Sin embargo, el uso de bloques hace que sea una estupenda herramienta para introducir a los niños en el pensamiento computacional, la capacidad espacial y el modelado en 3D.

La forma más sencilla de trabajar es de manera online a través de su web a [BlocksCAD](https://www.blockscad3d.com/)

## El entorno

El entorno lo podemos dividir en tres partes:

<img src="/home/hp/mi_git/mis_proyectos/tutorial_blockscad/img/zonas_trabajo.png" width="800px">

1. **Área de Programa:** Conjunto de bloques que reprensentan las instrucciones a ejecutar para "renderizar" el modelo 3D. Se arrastran desde la *barra de bloques* y se van encajando unos con otros para determinar la lógica de ejecución-construccion.
2. **Barra de bloques:** Paleta que contiene los bloques que se pueden utilzar en el *área de programa*. Los bloques se arrastran de una zona a otra

- **Área de dibujo o renderizado:** Al darle al botón *render*, el programa ejecuta y renderiza el modelo 3D a partir de los bloque que aparezcan en el *área de programa*.

Además, tenemos la típica **Barra de Herramientas** para manejar los archivos, determinar las preferencias del entorno o acceder a la ayuda del programa.

## Aprendiendo lo básico

**Nota:** Se recomienda, sobre todo al principio, selecciónar en la **Barra de Herramientas** que solo aparezcans las funciones básicas: *Colección simple de bloques*

<img src="./img/bloques_simples.png" width="20%">



### Formas 3D: 

Son los objetos primitivos que podemos utilizar, y que se pueden transformar con el resto de bloques de los otros grupos:

#### Cubos: Cubo "Hola Mundo"

Cuando se aprende un lenguaje de programación como pueda ser este, normalmente, la primera actividad que se propone es una programa muy sencillo que permita al usuario familiarizarse con la herramienta. Antiguamente para los lenguajes de programación tradicionales, un programa típico era hacer que por pantalla apareciera el texto **Hola mundo**. En nuestro caso, lo más sencillo es construir un cubo, por lo que éste va a ser nuestro **Hola mundo** particular.

**Procedimiento:**
En primer lugar, vamos a seleccionar la opción *Simple ToolBox* que aparece dentro del menú *options* de la *barra de menús. De esta forma reducimos las opciones de la **Barra de bloques**. Una vez vayamos conociendo el programa ya nos intereserá la parte avanzada.

Dentro del bloque *3D Shapes*, arrastramos el bloque 
<img src="/home/hp/mi_git/mis_proyectos/tutorial_blockscad/img/bloque_cubo.png" width="40%"> y lo llevamos a la zona del programa.

Ya tenemos nuestro primer programa con BlocksCAD. Le estamos diciendo que dibuje un cubo, pero no lo vemos aún. Nos falta ejecutar las instrucciones, en los programas de modelado a la ejecución de un programa que contiene un diseño se le llama **renderizado**. Para renderizar, hemos de ir al *área de dibujo o renderizado* y pulsar el botón **Hacer** que se encuentra en la esquina inferior izquierda.

<img src="./img/cube10x10x10c.png" width="40%">

#### Cilindros y esferas







