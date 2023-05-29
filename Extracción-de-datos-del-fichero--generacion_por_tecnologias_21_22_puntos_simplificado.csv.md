El guardado de datos del fichero generacion_por_tecnologias_21_22_puntos_simplificado.csv. En este únicamente se han cambiado las tildes y los espacios entre palabras se han sustituido por guiones.

Se realiza por un lado la lectura de datos en dos funciones una para leer fechas y otra para leer los datos de tipos de energías y las cantidades generadas. A su vez al leerlas mediante esas funciones se irán almacenando en una estructura denominada tipos y fechas.
typedef struct{
	int month;
	int year;
}fecha;
typedef struct {
    char tipo_energia[50];
   float cant_generada[24];
   fecha f[24];
} tipos;
Mediante estas funciones se produce la apertura del fichero y la lectura de los datos:
void guardar_datos_generacion_energias(tipos*datos);
void guardar_datos_generacion_fechas(fecha*f);

El guardado de los datos se realiza de la siguiente manera.
Primero se guardaran los datos de los tipos de energías y cantidades generadas mediante la siguiente función void guardar_datos_generacion_energias(tipos*datos);. Para ello nos situaremos con fseek para ver los bytes a partir de los cuales se va a leer. Estos bytes se han ido ajustando imprimiendo en el main todos los datos hasta ajustar con Hidráulica como el primer componente. Y posteriormente mediante un bucle while se irá recorriendo línea a línea y almacenando los datos en la estructura de datos.
    fseek(pf, 390, SEEK_SET);//situarnos en el fichero para que comience a leer y almacenar
 pos = ftell(pf);
    //printf("La posición actual del puntero es %ld bytes.\n", pos);
while ( linea_actual <= 23) {
	fscanf(pf,"%[^,],%f,%f,%f,%f,%f,%f,%f,%f,%f,%f,%f,%f,%f,%f,%f,%f,%f,%f,%f,%f,%f,%f,%f,%f\n",
        datos[linea_actual].tipo_energia, &datos[linea_actual].cant_generada[0],
        &datos[linea_actual].cant_generada[1], &datos[linea_actual].cant_generada[2],
        &datos[linea_actual].cant_generada[3], &datos[linea_actual].cant_generada[4],
        &datos[linea_actual].cant_generada[5], &datos[linea_actual].cant_generada[6],
        &datos[linea_actual].cant_generada[7], &datos[linea_actual].cant_generada[8],
        &datos[linea_actual].cant_generada[9], &datos[linea_actual].cant_generada[10],
        &datos[linea_actual].cant_generada[11], &datos[linea_actual].cant_generada[12],
        &datos[linea_actual].cant_generada[13], &datos[linea_actual].cant_generada[14],
        &datos[linea_actual].cant_generada[15], &datos[linea_actual].cant_generada[16],
        &datos[linea_actual].cant_generada[17], &datos[linea_actual].cant_generada[18],
        &datos[linea_actual].cant_generada[19], &datos[linea_actual].cant_generada[20],
        &datos[linea_actual].cant_generada[21], &datos[linea_actual].cant_generada[22],
        &datos[linea_actual].cant_generada[23]);
    // Leer los datos de la linea actual
    linea_actual++;
}
En segundo lugar se leerá la fecha y se almacenará mediante la siguiente función  void guardar_datos_generacion_fechas(fecha*f);. Se ha elegido esta función ya que  mediante un bucle scanf lee justo la línea de la fecha y la guarda.
             fseek(pf,216, SEEK_SET);
             pos=tell(pf);
                 printf("La posicion actual del puntero es %ld bytes.\n", pos);
                for(i=0;i<24;i++){
                    fscanf(pf,"%d-%d",&f[i].month,&f[i].year);
                    fscanf(pf,"%c", &lectura);
                    }
}
