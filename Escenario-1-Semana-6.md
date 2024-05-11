# Objetivo

Determinar numero de usuarios concurrentes que la aplicación soporta sin degradar su rendimiento.

# Objetivos específicos

* Determinar cantidad de usuarios concurrentes cuyo porcentaje de respuestas validas (respuestas del servidor con status 201) retornadas por el endpoint de carga de videos sea del 95% como mínimo.
* Determinar la cantidad de usuarios para que la latencia del servicio no supere 10000 ms.

# Descripción general
Implementar pruebas de rendimiento que permitan evaluar y determinar las capacidades y limitaciones en los tiempos de respuestas (latencia) y capacidad de procesamiento de un Rest API para el procesamiento asíncrono o en batch de archivos de videos. 

# Tipos de pruebas a realizar

Pruebas de capacidad. Se busca encontrar la capacidad máxima de usuarios concurrentes, que quieran editar videos, que soporta el sistema.

# Criterios de aceptación

1. Se encontró una cantidad máxima de usuarios concurrentes donde el sistema se mantiene estable (5000ms de tiempo de respuesta promedio y 95% de respuestas válidas).
2. El uso de la CPU y la RAM no deben superar el 60% y 60% respectivamente.
3. Cuando se supera el CPU y la RAM la aplicación hace autoscaling

# Datos de prueba

Archivos de video pequeños de 20 segundos y cuyo peso sea de máximo 3Mbs.

# Iteraciones

La idea es hacer varias iteraciones con dos objetivos:

1. Encontrar la cantidad máxima de usuarios concurrentes donde el sistema se mantiene estable. Esto debe suceder una cantidad indefinida de veces hasta cumplir el objetivo.
  1. La primera iteración empieza con 100 usuarios concurrentes.
  2. Se duplica la cantidad de usuarios concurrentes. Si no cumple con los objetivos planteados se reduce a la mitad entre la anterior iteración y la actual.
  3. Se va probar hasta máximo 1000 usuarios concurrentes. 
2. Verificar si la cantidad máxima encontrada si cumple con los objetivos de 5000ms y 95% de respuestas válidas. Esto debe poderse replicarse 3 veces seguidas obteniendo los mismos resultados.

# Configuración del sistema

- El sistema debe estar desplegado de manera reciente.
- Todos los contenedores deben estar sanos.
- El grupo de instancias tiene una sola instancia corriendo en este momento.
- Las herramientas para hacer las pruebas de carga sobre la aplicación están configuradas correctamente.

# Herramientas para la prueba

Pruebas de carga: 
- Gatling

APM:

- Observabilidad de Google Cloud

# Métricas

- Tiempo promedio de respuesta
- Cantidad de memoria siendo usada
- Cantidad de CPU siendo usado
- Porcentaje de respuestas válidas (no 500)
- Cantidad de usuarios concurrentes
- Cantidad de solicitudes por minuto

# Riesgos

- El tamaño de los videos no hará parte del análisis
- No se van a medir tiempos de procesamiento

# Entorno

Las pruebas se dispararán a las máquinas virtuales que están montadas en GCP. Las máquinas requeridas son:

- Instance Group de la API con autoscaling
- VM de Autenticador 
- VM de worker de celery

Esto se hará desde el computador local de el tester que es capaz de correr y configurar [gatling](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/blob/develop/load-tests/src/gatling/kotlin/cloud/Escenario1Simulation.kt).

# Resultados

Las pruebas se hicieron con Gatling desde una máquina local. [código](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/blob/develop/load-tests/src/gatling/kotlin/cloud/Escenario1Simulation.kt)

## iteración 1 *máximo usuarios concurrentes para tener una latencia < 20ms*

- Tiempo promedio de respuesta
- Cantidad de memoria siendo usada
- Cantidad de CPU siendo usado
- Porcentaje de respuestas válidas (no 500)
- Cantidad de usuarios concurrentes
- Cantidad de solicitudes por minuto

| Usuarios Concurrentes | Incremento | Tiempo por incremento | Cantidad de incrementos |
| ----------------------| ---------- | --------------------- | ----------------------- |
| 75 | 5 | 25 | 10 |


```kotlin
init {
    setUp(
      signupLogin.injectOpen(atOnceUsers(1)),
      processVideo.injectClosed(
        incrementConcurrentUsers(5)
          .times(10)
          .eachLevelLasting(25)
          .separatedByRampsLasting(2)
          .startingFrom(75)
      )
    ).protocols(httpProtocol)
  }
```

En el primer caso, como se ve en el snippet de código superior, se modificó el escenario1 para que corriera empezando con 75 usuarios concurrentes, incrementando de a 5 y haciendo este incremento 10 veces. Esto lo llevaría a un límite superior de 125 usuarios concurrentes.

Los resultados se pueden explorar en el siguiente zip:

[iteracion1Escenario1.zip](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/files/15215098/iteracion1Escenario1.zip)

Conclusiones: 

1. Tenemos un pico de errores al iniciar la aplicación
2. SQLAlchemy se satura con la cantidad de sesiones activas    
    ![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/e538fa95-36c9-4fa6-82f9-509aa5dda8a8)
3. El auto escalamiento es difícil de medir con esta prueba pues nuestras máquinas demoran alrededor de 5 minutos en levantarse.
    1. Esto es debido a la estrategia que implementamos para correrlas, pues corremos docker compose dentro de una máquina virtual. Para esto se podría reestructurar la arquitectura en fin de usar otro tipo de orquestradores de servicios de docker.
4. La primera iteración de la prueba tiene un mal desempeño por lo visto en el punto anterior. Las siguientes iteraciones de la prueba tienen un desempeño mucho mejor.
    ![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/3a815ad2-2a0c-4452-a5ab-e1c216710c0c)
    ![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/48c66bad-06b8-4bd7-bc91-aecfbf0724ac)
5. El auto escalamiento funciona como se espera.
    
    ![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/b78a4ffa-5cbd-46db-b6a6-a0d0c6f0f734)

## Iteración 2 *Misma cantidad de usuarios, pero ajustando SQLAlchemy*

| Usuarios Concurrentes | Incremento | Tiempo por incremento | Cantidad de incrementos |
| ----------------------| ---------- | --------------------- | ----------------------- |
| 75 | 5 | 25 | 10 |


```kotlin
init {
    setUp(
      signupLogin.injectOpen(atOnceUsers(1)),
      processVideo.injectClosed(
        incrementConcurrentUsers(5)
          .times(10)
          .eachLevelLasting(25)
          .separatedByRampsLasting(2)
          .startingFrom(75)
      )
    ).protocols(httpProtocol)
  }
```

Se quería probar haciendo cambios para optimizar SQLAlchemy y tuvimos resultados exitosos. Los resultados se pueden ver en este zip.

[iteracion2Escenario1.zip](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/files/15215184/iteracion2Escenario1.zip)


Conclusiones:

1. La cantidad de errores 500 bajó sustancialmente. Pasó del 30% de los llamados a ~5%.
2. Con 3 instancias somos capaces de soportar alrededor de 125 usuarios concurrentes con 95% de respuestas válidas y alrededor de 10000ms de latencia. 

Cantidad de instancias al final:

![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/ee5467f2-a644-43d5-b8ed-1169f5aee119)

Cantidad de CPU promedio:

![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/28f1381f-9f3a-4d10-adfe-8289e70ea78e)


## Iteración 3 *Explorar cantidad máxima de usuarios concurrentes con 3 instancias*

| Usuarios Concurrentes | Incremento | Tiempo por incremento | Cantidad de incrementos |
| ----------------------| ---------- | --------------------- | ----------------------- |
| 125| 25| 10 | 20 |

```kotlin
init {
    setUp(
      signupLogin.injectOpen(atOnceUsers(1)),
      processVideo.injectClosed(
        constantConcurrentUsers(0).during(10),
        incrementConcurrentUsers(25)
          .times(11)
          .eachLevelLasting(10)
          .separatedByRampsLasting(5)
          .startingFrom(125)
      )
    ).protocols(httpProtocol)
  }
```

Queremos probar la cantidad de usuarios concurrentes máximo que puede aguantar la aplicación con una cantidad en incremento de usuarios y teniendo 3 instancias al mismo tiempo bajo un balanceador de carga

Pueden ver un ejemplo de los resultados de prueba:

[escenario1iteracion3.zip](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/files/15053506/escenario1iteracion3.zip)

Conclusiones: 
1. La carga incremental, de 25 en 25, llegó a su límite alrededor de los 300 usuarios concurrentes. En este caso el uso de CPU subió por encima de 100% y la máquina empezó a declinar peticiones. Hay una correlación con los errores en Gatling y el consumo de CPU del monitoreo de GCP.
    ![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/d73e4545-8ea3-4e84-8f66-d54400cc9bb1)
    ![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/eb7b710f-e3f0-403c-9363-cab58971a7d4)
2. Hay un porcentaje de respuesta negativa de la máquina estable, indiferente a la cantidad de usuarios concurrentes.
    ![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/d3f9f113-b109-4d9d-b764-99ae22d5475d)

[iteraction3Escenario1.zip](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/files/15215239/iteraction3Escenario1.zip)

## Conclusiones generales

1. Hay una constante de errores 504 y 503, que pueden estar ligados al balanceador de carga
2. Tener 3 instancias NO triplicó la cantidad de carga que soporta el servicio, el balanceador garantiza que la mayoría de las peticiones se respondan.
3. Teníamos un error en la implementación de SQLAlchemy que se evidenció teniendo más carga y mas solicitudes que en las pruebas pasadas.
4. La aplicación NO es capaz de soportar 300 usuarios concurrentes.

Para veríficar lo último se corrio el escenario 1 con 300, 200 y 125 concurrentes
```kotlin
 init {
    setUp(
      signupLogin.injectOpen(atOnceUsers(1)),
      processVideo.injectClosed(
        constantConcurrentUsers(0).during(20),
        constantConcurrentUsers(300).during(120),
      )
    ).protocols(httpProtocol)
  }

```

300 concurrentes

![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/06f23e77-8d5a-4e6b-bf43-f9deb03b9c6a)

200 concurrentes

![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/6adbc496-e072-4452-afe1-e5ff1bf66e7f)

125 concurrentes

![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/efe81a38-db30-40bb-a74d-40436ff18ce0)

Como vemos, la cantidad de usuarios concurrentes parece no afectar la respuesta, siempre hay un pico de errores al principio y después se estabiliza la aplicación. Revisando las respuestas que recibe Gatling, este recibe varias veces lo siguiente:

![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/5c107290-00d0-4cc4-9813-e3e597b0a3d1)

[iteracionFinalEscenario1.zip](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/files/15215420/iteracionFinalEscenario1.zip)

Al revisar los SLAs de Cloud Storage nos damos cuenta que la cantidad de archivos que se pueden subir de manera concurrente puede estar limitándonos. En la [documentación](https://cloud.google.com/storage/quotas) se especifica que se pueden hacer 1000 inserciones por segundo, cuando estas son archivos con nombre distintos, pero cuando los archivos tienen el mismo nombre la inserción de archivos se limita a 1 por segundo. En nuestro caso, puesto que nosotros le agregamos un timestamp que va a hasta los segundos, es posible que varios usuarios concurrentes compartan el mismo timestamp y nombre de archivo. Para solucionar esto se añadieron milisegundos al nombre de las instancias y se corrieron las mismas pruebas anteriores.

Se pueden ver los resultados después de aplicar los cambios (cambiar el nombre de los archivos). Ahora no falla por la conexión con Cloud Storage sino por la capacidad del API misma. La capacidad máxima con una tasa de error relativamente baja es entre 150 y 200 usuarios concurrentes. 

[IteracionExtraEscenario1.zip](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/files/15215499/IteracionExtraEscenario1.zip)

### Cuellos de botella

1. Guardado de imágenes
    - Pensábamos que subir las imágenes a Cloud Storage podría solucionar nuestros problemas de latencia síncrona en el guardado de archivos, pero esto se empeoró por lo que ahora se hacen llamados a la API de Cloud Storage. 
    - No son sólo los guardados sino las lecturas, pues hemos visto un incremento en el tiempo promedio que le toma a celery terminar una tarea (35s a 100s).
    - Además, el tipo de prueba implica que tenemos un sólo usuario que hace la concurrencia (pues los workers comparten el token). Esto implica que es posible que varios usuarios concurrentes de la prueba suban el mismo archivo. Limitando la calidad de las pruebas.
2. La manera en que usamos SQLAlchemy lleva a errores 500, pues algunas instancias mantienen más de 5 usuarios concurrentes al tiempo. Esto generaba un error en la API. Se solucionó, en parte, cambiando la implementación de las sesiones, pero vale la pena investigar de manera mas profunda cual debería ser la capacidad de del queue pool de SQLAlchemy. Esta debería estar atada a la cantidad de respuestas que puede tener en simultáneo. 
3. Capacidad de cpu:
    - Hay máquinas de GCP que tiene mejor balances de CPU/RAM, puede nos sean útiles. 
    - El CPU que usamos sigue siendo altísimo para la cantidad de usuarios concurrentes.
4. El planteamiento del escenario, pues se corren varios usarios concurrentes pero todos comparten las mismas credenciales. Esto puede estar alejado del mundo real. 


