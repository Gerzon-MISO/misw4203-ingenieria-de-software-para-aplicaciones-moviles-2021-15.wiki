# Resultados de la ejecución de la estrategia de pruebas.

## Pruebas Funcionales de aceptación

Se deja evidencia de la ejecución de las pruebas funcionales de las Historias de usuario HU03 (Listar Artistas), HU05 (Listar coleccionistas) y HU08 (Asociar tracks a un album) en un dispositivo físico, instalando la aplicación desde el APK generado en el release v2.0.

Enlace al [vídeo](https://youtu.be/FiIgqdVSX8c)

## Pruebas ROBO de perfilamiento


#### Parametros, pasos y/o eventos

* Para estas pruebas se utilizo la plataforma de servicios en la nube Firebase. En la cual se introdujo el APK de la versión 2 de la aplicación.

* Se escogio como dispositivo un Nexus 5 de caracteristicas virtuales con nivel de API 22

* A continuación se encuentra el link del video de los pasos realizados por las pruebas ROBO

    Enlace al [vídeo](https://storage.cloud.google.com/test-lab-npv6x19ck970i-kary7s1nykfiz/web-build_2021-11-20T23%3A44%3A46.094Z_k1co%2FNexus5-22-en_US-portrait%2Fvideo.mp4)

    En el video se puede apreciar una cantidad significante de eventos que validan el correcto funcionamiento de la app. Sobretodo para las HU de interes de los sprint 1 y 2.

* También se pueden resumir los estados o pasos realizados en las pruebas con el siguiente diagrama:
    ![V2_ROBO_STEPS](./images/v2_states_app.png)

#### Metricas

* Las pruebas arrojaron resultados favorables y sin issues significativos. Se realizaron en total 262 acciones y se visitaron 27 pantallas en total. Lo anterior se puede corroborar en el siguiente link, el cual contiene todos los registros de los eventos realizados:
    Enlace los [registros](https://00f74ba44b39883717ac3a7e9f3e1f293d0e56f63c-apidata.googleusercontent.com/download/storage/v1/b/test-lab-npv6x19ck970i-kary7s1nykfiz/o/web-build_2021-11-20T23:44:46.094Z_k1co%2FNexus5-22-en_US-portrait%2Flogcat?jk=AFshE3UE1_LD63U8EudvZ-XwPhRtEmIL_KYFmpyw_M0Q1Zs2C81vyEYSlJKxwllfUaojzJyRF-eIpuafT2FfKbcctmYz4-M5I5Zq3GTPalPi9-m26taQHqx8nvbcTR8zd4LNI49dEEObqqN-zQAscnLQCC_Lco4e09D0Td90i-DUC4bU-WOrdVMk-S4q_oK2fR-HpISN2Z95Jmq6Axeg0PATt8ldp4EoZPF0oNX8LdIhyvBynUOnc_RNXrDyQPtZte3rIqkwIBYmj5UwiEinDITHpJwWWczEOK2ruiEfdipkMOdtFsQW98jFowENYpj1V3WKmiFn806ZP0lHyftsTV9L-O5e1gxLWJ1XJQjc1ol1VRUj0il3WUbzXK1z-8Q8gpR7JCghCj6VQZ17Oty0NfyaoxrxO-dzB0yo8d5iNWCyGq4rdsZ4lWpRne_Mbr7cbBn2CWP40qBFBBhIJX-wrUtKniO0m4vK6SfjQIhV_4OHboQJbdM14j1HVn9925vzgMTsXxsqJUWD3utPypIY4AYcbY9PIAVkHiK9UMyPgI_kT095JMNZrzDt7IJWqZQHdRwhPONtuecu1aA3xSdKMIzCA9n4xt343QZXWKYZcvrd40ugCwWXFkBfOtGnr0jdWGgA_vMhrW9IGonpllSuhOLsr2EZc6NXQlgk7STUxC5MHQieB6jZav0xnoDYgHY7ul4lhdDhFhwF1mCnvj9wqJQMbU6CxU-MNT-dTBmwppjnWINdDqlp-3DBrZdrK3q6txVHJuBCEkCfRX0ojfvwiH8yiSyMDi3y4uptntxaGsQAAcEDK8FaFBO-5DSVI-2czJvexQerjzteIBqR9oKOl87Z9hMYcpt4tWg37bwhk_iYykAOlxdiOHyzXS1bSABy4Tv-h1Dio_rZLxc56Idx2vD0PMVLDMkMQvYOQT_RQpCFYYYoBajL9Tu4GurDtoc-SFqX_ETBye-s0j-OvlRVYCXFDqAtbcy87HxnoLH-ShIzHt91BEI53tgxo5eNPmTRlHM2bPzuB9aOHAc89aPajcELVZBRfWlEaNRQt3xQyyN92r5vdgkhofI&isca=1)

* Las estadisticas de rendimiento en dispositivos virtuales no son compatibles con Test lab. Por lo anterior, y para conocer mas a detalle sobre éstas metricas, remitirse a la sección de pruebas de perfilamiento realizados en Android-Studio.
    ![no_metrics](./images/no_metrics_firebase.png)

* Se encontraron 10 problemas menores relacionados al atributo de accesibilidad de la aplicación. Mas especificamente relacionados a contraste bajo y etiquetas de contenido.

    ![accesibilidad_problemas](./images/problemas_accesibilidad.png)

    ![img_accesibilidad](./images/img_accesibilidad.png)


## Pruebas E2E con Espresso

TODO

## Pruebas de rendimiento y perfilamiento

TODO

***

