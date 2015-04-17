# Documentación de Panatrans
Este wiki recopila documentación útil para aquellos que quieran colaborar con el proyecto www.panatrans.org. Este wiki es totalmente abierto, sólo necesitas tener una cuenta en http://github.com para editarlo.

Actualmente estamos en proceso de asociar a todas las rutas existentes las paradas asociadas. El estado de completitud lo tienes en la página [estado de rutas](Estado-Rutas-Metrobus).

## Acerca de
Panatrans comprende la información de las paradas y rutas de los medios de transporte público de Panamá. Está creada por una comunidad de usuarios que de forma colaborativa aportan y actualizan los datos.

## Reglas y convenciones
En aras de disponer unos datos coherentes se recomienda seguir las siguientes normas:

### Reglas para los nombres en las rutas

Los nombres de las rutas asignados por Metrobus están formadas por bloques separados por guiones. Ej: "Tocumen - Tumba Muerto - Albrook". 

Para una mejor legibilidad __habrá 1 espacio en blanco a cada lado entre los guiones " - "__.
   * Mal: Tocumen-Tumba Muerto-Albrook
   * Bien: Tocumen - Tumba Muerto - Albrook

__Como norma general a una ruta se le asigna el mismo nombre que le ha asignado Metrobus en su web__ (si es que lo han publicado (a veces tardan varios meses desde que se inicia la ruta hasta que lo citan). 

En los nombres de las rutas se intentará __evitar el uso de abreviaturas__. Ejemplos:
   * Mal: U de Panamá, Est. M. Iglesia del Carmen
   * Bien: Universidad de Panamá, Estación de Metro Iglesia del Carmen. 

Los __nombres de las rutas estarán capitalizados__, es decir, se usará mayúscula en la primera letra de cada palabra a excepción de artículos, preposiciones, etc. También se utilizarán las tildes. Ejemplos:
  * Mal: estacion de metro iglesia del carmen, ESTACIÓN DE METRO IGLESIA DEL CARMEN, Estacion De Metro Iglesia Del Carmen
  * Bien: Estación de Metro Iglesia del Carmen.

### Rutas de un trayecto dos trayectos.
Existen tres tipos de rutas:

 * __Rutas de un sólo trayecto__. Estas rutas comienzan en una parada (A) y terminan otra parada (B), donde se bajan todos los viajeros. Cuando una ruta de un solo trayecto termina, el bus no retorna realiza un trayecto de B a A. Las rutas circulares también se consideran de un único trayecto. Estas rutas comienzan y terminan en la misma parada. Los viajeros no tienen por qué bajarse en una parada.

 * __Rutas de dos trayectos__. Se dividen en dos. Hay un tramo que comienza en una parada A y terminan en otra parada B (Trayecto de ida). Al llegar a la parada B, todos los viajeros que haya en el bus se bajan. El segundo trayecto va de la parada B a la parada A. Igualmente, al llegar a la parada A, los viajeros han de bajarse.

### Nombres en las paradas
Para los nombres de las paradas se seguirán unas convenciones similares a las de las rutas:

* Nombres capitalizados (Ej: Estación de Metro Vía Argentina)
* Se intentará seguir la nomenclatura de los PDF de MiBus. 
* Se evitarán las abreviaturas (Ej: Avenida de La Paz y NO Ave. La Paz)

Se ha observado que los nombres asignados en los PDF son poco consistentes, es decir, en un PDF una parada aparece un nombre y en otro aparece otro esa misma parada aparece con otro. En este caso se intentará valorar qué PDF / ruta es más nuevo y se le asignará el nombre que tenga en ese PDF.

## Proceso para añadir las paradas a una ruta (a partir de la info que proporciona MiBus)

Actualmente ya hay algunas rutas que han sido añadidas. Tienes el [estado de cada ruta en esta página](Estado-Rutas-Metrobus). Si completas alguno de los pasos aquí mostrados, por favor, actualiza esa página.

MiBus facilita una serie de PDFs con la información de las rutas. Los PDF de las rutas se pueden ver en http://www.mibus.com.pa/rutas/. En gran parte de las rutas, se ha podido añadir este PDF como una capa superpuesta sobre el mapa en la web (no siempre con una excelente calidad). Puedes activarlo pinchando sobre el icono PDF que aparece al seleccionar una ruta. 

A veces, el enlace dentro de la web de rutas de mibus a un PDF (http://www.mibus.com.pa/rutas/) está mal. Parece ser un error al enlazarlo por parte de los administradores de la web. Normalmente el PDF está en uno de estos dos enlaces:
* http://www.mibus.com.pa/wp-content/uploads/2014/05/
* http://www.mibus.com.pa/wp-content/uploads/2014/02/

A la hora de añadir una ruta a te recomendamos seguir estos pasos:

1. Buscar la ruta en http://www.panatrans.org/#/rutas y comprobar en el PDF __qué tipo de ruta es__ (1 trayecto, 2 trayectos) y añadir los trayectos. Si tiene puntos verdes generalmente la ruta tendrá dos trayectos. Si la ruta no existe en , puedes añadirla (pincha sobre el botón azul __añadir ruta__).

2. El siguiente paso es revisar que todas las paradas de la ruta ya existen en la base de datos. Para ello:
   1. Añadir la primera parada a un trayecto de la ruta (esto se hace para que se muestre el trayecto en la barra lateral cuando se selecciona la parada).
   2. Seleccionar la parada añadida a la ruta y pinchar sobre el icono PDF (Probablemente haya que recargar la página antes de añadir el PDF).
   3. Con el PDF superpuesto, revisa que las paradas de la ruta han sido añadidas. Si ves que falta alguna tilde al nombre de una parada, añádelo :).
4. Para añadir la secuencia de paradas te recomendamos que tengas dos pestañas abiertas. Una mostrando el mapa de las paradas con el PDF superpuesto (te servirá para poder ver los nombres de las paradas) y otra con la ventana de edición de ruta (donde puedes añadir las paradas). 

### ¿Qué parada elijo como inicio y fin en las rutas circulares? 
A no ser que sepas que empieza siempre en una parada en particular, en las rutas circulares elige como primera parada parada que aparezca en el nombre. Por ejemplo, en Estación de Metro Vía Argentina - Plaza Edison - El Carmen, elegiremos como primera y última parada "Estación de Metro Vía Argentina".
