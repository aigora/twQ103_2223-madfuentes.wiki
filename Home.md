# Instrucciones de uso del programa.

En la primera pantalla aparecerá el banner con el nombre del proyecto y un breve subtítulo.

![banner](https://github.com/aigora/twQ103_2223-madfuentes/assets/61664059/8557b8d4-fef5-4666-8a0d-3174190015f5)

Pulsando cualquier tecla aparecerá el menú principal, en el cual hay 4 opciones, con la primera podrás cargar los ficheros deseados, con la segunda accedes a la visualización de datos, con la tercera opción podrás acceder a una serie de estadísticas que calculará el programa mediante el uso de funciones, finalmente con la cuarta opción podrás cerrar el programa.

![menu principal](https://github.com/aigora/twQ103_2223-madfuentes/assets/61664059/076a4d02-82ae-4fad-a3ec-7f2d7253deea)

Entrando al submenú de carga de ficheros observamos que se disponen de 4 opciones, con las que se puede cargar un único fichero mensual, cargar todos los ficheros dentro de un año y un mismo distrito, comprobar qué y cuántos ficeros se han cargado correctamente y por último volver al menú principal.

![submenucargadeficheros](https://github.com/aigora/twQ103_2223-madfuentes/assets/61664059/cf1e0270-e572-4225-9d2d-4dadd9202382)

Para cargar correctamente el fichero, debes escribir correctamente su nombre.

![opcion1submenucargadeficheros](https://github.com/aigora/twQ103_2223-madfuentes/assets/61664059/d73513a9-7a72-4be7-b19a-93d022a779aa)

Para cargar anualmente un distrito, solamente hay que escribir correctamente el nombre del distrito y el año.

![opcion2submenucargaficheros](https://github.com/aigora/twQ103_2223-madfuentes/assets/61664059/750ef27c-3115-4c75-9053-13bc3da48e66)

Con la tercera opción se comprueba los ficheros que han sido correctamente cargados

![opcion3submenucargadeficheros](https://github.com/aigora/twQ103_2223-madfuentes/assets/61664059/de402245-6b21-4c8b-bffb-a3648b8f56dc)

Y con la última opción se vuelve al menú principal.

Accediendo a la segunda opción del menú principal se llega al submenú de visualización de ficheros, dentro del cual hay dos opciones para la visualización.


![submenuvisualizaciondedatos](https://github.com/aigora/twQ103_2223-madfuentes/assets/61664059/bb2a32fd-9ecf-47d2-8ae9-51ae466672ca)


![elegirficheromensual](https://github.com/aigora/twQ103_2223-madfuentes/assets/61664059/c9eab205-87e8-4aac-9ce6-b5fea2585d62)


![ficheromensualconresaltados](https://github.com/aigora/twQ103_2223-madfuentes/assets/61664059/84507da4-f5c6-4487-8e96-e601535ec65d)

Con la primera opción te saldrá una pantalla que mostrará los ficheros correctamente cargados y donde se tendrá que elegir el fichero el cual quieres que sea mostrado en la pantalla; una vez se muestra en la pantalla, los datos que se consideren fuera del rango óptimo se mostrarán con un fondo rojo.


![mostrardatoespecifico](https://github.com/aigora/twQ103_2223-madfuentes/assets/61664059/fb58bca1-f771-42cf-b78a-8db32a6df293)


![datoespecificomostrado](https://github.com/aigora/twQ103_2223-madfuentes/assets/61664059/a79f73d2-f784-475c-b1aa-a9120dd8384d)

Con la segunda opción podemos mostrar el dato exacto que queremos rescatar, simplemente hay que seleccionar el parámetro que se quiere observar, así como el distrito, el año, el mes y la fuente.

Con la tercera opción dentro del submenú de visualización se vuelve al menú principal.

Accediendo a la tercera opción del menú principal entramos en el submenú de estadísticas, dentro del cual hay 3 opciones.

![submenuestadisticas](https://github.com/aigora/twQ103_2223-madfuentes/assets/61664059/e1c6350b-e835-48ea-ac2e-7dfd2aace253)

Con la primera opción obtendremos una serie de estadísticas de un fichero, pero previamente hay que seleccionar el fichero en concreto con el que queremos trabajar.

![preseleccionestadisticasbasicas](https://github.com/aigora/twQ103_2223-madfuentes/assets/61664059/cadbcb78-bf24-4e35-8244-f545a4c9003f)

Dentro de las estadísticas que obtenemos están: la moda, la media, la mediana, el máximo y el mínimo.

![estadisticasbasicasdistritoymes](https://github.com/aigora/twQ103_2223-madfuentes/assets/61664059/a35f4d77-377a-4215-9a4b-37ec41d01a20)


Con la segunda opción obtenemos la tendencia anual de cada fuente.


![tendencia anual](https://github.com/aigora/twQ103_2223-madfuentes/assets/61664059/3ee693bf-c690-473d-9a94-5fbf6f96d610)

Y por último con la tercera opción volvemos al menú principal.

Donde podemos realizar cualquiera de las acciones previamente explicadas o bien con la cuarta opción dentro del menú principal, cerrar el programa.

# Estructura del código

Contamos con un menú principal y 3 submenús (carga de ficheros, visualización de ficheros y análisis estadístico). Cada uno de los menú está compuesto de un switch-case con 3 ó 4 opciones. Si no se elige la opción Salir/volver, el menú se muestra una y otra vez utilizándose para ello un do-while.

Hay 3 estructuras principales que son: **fuente**, **distrito** y **estadisticas**.
* La estructura fuente contiene los parámetros importantes de la fuente (pH, Conductividad, Turbidez y Coliformes) así como su nombre.
* La estructura distrito contiene el nombre del distrito, el año, el mes y un vector de 50 estructuras fuente.
* La estructura estadisticas es independiente de las dos estructuras anteriores y se utiliza para el cálculo de las estadisticas básicas (máximo, mínimo, media, mediana y moda).

Todo el programa se encuentra organizado en funciones. Desde cada uno de los switch-case se llama a las funciones correspondientes de los diferentes subgrupos.

Las funciones principales son: **main**, **carga_ficheros**, **visualizacion_ficheros** y **estadistica_ficheros**.

Estas cuatro funciones son las que contienen los switch-case indicados anteriormente.

## Función carga_ficheros
```
void carga_ficheros(struct distrito distrito_cargado[100]);
```
En esta función se hacen las llamadas a:
```
struct distrito cargar_fichero_nuevo(char nombre_fichero[32])
```
Es una función para leer el fichero de datos mensual y transformarlo a la estructura distrito para almacenarlo y tenerlo disponible durante la ejecución del programa.

Dentro del switch-case de la función **carga_ficheros** hacemos las carga simple o la carga múltiple. Ambas cargas se almacenan en un vector de ```struct distrito distrito_cargado[100]``` definido en la función **main**.

## Función visualizacion_ficheros
```
void visualizacion_ficheros(struct distrito distrito_cargado[100]);
```
En esta función se hacen llamadas a:
```
void imprimir_fichero_mensual(struct distrito mi_distrito);
```
En esta función se recorre la estructura distrito seleccionada y se imprime. Antes de imprimir, se revisan los parámetros para comprobar si están dentro de los límites establecidos en el programa (alertas). Si los valores están fueran de ellos se resaltan con un fondo rojo y la letra en amarillo.
```
void imprimir_dato(struct distrito mi_distrito, int indice, char *dato);
```
Esta función coge los parámetros de entrada que le indica el usuario (Fuente, año, mes, distrito, etc), haciendo una búsqueda sobre los ficheros cargados, y proporciona el dato específico.

## Función estadistica_ficheros
```
void estadisticas_ficheros(struct distrito distrito_cargado[100]);
```
Esta función hace llamadas a:
```
struct estadisticas obtener_valores_estadisticos(float datos_estadistica[50], int num_fuentes);
```
Esta función devuelve una estructura estadisticas donde se han almacenado los datos procesados de un vector de 50 float que se suministra como argumento. Para ello se utilizan 5 algoritmos diferentes para la obtención del máximo, mínimo, media, mediana y moda.
```
void imprimir_valores_estadisticos(struct distrito mi_distrito);
```
Esta función utiliza la función obtener_valores_estadisticos para cada uno de los 4 parámetros (**pH**, **Conductividad**, **Turbidez** y **Coliformes**)
```
void regresion_lineal(struct distrito distrito_cargado[12]);
```
Esta función calcula la tendencia buscando la recta de ajuste por el método de mínimos cuadrados. La formula utilizada es:
`m = (n * Σ(xy) - Σx * Σy) / (n * Σ(x^2) - (Σx)^2)`


## Funciones banner y menus
```
void banner(void);
```
Esta función se llama desde la función **main** y contiene el llamado ascii art para mostrar el banner del programa.
```
void menu_principal(void);
void menu_carga_ficheros(void);
void menu_visualizacion_datos(void);
void menu_estadisticas(void);
```
Las diferentes funciones menús contienen el código que se muestra por pantalla tanto del menú principal como de los 3 submenús.

