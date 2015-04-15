En esta página __se resume el estado de las rutas__ de la web www.panatrans.org

Los PDF de las rutas se pueden ver en http://www.mibus.com.pa/rutas/
Si el enlace dentro de la web de mibus está mal. Se puede buscar el PDF en:
* http://www.mibus.com.pa/wp-content/uploads/2014/05/
* http://www.mibus.com.pa/wp-content/uploads/2014/02/

## Proceso para añadir las paradas a una ruta 
Normalmente el proceso para completar una ruta será:

1. Comprobar qué tipo de ruta es (circular, 1 trayecto, 2 trayectos) y añadir los trayectos
2. Revisar que todas las paradas de la ruta ya existen en la base de datos:
   1. Añadir la primera parada a un trip de la ruta (esto se hace para que se muestre el trayecto en la barra lateral cuando se selecciona la parada)
   2. Seleccionar la parada añadida a la ruta y pinchar sobre el icono PDF (Probablemente haya que recargar la página antes de añadir el PDF)
   3. Con el PDF superpuesto, revisar que las paradas de la ruta han sido añadidas. Si ves que falta alguna tilde al nombre de una parada, añádelo.
4. Añadir la secuencia de paradas. Con el mapa superpuesto 

### ¿Qué parada elijo como inicio y fin en las rutas circulares? 
A no ser que sepas que empieza siempre en una parada en particular, en las rutas circulares elige como primera parada parada que aparezca en el nombre. Por ejemplo, en Estación de Metro Vía Argentina - Plaza Edison - El Carmen, elegiremos como primera y última parada "Estación de Metro Vía Argentina".

#### Plantilla de tareas para una ruta
Plantilla de tareas para una ruta (quitar los corchetes una vez se le asigne un valor y poner en negrita el valor):

* Nombre de la ruta
  * trips: [1x|2x|circular]
  * stops: [no revisado | revisado paradas existen]
  * stop_sequences: [pendientes|añadidos ida | añadidos retorno]

donde 

  * trips: [1x|2x|circular]: indica qué tipo de ruta es, de 1 trayecto (1x), dos trayectos (2x) o ciruclar.
  * stops: [revisado paradas existen]. 
  * stop_sequences: [pendientes|añadidos ida | añadidos retorno]

Ejemplo:
* Albrook - Esclusas de Miraflores
 * trips: 1x
 * stops: revisado 
 * stop_sequences: [pendientes| añadidos 2x | añadidos ida | añadidos retorno]  
 

## Rutas

* Gran Estación - Vía España - Albrook 
  * trips: 2x
  * stops: [no revisado | revisado paradas existen]
  * stop_sequences: [pendientes|añadidos ida | añadidos retorno]

* 24 de diciembre - Transístmica 
* 24 de diciembre - Transístmica - Albrook 
* 24 de diciembre - Transístmica - Cervecería Nacional 
* 24 de diciembre - Tumba Muerto 
* 24 de diciembre - Tumba Muerto - Albrook 
* 24 de diciembre - Tumba Muerto - Cervecería Nacional 
* 24 de diciembre - Vía España 
* 24 de diciembre - Vía España - Albrook 
* 24 de diciembre - Vía España - Plaza Concordia 
* 24 de diciembre interna - circular 
* Albrook - Amador [OK] 
  * trips: 2x
  * stops: revisado paradas existen
  * stop_sequences: añadidos 2x

* Albrook - Esclusas de Miraflores [OK]
  * trips: 2x
  * stops: revisado paradas existen
  * stop_sequences: añadidos 2x

* Albrook - Vía España - Balboa 
  => PDF en mibus.com.pa mal. Aparece el de amador.

* Alcalde Díaz - Corredor Norte - Albrook 
* Alcalde Díaz - Transístmica 
* Alcalde Díaz - Transístmica - Albrook 
* Alcalde Díaz - Transístmica - Cervecería Nacional 
* Alcalde Díaz - Vía España 
* Alcalde Díaz - Vía España - Albrook 
* Alcalde Díaz - Vía España - Plaza Concordia 
* Calle 12 - Ave. B - Estación Marañón [OK]
  * => Renombrado a __Estación de Marañón - Calle 12 - Avenida B__
  * trips: 1x Circular
  * stops: revisado paradas existen
  * stop_sequences: añadidos 1x

* Chilibre - Autopista - Albrook 
* Chilibre - Transístmica 
* Chilibre - Transístmica - Albrook 
* Chilibre Interno - Autopista - Albrook 
* Chilibre Interno - Transístmica 
* Chilibre Interno - Transístmica - Albrook 
* Chilibre Interno - Transístmica - Cervecería Nacional 
* Chorrillo - Estación Marañón 
  * BORRADA (== El Chorrillo - Estación Marañón)
 
* Ciudad Bolívar - Corredor Norte - Albrook 
* Ciudad Bolívar - Tumba Muerto 
* Ciudad Bolívar - Tumba Muerto - Cervecería Nacional 
* Ciudad del Saber - Albrook [OK]
  * trips: 1x (no circular)
  * stops: revisado paradas existen
  * stop_sequences: añadidos 1x

* Concepción - Circular 
  * trips: 1x (Circular)
  * stops: revisado paradas existen
  * stop_sequences: añadidos 1x


* Concepción - Via España 
* Concepción - Vía España - Albrook 
* Concepción - Vía España - Plaza Concordia 
* Corredor Norte - El Valle - Albrook 
* Corredor Norte - Los Andes - Albrook 
* Corredor Norte - Mano de Piedra - Albrook 
* Corredor Norte - Torrijos Carter - Albrook 
* Corredor Sur - Don Bosco - Mercado del Marisco 
* Corredor Sur - Felipillo - Albrook 
* Corredor Sur - Pacora - Albrook 
* Corredor Sur - San Pedro - Ancón 
* Don Bosco - Corredor Sur - Estación Marañón 
* Don Bosco - Transístmica 
* Don Bosco - Transístmica - Albrook 
* Don Bosco - Transístmica - Cervecería Nacional 
* Don Bosco - Vía España 
* Don Bosco - Vía España - Albrook 
* Don Bosco - Vía España - Plaza Concordia 
* El Cangrejo - U. de Panamá - CSS 
  * BORRADA (=> Repetida "Estación Iglesia del Carmen ...)

* El Chorrillo - Estación Marañón [OK]
  * RENOMBRADA ( a "Estación de Marañón - El Chorrillo", primero por donde empieza la ruta)
  * trips: 1x (Circular)
  * stops: revisado paradas existen
  * stop_sequences: añadidos 1x
 
* El Dorado - Bethania - Av. La Paz  [OK]
  * RENOMBRADA: El Dorado - Bethanía - Avenida de La Paz
  * trips: 1x (Circular)
  * stops: revisado paradas existen
  * stop_sequences: añadidos 1x


* El Poderoso - Cerro Batea - Mano de Piedra - Transfer 
   * stops: Verificado
   * DUDA Trayectos: ¿uno o dos?
   * Paradas de trayectos: Pendiente

* El Valle - Corredor Norte - Albrook 
* El Valle - Transístmica 
* El Valle - Transístmica - Albrook 
* El Valle - Transístmica - Cervecería Nacional 
* El Valle - Vía España 
* El Valle - Vía España - Albrook 
* El Valle - Vía España - Plaza Concordia 
* Estación del Metro de la Iglesia del Carmen – Universidad de Panamá – El Cangrejo 
  * trips: 2x
  * stops: revisado paradas existen
  * stop_sequences: añadidos 2x

* Estación La Cabima - Alcalde Díaz - Ciudad Bolívar - Circular 
* Estación La Cabima - Autopista - Albrook 
* Estación La Cabima - Chilibre Interna - Circular 
* Estación La Cabima - Corredor Norte - Abrook 
* Estación La Cabima - Gran Estación 
* Estación La Cabima - Transístmica - Directo - Albrook 
* Estación La Cabima - Tumba Muerto - Directo - Albrook 
* Estación La Cabima - Vía España - Directo - Albrook 
* Estación Marañón - Albrook - Circular 
* Estación Marañón - Teatro Balboa 
* Estación Parador - Don Bosco - Corredor Sur - Estación Marañón 
* Estación Parador - Llano Bonito - Corredor Sur - Estación Marañon 
* Estación Parador - Vía España - Albrook 
* Estación Vía Argentina – Plaza Edison – El Carmen [OK]
  * trips: 1x circular
  * stops: revisado paradas existen
  * stop_sequences: añadidos
  
* Estación Vía Argentina – Vía Brasil – Punta Pacífica 
  * Paradas IDAAN, Ave Samuel Lewis Confuso. Revisar
* Felipillo - Corredor Sur - Albrook 
* Felipillo - Vía España - Albrook 
* Felipillo - Vía España - Plaza Concordia 
* Gran Estación - Santa Librada - Torrijos Carter - Ruta Transfer 
* Gran Estación - Torrijos Carter - Santa Librada - Ruta Transfer 
* Gran Estación - Transístmica - Albrook 
* La Doña - Corredor Sur - Albrook 
* Los Andes - Corredor Norte - Albrook 
* Los Andes - Tumba Muerto 
* Los Andes - Tumba Muerto - Albrook 
* Los Andes - Tumba Muerto - Cervecería Nacional 
* Los Andes - Vía España 
* Los Andes - Vía España - Albrook 
* Los Andes - Vía España - Plaza Concordia 
* Los Caobos - Corredor Sur - Estación Marañón 
* Mañanitas - Corredor Sur - Albrook 
* Mañanitas - Gran Estación 
* Mañanitas - Hora Valle - Albrook 
* Mañanitas - Tumba Muerto 
* Mañanitas - Tumba Muerto - Cervecería Nacional 
* Mañanitas - Tumba Muerto -Albrook 
* Mañanitas - Vía España 
* Mañanitas - Vía España - Albrook 
* Mañanitas - Vía España - Plaza Concordia 
* Mano de Piedra - Corredor Norte - Albrook 
* Mano de Piedra - Transístmica 
* Mano de Piedra - Transístmica - Albrook 
* Mano de Piedra - Transístmica - Cervecería Nacional 
* Mano de Piedra - Tumba Muerto - Albrook 
* Mano de Piedra - Vía España 
* Mano de Piedra - Vía España - Albrook 
* Mano de Piedra - Vía España - Plaza Concordia 
* Multiplaza - Cinta Costera - Mercado de Mariscos 
* Pacora - Corredor Sur - Albrook 
* Paitilla - Plaza Edison - Vía Brasil 
   
* Panamá Viejo - Ave. Balboa 
   * BORRADA (== Panamá Viejo - Ave. Balboa - Mercado de Mariscos)

* Panamá Viejo - Ave. Balboa - Albrook 
   * ¿BORRAR? PDF web mal repetido (== Panamá Viejo - Ave. Balboa - Mercado de Mariscos ) 

* Panamá Viejo - Ave. Balboa - Mercado de Mariscos 

* Panamá Viejo - Vía Porras - Albrook 
* Parque Real - Corredor Sur - Albrook 
* Pedregal - Corredor Sur - Estación Marañón 
* Pedregal - Corredor Sur - Melchi 
* Pedregal - Transístmica 
* Pedregal - Transístmica - Albrook 
* Pedregal - Transístmica - Cervecería Nacional 
* Pedregal - Tumba Muerto 
* Pedregal - Tumba Muerto - Albrook 
* Pedregal - Tumba Muerto - Cervecería Nacional 
* Pedregal - Vía España 
* Pedregal - Vía España - Albrook 
* Pedregal - Vía España - Plaza Concordia 
* Punta Pacífica - Vía Brasil - Estación Vía Argentina 
   * BORRAR (== Estación Vía Argentina - Vía Brasil - Punta Pacífica)
   * DUDA ¿Qué pone en el cartel del bus "Vía Argentina" o "Estación Vía Argentina"?
* Ruta Transfer - Estación Parador - Don Bosco 
* Ruta Transfer - Estación Parador - Tumba Muerto - Albrook 
* Ruta Transfer - Estación Parador - Vía España - Albrook 
* Ruta Transfer - Estación Parador -Mañanitas 
* Ruta Transfer - Estación Parador -Tocumen 
* Ruta Transfer - Gran Estación - Transístmica - Albrook 
* Ruta Transfer - Gran Estación - Vía España - Albrook 
* Ruta Transfer - La Doña - Estación Parador 
* San Antonio - Corredor Norte - Estación Marañón 
* San Joaquín - Circular 
* San Joaquín - Transístmica 
* San Joaquín - Transístmica - Albrook 
* San Joaquín - Transístmica - Cervecería Nacional 
* San Joaquín - Vía España - Albrook 
* San Joaquín - Vía España - Plaza Concordia 
* San Pedro - Circular (PDF2kml)
* San Pedro - Corredor Sur - Estación Marañón 
* San Pedro - Vía España 
* San Pedro - Vía España - Albrook 
* San Pedro - Vía España - Plaza Concordia 
* Santa Librada - Corredor Norte - Albrook 
* Santa Librada - Transístmica 
* Santa Librada - Transístmica - Albrook 
* Santa Librada - Transístmica - Cervecería Nacional 
* Santa Librada - Tumba Muerto 
* Santa Librada - Tumba Muerto - Albrook 
* Santa Librada - Tumba Muerto - Cervecería Nacional 
* Santa Librada - Vía España 
* Santa Librada - Vía España - Albrook 
* Santa Librada - Vía España - Plaza Concordia 
* Tocumen - Corredor Sur - Albrook 
* Tocumen - Transístmica 
* Tocumen - Transístmica - Albrook 
* Tocumen - Transístmica - Cervecería Nacional 
* Tocumen - Tumba Muerto 
* Tocumen - Tumba Muerto - Albrook 
* Tocumen - Tumba Muerto - Cervecería Nacional 
* Tocumen - Vía España 
* Tocumen - Vía España - Albrook 
* Tocumen - Vía España - Plaza Concordia 
* Torrijos Carter - Transístmica - Cervecería Nacional 
* Torrijos Carter – Corredor Norte - Albrook 
* Torrijos Carter – Transístmica 
* Torrijos Carter – Transístmica - Albrook 
* Torrijos Carter – Tumba Muerto 
* Torrijos Carter – Tumba Muerto - Albrook 
* Torrijos Carter – Tumba Muerto - Cervecería Nacional 
* Torrijos Carter – Vía España 
* Torrijos Carter – Vía España - Albrook 
* Torrijos Carter – Vía España - Plaza Concordia 
* Transfer - Alcalde Díaz - Gran Estación  
* Transfer - Chilibre - Gran Estación 
* Veranillo - Transístmica 
* Veranillo - Transístmica - Albrook 
* Veranillo - Transístmica - Cervecería Nacional 
* Veranillo - Tumba Muerto 
* Veranillo - Tumba Muerto - Albrook 
* Veranillo - Tumba Muerto - Cervecería Nacional 
* Veranillo - Tumba Muerto - Directo - Albrook 
* Veranillo - Vía España 
* Veranillo - Vía España - Albrook 
* Veranillo - Vía España - Plaza Concordia 
* Vía España - Federico Boyd 
  * BORRADA (==> Paitilla - Plaza Edison - Vía Brasil)

* Villa Rica - 12 de Octubre - Vía Porras 
* Villa Rica - Vía España 

## Rutas eliminadas
Estas rutas han sido borradas, por estar duplicadas, por no existir, etc..