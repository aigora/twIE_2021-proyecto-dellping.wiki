#### PROYECTO DELLPING  
## RUTAS POR ESPAÑA

El proyecto **Dellping** simula una agencia de viajes que organiza **RUTAS POR ESPAÑA** cumpliendo los requisitos de los consumidores y ofreciéndoles las mayores facilidades posibles, adecuándonos a su presupuesto y a sus preferencias en cuanto a fechas. Nuestro programa organiza todo lo referente al viaje tanto las fechas, como la cantidad de personas que viajan, preferencias de destinos e incluso dispone de descuentos en función de las condiciones de los viajeros.
Al iniciar el programa, se pide al usuario que introduzca sus datos de contacto antes de mostrar el menú principal y los almacena y muestra en el fichero resumen `Viaje.txt`. A continuación se presenta el menú en pantalla con diferentes opciones para personalizar tu viaje. En el que el usuario va rellenando los datos en el orden deseado, ya que en cada opción te permite volver al menú principal hasta que se desee salir del programa. En ese caso, se selecciona la opción `e. Salir del programa` y finaliza.

![foto1](https://user-images.githubusercontent.com/80158943/120002390-123f2700-bfd5-11eb-9d1b-ec63fe2ceda6.jpg)

Es preferible que se vayan rellenando los datos en el orden indicado. Para empezar, nos encontramos con el apartado de fechas en el que se piden las **fechas** de entrada y salida en un formato concreto que se ha de respetar. En caso de introducirlas en un formato diferente o una fecha inexistente, el programa volverá a solicitar una nueva entrada.
Como se puede observar la imagen adjunta de arriba a medida que se introducen nuevos datos, el programa se va actualizando mostrando las opciones rellenadas por el usuario al volver al menú principal.
Seguidamente se debería seleccionar la opción en la que pide el **número de personas** que van a realizar el viaje. Y una vez vuelto al menú principal, esa información se actualiza como ya hemos mencionado antes.
La tercera opción es la de **preferencias de viaje**, en la que hemos puesto a su disposición la elección del tipo de turismo quiere hacer. Una vez seleccionada la clase de viaje que se desea, se muestran los distintos **destinos** en función de la clase escogida.
Cada una de estas opciones tiene dos o tres destinos disponibles a elegir con diferentes precios. Por ejemplo, la opción de turismo de sol y playa:


![foto2](https://user-images.githubusercontent.com/80158943/120002567-40246b80-bfd5-11eb-81f3-c779cfa1b4a8.jpg)


La última opción es la de **tarifas** disponibles en la que hemos añadido las siguientes tarifas con sus correspondientes descuentos.


![foto3](https://user-images.githubusercontent.com/80158943/120002680-5e8a6700-bfd5-11eb-9dcd-2d5b33a7f34f.jpg)

Una vez rellenadas las fechas, el número de personas y el destino de viaje, el programa ya tiene suficientes datos para ejecutar la primera función de cálculo de precios (incluso habiendo rellenado las opciones en un orden distinto al predeterminado) que se mostrará en el menú resumen. Al añadir la tarifa, se ejecutará una segunda función que aplicará el descuento de la tarifa al precio inicial (en función del precio del destino por dia y persona) y mostrándolo de nuevo por pantalla.
A medida que se añaden nuevos datos al programa, éste los va almacenando en un **fichero** `Viaje.txt` en el que recopila los datos de contacto del usuario junto con una ficha resumen para confirmar la correcta introducción de las preferencias del viaje.

![foto4](https://user-images.githubusercontent.com/80158943/120002805-73ff9100-bfd5-11eb-9995-1c6b7d79a723.jpg)

Así el programa consta de **cinco funciones**:
* `ShowData`: Se ejecuta cada vez que se inicia el bucle do , actualizando y mostrando en pantalla los datos introducidos.
* `AddFile` Se ejecuta cada vez que se introduce un nuevo dato y los guarda en el fichero `Viaje.txt` en formato ficha-resumen.
* ` Dias `: Calcula el número de dias en función de la fecha de entrada y la de salida. Teniendo en cuenta si estas son en el mismo mes o hay un cambio de mes.
* `CalculaTarifa1`: Calcula el precio sin el descuento de la tarifa. Se calcula en función del precio estándar del destino por día y persona.
* `CalculaTarifa2`: Aplica el descuento al precio calculado en `CalculaTarifa1`.

Hemos elegido esta organización porque es la que nos pareció más lógica a la hora de ejecutar el programa y nos resultaba más correcta.

