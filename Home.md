En este trabajo se han analizado los datos de un fichero que contenía los datos de generación de energía según las distintas formas de obtención en los meses de los años 2021 y 2022.


**Objetivos**:

En este trabajo se busca realizar el estudio de los datos de la cantidad de energía producida por diferentes medios, realizando cálculos estadísticos tanto globales como mensuales, añadir nuevos datos , imprimir los datos del fichero, cálculo de los valores máximos y mínimos de los distintos tipos de energías por individual y en conjunto, dando la posibilidad al usuario de seleccionar la tarea a realizar en un menú de opciones.


Al iniciar el programa aparece en pantalla un menú de opciones para que el usuario pueda seleccionar la acción que quiera realizar.
El menú ofrece las siguientes opciones:
* Cálculos estadísticos
* Carga de nuevos datos
* Guardar resultados
* Búsquedas
* Ordenación de valores
* Máximos y mínimos
* Imprimir valores

Al aparecer este menú las distintas van acompañadas de un número que el usuario deberá pulsar para que se realice la acción correspondiente.

**Si el usuario pulsa 1** se accede a Cálculos estadísticos donde aparecerá nuevamente un menú en pantalla con números asignados donde el usuario podrá decidir la operación a realizar y los datos con los que realizarla: mensuales o globales.

Este menú funciona de igual manera que el anterior.

Para realizar los  cálculos estadísticos se ha tomado como datos la cantidad de energía generada. 
El usuario podrá decidir entre  los siguientes cálculos:
* Media : Es una medida de tendencia central y sirve para representar un valor típico del conjunto total de datos.
* Mediana: Se utiliza para determinar el valor central de un conjunto de datos.
* Varianza: La varianza indica que tan alejados se encuentran valores respecto de la media
* Desviación típica: Indica la dispersión o variabilidad de un conjunto de datos respecto a su media. 
* Rango: Se utiliza para describir la amplitud del conjunto de datos.
* Moda: Representa el valor más repetido del conjunto de datos.

El **segundo case,** realiza la carga de nuevos datos en el programa. Los pasos que sigue el programa son:
Imprime el mensaje "CARGA DE NUEVOS DATOS".
La carga de datos se realizará mediante la siguiente función void carga_de_datos(int tam,tipos *energia);//cargar datos nuevos. Que funcionará  de la siguiente manera:
1. Solicitar al usuario que introduzca el número de datos que quiere agregar, y esto lo almacena en la variable “tam”.
2. Aumentar el tamaño de “energías” para guardar los nuevos datos.
(declaramos los contadores i, j, y la variable n=23)
3. Inicia un bucle que se ejecuta “tam” veces. 

4. Los pasos que sigue en este for son:

4.1. imprimir el mensaje “datos para el nuevo registro "X", donde "X" representa el número de registro actual.

4.2. Solicitar al usuario que ingrese el tipo de energía, mostrando en la pantalla el mensaje “ingrese el tipo de energía”.

4.3. Solicitar al usuario que ingrese la fecha (primero introduciendo el mes y luego el año).

4.4. Solicita al usuario que introduzca la cantidad generada para cada hora del día. Utiliza un bucle for anidado. Este for se ejecuta un total de 24 veces. Cada vez que se ejecuta el bucle for solicita al usuario que ingrese la cantidad generada para cada hora.
Todas estas solicitudes del bucle, permiten al usuario ingresar los datos necesarios para cada nuevo registro.
actualiza el valor de "n" (sumandole “tam”).

5. Imprime el mensaje "los nuevos datos se han agregado correctamente".
Así termina el segundo case.




**El tercer case**, realiza guardar datos en el programa. Los pasos que sigue el programa son:
Si se desean guardar los datos se guardan pulsando 1 sino se pulsa 2 y no se guardan.

La función que participa en el guardado de datos es:
void guardado_de_datos(char *tipo_calc, float datos,  char* archivo)

Esta permite guardar datos en un fichero que le pasemos junto a los datos que se quieran guardar como es un char para el tipo de cálculo que se quiera guardar y el float para el resultado del cálculo.

La implementación de la función se realiza de la siguiente manera en caso de guardado de datos mensuales: guardado_de_datos(nombre_calculo,mediana2_tipo_energia, "guardado_de_calculos_estadisticos_mensuales.txt");

La implementación de la función se realiza de la siguiente manera en caso de guardado de datos mensuales:guardado_de_datos(nombre_calculo,moda_glob, "guardado_de_calculos_estadisticos_globales.txt");
Los datos se guardan de la siguiente manera primero el tipo de cálculo que se ha realizado, es decir, si es mediana,moda,desviación y seguidamente el resultado del cálculo.
La función que participa en el borrado de datos:
void vaciar_archivo(char* archivo)
Se ha escogido esta función porque permite borrar datos de un fichero al abrir y cerrar el fichero en modo escritura sin escribir en él.
Para acceder a los ficheros y ver qué es lo que hay almacenado en ellos se usa la siguiente función:	imprimir_archivo_pantalla("guardado_de_calculos_estadisticos_globales.txt");						imprimir_archivo_pantalla("guardado_de_calculos_estadisticos_mensuales.txt");

Esta función recorre leyendo carácter y número y mientras se está leyendo el fichero va imprimiendo en el compilador.

Si el **usuario pulsa 4**,  se le pide que introduzca el tipo de energía que desee buscar con la primera letra en mayúscula y deberá mostrar si el tipo de energía se ha encontrado o no y le dará la opción de añadirla, si desea hacerlo el usuario deberá pulsar 1 y si no lo desea deberá pulsar el 2. Al finalizar le preguntará si desea cerrar sesión.
Esto se realiza a través de la función : void buscar(char cadena[40],tipos *energia).
Esta función busca una cadena específica en un conjunto de datos representados por una estructura “tipos”. La función usa como argumento la cadena que ha introducido el usuario, y un puntero a la estructura “tipos” que es donde se realizará la búsqueda de la cadena introducida por el usuario.


Si el usuario **pulsa el 5**, se pedirá al usuario que introduzca un número del 0-16 según la energía que desee. Después de haber seleccionado el tipo de energía, se le pide que seleccione si desea ordenar los valores de manera ascendente o descendente. Una vez finalizado, se le preguntará si desea cerrar sesión.
Esto se realiza con las funciones:
void ordenacion_maximo(int filas,tipos *energias); 
void ordenacion_minimo(int filas,tipos *energias);
Las funciones "ordenación mínimo" y "ordenación máximo" recorren la fila correspondiente a la energía seleccionada y realizan una ordenación de los valores (de menor a mayor o de mayor a menor según la función que seleccione el usuario) intercambiando los elementos según sea necesario para obtener el orden deseado. Al finalizar, imprimen los valores ordenados en pantalla.


El **sexto case**, realiza el cálculo de máximo y mínimos. Los pasos que sigue el programa son:
Pregunta si se quiere calcular un máximo o un mínimo

Se imprime el menú : menu_maximos_y_minimos(); y se desarrollará las distintas opciones de ese menú en función de si se pulse una u otra opción.
 Así mediante las siguientes funciones se calcularán los máximos y los mínimos: 
float valor_maximo(int filas,int columnas,int filas2,int columnas2,tipos *energias);
float valor_minimo(int filas,int columnas,int filas2,int columnas2,tipos *energias);

Se podrá realizar máximos y mínimos mensuales, en un periodo de meses o globales.

-La función funciona se implementa de la siguiente manera en caso de hacer un máximo o mínimo mensual:
max_year=valor_maximo(0,z-1,16,z,energias);
min_year=valor_minimo(0,z-1,16,z,energias);
En estas funciones z es el número del mes que introduce el usuario.

-En caso de hacer un máximo o mínimo entre periodos:
min_year=valor_minimo(0,z,16,f,energias);
max_year=valor_maximo(0,z,16,f,energias);

En estas funciones z y f son los números de los meses que constituyen el periodo en el cual se quieren ver los máximos o los mínimos.
-En caso de hacer un máximo o mínimo entre periodos:
min_total=valor_minimo(0,0,16,24,energias);	
max_total=valor_maximo(0,0,16,24,energias);
Se ha escogido esta función porque se pueden cambiar los límites de los datos y así poder calcular el máximo en cualquier fila o columna. Además que con tipos *energias se permite trabajar con la estructura donde se han almacenado los datos.

Si el usuario **pulsa 7**, le saldrá en pantalla un menú con las tres opciones que el usuario puede realizar: 
1-Imprimir todos los datos ordenadores en meses
2-Imprimir los datos de un mes
3-Imprimir los datos de una energía
La función asociada a mostrar por pantalla el menú es: void imprimir_datos_fichero()
Según la opción seleccionada por el usuario se le mostrarán los respectivos datos por pantalla.
Si el usuario escoge la opción 2 se le preguntará qué año y qué mes quiere, y el usuario deberá poner el año y pulsar el mes que desee, si pulsa un número que no esté entre el 1 y el 12 o escriba un año que no sea ni 2021 ni  2022 se le mostrará en pantalla el mensaje: Mes inválido y Year invalido.

Si escoge la opción 3 se le pedirá que ingrese el tipo de energía y para ello deberá escoger un número entre el 1 y el 17 ,si se introduce un número que no esté entre esos valores  aparecerá el siguiente mensaje por pantalla: Opcion invalida.


El **octavo case** permite imprimir los datos guardados en los ficheros que almacenan datos de cálculos estadísticos. Los pasos que sigue el programa son:
Si el usuario pulsa 1 se imprimirán los datos y si pulsa 2 se sale de la consulta de datos.
Se usará la siguiente función  void imprimir_archivo_pantalla(char* archivo);
Esta función recorrerá los archivos y se irá imprimiendo en el compilador los datos que había almacenados en el fichero. 



Los cambios de menús se realizarán mediante la siguiente manera:
int cerrar(int k);//cerrados de sesión y menú
Se usa la función anterior ya que permite mediante la pulsación de 1 o 2 seguir en el programa o cambiar de acción en él.

La dinámica del sistema se realiza mediante un bucle do while.


