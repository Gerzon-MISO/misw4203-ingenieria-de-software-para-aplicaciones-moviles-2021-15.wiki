# Resultados de la ejecución de la estrategia de pruebas.

## Pruebas Funcionales de aceptación

Se deja evidencia de la ejecución de las pruebas funcionales de las Historias de usuario HU04 (Consultar la información detallada de un artista), HU06 (Consultar información detallada de coleccionista) y HU07 (Crear album) en un dispositivo físico, instalando la aplicación desde el APK que fue generado en el release v3.0.

Enlace al [vídeo](https://youtu.be/20IE6pou3Zc)


## Pruebas ROBO de perfilamiento


#### Parametros, pasos y/o eventos

* Para estas pruebas se utilizo la plataforma de servicios en la nube Firebase. En la cual se introdujo el APK de la versión 3 de la aplicación.

* Se escogio como dispositivo un PIXEL 3 de caracteristicas virtuales con nivel de API 28

* A continuación se encuentra el link del video de los pasos realizados por las pruebas ROBO

    Enlace al [vídeo](https://youtu.be/044fwZTDXpw)

    En el video se puede apreciar una cantidad significante de eventos que validan el correcto funcionamiento de la app. Sobretodo para las HU de interes de los sprint 1, 2 y 3.

* También se pueden resumir los estados o pasos realizados en las pruebas con el siguiente diagrama:
    ![V3_ROBO_STEPS](./images/robo_sprint_3.png)

#### Metricas

* Las pruebas arrojaron resultados favorables y sin issues significativos. Se realizaron en total 234 acciones y se visitaron 38 pantallas en total. Lo anterior se puede corroborar en el siguiente link, el cual contiene todos los registros de los eventos realizados:
    Enlace los [registros](./files/v3_testlab_logs.txt)

* Las estadisticas de rendimiento en dispositivos virtuales no son compatibles con Test lab. Por lo anterior, y para conocer mas a detalle sobre éstas metricas, remitirse a la sección de pruebas de perfilamiento realizados en Android-Studio.
    ![no_metrics](./images/no_metrics_firebase.png)

* Se encontraron 12 problemas menores relacionados al atributo de accesibilidad de la aplicación. Adicionalmente tambien se puede observar el resultado de 6 advertencias relacionadas a tamaño de objetivos tactiles y 2 de etiquetas de contenido.

    ![accesibilidad_problemas](./images/resultados_boto_acc_s3.png)

    ![img_accesibilidad](./images/acc_tact_s3_1.png)

    ![img_accesibilidad2](./images/et_acc_cont_s3_1.png)

* De los anteriores issues se procedio a corregir el del contraste del boton "GUARDAR" en las HU de crear track (HU008) y crear album (HU007). Para los demas issues no se implementaron modificaciones, ya que hay que tener en cuenta lo siguiente:

    * El tamaño de los "Hint" de los "EditText" no puede modificarse debido a que tienden a ser textos largos. Al aumentar su tamaño, el texto se saldria del tamaño de la pantalla.
    * El modal de selección de fecha se hace de acuerdo a la documentación de Android Studio, y los colores resultantes no se modifican debido a ser un componente externo
    * Algunos textos se sobreponen con la imagen por defecto de portada de album, siendo estos dos de colores similares. Esto solo ocurre mientras la imagen final carga y reemplaza la de defecto, permitiendo que el texto sea legible.
    * Etiquetas de contenido del menu de navegación se repite con el titulo de la ventana o fragmento al momento de listar cada uno de los modelos principales (Artista, coleccionista y album), cosa que como desarrolladores no consideramos un issue de accesibilidad, ya que el titulo ayuda a identificar el estado de la aplicación en cuanto a navegación se refiere.



## Pruebas E2E con Espresso

Se realizan las pruebas E2E con Espresso con resultados satisfactorios, para las HU04 (Consultar la información detallada de un artista), HU06 (Consultar información detallada de coleccionista) y HU07 (Crear album), obteniendo las siguientes evidencias sobre la ejecución en el IDE con un dispositivo emulado. 

Enlace al [vídeo](https://youtu.be/L1tsc4wrw-U)

## Pruebas de Perfilamiento

### Parámetros, pasos y eventos

- Se procedió a observar distintos eventos en la aplicación en 3 dispositivos diferentes para detectar posibles areas de mejoras u optimizaciones a se realizadas.
- Los dispositivos utilizados fueron:
	 
| Dispositivo  | API |
|:--|:--|
| Emulador de Android |  API 30|
|  Xiaomi K20 Pro|  API 28 |
| SM-G610M | API 24 |
| Mi 10T | API 26 |

- Posteriormente se observaron los resultados y se compararon las gráficas proporcionadas por el Profiler.


### Resultados obtenidos

Los eventos probados por Historias de Usuario fueron los siguientes:


### Conclusiones e Issues
