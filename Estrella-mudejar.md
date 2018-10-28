# Estrella Mudéjar

[TOC]



## Justificación

La **estrella mudéjar** es un elemento decorativo ampliamente utilizado desde tiempos remotos por diferentes civilizaciones mediterráneas.  Esta estrella ha tenido diferentes nombres según la civilización, pero para nosotros resulta familiar por aparecer, sobre todo, en el arte árabe del Al-andalus y en el arte mudéjar.

Es una estrella de ocho puntas y aparece al superponer los centros de dos cuadrados idénticos pero uno girado 45º con respecto al otro:

<img src="./img/estrella.png" width="60%">

En Aragón resulta un ornamento muy característico del mudéjar, y en concreto del turolense. Tal es su relevancia que para hacer alusión a la Autovía Mudejar el escultor zaragozano Julio Tapia realizó una obra con dicha estrella. Podéis verla cuando vayáis por la Autovía o si no os queréis mover en este [enlace](https://www.esculturaurbanaaragon.com.es/psingra2.htm).

Desde un punto de vista matemático, su modelado en 3d nos va a permitir trabajar conceptos como la intersección de conjuntos, traslaciones, rotaciones, ángulo central, apotemas, radios y relaciones entre los lados de un triángulo rectángulo (trigonometría).

## Actividad inicial guiada: Estrella mudéjar sencilla

Para empezar, vamos a realizar **una sencilla estrella mudejar** con dos prismas cuadrados de dimensiones 10x10x5 (eje_x, eje_y, eje_z o en cristiano, ancho x largo x alto):

### Unas preguntas de teoría

* ¿Cuánto mide **la apotema de la base cuadrada**?¿Tiene alguna relación con el lado del cuadrado?¿Y si el cuadrado tuviera un lado diferente, la relación se mantendría?
* ¿Crees que para otros polígonos regulares va a seguir existiendo una relación entre el lado y el apotema?
* ¿Sabes algo de **trigonometría**? En caso afirmativo, las preguntas anteriores deberían resultarte sencillas. En caso contrario, no te preocupes la parte teórica la facilitaremos para que puedas hacer el modelado si te ves desbordado.

### Respuestas a las preguntas

* La apotema es la mitad del lado. <img src="./img/apotema_cuadrado.png" width="80%">

* Sí, siempre va a haber relación. La respuesta  está en la semejanza de triángulos rectángulos y nos permitirá calcular bien el radio, la apotema o el lado del polígono regular siempre que nos den uno de ellos. 

* Las razones trigonométricas de un ángulo agudo expresan la razón (relación) que hay entre los lados de cualquier triángulo rectángulo determinado por dicho ángulo (independientemente de la longitud de cualquiera de sus lados) :

  ​    

### Modelado en BlocksCAD

| Paso                                                         | Código                                   | Renderizado                                |
| ------------------------------------------------------------ | ---------------------------------------- | ------------------------------------------ |
| Insertamos un cubo de 10x10x5 centrado en origen             | <img src="./img/cubo.png" width="90%">   | <img src="./img/r_cubo.png" width="60%">   |
| Insertamos otro igual pero girado 45º sobre el plano XY (girar el eje Z) | <img src="./img/cubo45.png" width="90%"> | <img src="./img/r_cubo45.png" width="60%"> |
| Juntamos los dos objetos para formar un único objeto         | <img src="./img/est1.png" width="90%">   | <img src="./img/r_est1.png" width="90%">   |



## Actividad 2: "Estrella mudéjar" sobre un hexágono regular

Vale, la actividad anterior era muy sencilla y además era guiada. Ahora se propone realizar una especie de estrella mudejar modificada a partir de un hexágono regular:

<img src="./img/est_hex.png" width="60%">

### Cuestiones previas: 

* ¿Hacía qué objeto tiende un polígono regular cuando aumentamos el número de lados al polígono?
* ¿Cuánto tiene que girar el prisma hexágonal superpuesto para generar las puntas en mitad de las aristas del prisma original?¿Puedes dar una fórmula general que vaya en función del número de lados y que por tanto sirva para el cuadrado o el hexaǵono?

### Consideraciones a las cuestiones

* Al aumentar el número de lados, el polígono se va acercando a un círculo como se puede ver en la siguiente animación:

  

  <img src="./img/lim_circulo.gif" width="60%">

* BlocksCAD interpreta los cilindros de esta manera, como un prisma de base regular con un número de lados elevado. 

* Podemos generar un prisma de base regular modificando el número de lados asociado a un cilindro con el bloque <img src="./img/bloque_aristas.png" width="10%">:
  <img src="./img/cilindro_nlados.png" width="100%">

* La rotación que hay que hacer es la mitad del ángulo central: $$\frac{180}{nlados}$$

  




## Actividad 3: "Estrella mudéjar" del número de lados que queramos con hueco 

Con el esfuerzo que ha costado modelarla estaría bien que en lugar de que se generara a partir de un hexágono lo haga de un polígono del número de lados cualquiera  y del tamaño de lado que se quiera. Para ello tendrás que modificar el código para que reciba el número de lados como un parámetro (léase variable)


## Actividad 4: "Estrella mudéjar" paramétrica con puntas diferentes

Vamos a añadir un poco de complejidad al programa. En las estrellas anteriores todas las puntas son iguales. Ahora en lugar de que la mitad de las puntas las genere el prisma poligonal girado se pide que sean los generados por un prisma cuadrado con la diagonal superpuesta sobre la arista (el lado del cuadrado que sea 1/3 de la arista).

Como una imagen vale más que mil palabras:

<img src="./img/hex_cuad.png" width="60%">


Además quedará más bonita con un hueco en el interior con el grosor que se le pase por parámetro. 

El resultado tiene que ser algo así:

<img src="./img/estpar.png" width="60%">

## Enlaces

Aquí tienes unas posibles soluciones, pero **no las mires** hasta que lo hayas hecho tú. ¡Si no, no tiene gracia! :

- [Estrella mudéjar sencilla](https://www.blockscad3d.com/community/projects/266387)
- [Estrella "mudejar" hexagonal](https://www.blockscad3d.com/community/projects/272240)
- [Estrella "mudéjar" paramétrica](https://www.blockscad3d.com/community/projects/267149)

 