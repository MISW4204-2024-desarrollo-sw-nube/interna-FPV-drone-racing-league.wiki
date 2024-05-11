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
- Instance Group de workers
- Cloud Pub/Sub

Las máquinas que estamos usando ahora son para el instancgroup de la API, e2-micro, es decir que tienen hasta 1VCPU y 1GB de RAM.
Esto lo hicimos para economizar nuestros créditos de GCP puesto que ya se nos han acabado.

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
        constantConcurrentUsers(0).during(10),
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

[escenario1Iteracion1.zip](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/files/15284377/escenario1Iteracion1.zip)

Conclusiones: 

1. Tenemos un pico de respuestas rápidas al iniciar la aplicación. 
    ![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/9f5ca8dd-5aec-491e-8233-3318b910f06a)
2. El autoescalamiento funciona mucho mejor pues se demora menos en escalar.
    1. Ahora usamos imágenes de máquinas de GCP que tienen todas las imágenes de Docker compiladas, haciendo que la ejecución sea rapidísima. 
5. El auto escalamiento funciona como se espera.
    ![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/b78a4ffa-5cbd-46db-b6a6-a0d0c6f0f734)
6. Hay un mejor desempeño, en tiempo de respuesta pero tenemos respuestas muy demoradas y bastantes errores 504. Deben ser del balanceador de carga.
7. Hay una descarga desigual de carga, us-west-1 recibe el doble que us-east-1.
    ![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/c9709131-c95d-485d-b5c2-89196ce504cb)

Logs Load Balancer:

En la siguiente imagen podemos ver algunos de los logs que tenemos sobre errores en el balanceador de carga

### Failed to connect to backend
![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/e9149f90-70d7-43ee-a681-d67bafe7b3a8)
### Client timed out
![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/6c95629b-fe25-4375-aae0-0294680d193a)
### Response sent by backend
![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/00acecd1-943c-4644-b4fb-c40c72f5ef86)


[escenario1Iteracion1.zip](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/files/15284396/escenario1Iteracion1.zip)

## Iteración 2 *Misma cantidad de usuarios pero con ajustes del balanceador de carga*

Ajustes del balanceador: 

1. Repartir carga por cantidad de solicitudes
2. Aumentar el tiempo para un timeout
3. Cambiar la manera en que se reparte la carga en los backends

| Usuarios Concurrentes | Incremento | Tiempo por incremento | Cantidad de incrementos |
| ----------------------| ---------- | --------------------- | ----------------------- |
| 75 | 5 | 25 | 10 |


```kotlin
init {
    setUp(
      signupLogin.injectOpen(atOnceUsers(1)),
      processVideo.injectClosed(
        constantConcurrentUsers(0).during(10),
        incrementConcurrentUsers(5)
          .times(10)
          .eachLevelLasting(25)
          .separatedByRampsLasting(2)
          .startingFrom(75)
      )
    ).protocols(httpProtocol)
  }
```

Resultados:

[escenario1Iteracion2.zip](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/files/15284505/escenario1Iteracion2.zip)

Conclusiones:

1. La cantidad de erores aumentó
2. La latencia de las respuestas disminuyó bastante, de un promedio de 30s a <6s. Esto puede relejar una configuración de timeouts.
3. La distribución de carga de los balanceadores no es homogenea. Las instancias de la zona us-west-1 reciben menos carga y no tienen necesidad de escalar
4. El tiempo que se demora el servicio en responder en us-east-1 vs us-west-1 es alto. En el primero dura alrededor de 1s, mientras que en el segundo dura alrededor de 3s.

![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/aa9f4501-2a94-4cbc-b73f-871af3e76c96)

Instancias us-west-1

![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/5e89cf51-2987-4245-a12a-374cea742fc4)

Instancias us-east-1 

![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/f551eda3-3436-4a4d-a9cf-a62bbb95b86b)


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

Con una carga tan alta como la anterior se logró hacer que las instancias de us-west-1 escalaran, puesto que el balanceador al tener tanta carga se vio forzado a repartirla mas equitativamente hacia ambos instance groups.

![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/6a4f7b22-f6d3-4fb2-836d-760fdcb68ad8)

![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/92e0a94e-492d-4e34-94dc-6c62cee2f672)

![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/3ba1a84f-1296-4dc5-a812-894f662731ac)


Conclusiones: 
Ha disminuido sustancialmente la cantidad de usuarios concurrentes que se soportan en la aplicación. Esto se puede explicar con los cambios que se hicieron a nuestras instancias, ya que ahora usamos e2-micro.

[escenario1Iteracion3.zip](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/files/15284506/escenario1Iteracion3.zip)

## Conclusiones generales

1. Han bajado los errores del servicio sustancialmente
2. La aplicación es capaz de soportar una fracción de la carga anterior, pues se le recortaron los recursos sustancialmente.
3. El balanceador de carga tiene dificultad repartiendo la carga de manera equitativa entre regiones pues una está mucho más lejos que la otra y añade una latencia sustancial.

Para verificar la carga mínima corrimos la siguiente prueba:

```kotlin
    setUp(
      signupLogin.injectOpen(atOnceUsers(1)),
      processVideo.injectClosed(
        constantConcurrentUsers(0).during(10),
        incrementConcurrentUsers(5)
          .times(20)
          .eachLevelLasting(5)
          .separatedByRampsLasting(5)
          .startingFrom(5)
      )
    ).protocols(httpProtocol)
```

60 usuarios concurrentes


![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/59756d23-ded6-4d03-b55b-dceb8d63ce5a)

Como vemos, la cantidad de usuarios concurrentes parece no afectar la respuesta, siempre hay un pico de errores al principio y después se estabiliza la aplicación. Revisando las respuestas que recibe Gatling, este recibe varias veces lo siguiente:

[escenario1IteracionFinal.zip](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/files/15284518/escenario1IteracionFinal.zip)

![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/e62a89f5-4aa1-413a-be4d-5265763189f6)

![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/9ded4525-2651-48f8-a374-72b40ded9b21)


### Cuellos de botella

1. Guardado de imágenes
    - Pensábamos que subir las imágenes a Cloud Storage podría solucionar nuestros problemas de latencia síncrona en el guardado de archivos, pero esto se empeoró por lo que ahora se hacen llamados a la API de Cloud Storage. 
    - No son sólo los guardados sino las lecturas, pues hemos visto un incremento en el tiempo promedio que le toma a celery terminar una tarea (35s a 100s).
    - Además, el tipo de prueba implica que tenemos un sólo usuario que hace la concurrencia (pues los workers comparten el token). Esto implica que es posible que varios usuarios concurrentes de la prueba suban el mismo archivo. Limitando la calidad de las pruebas.
3. Capacidad de cpu:
    - Hay máquinas de GCP que tiene mejor balances de CPU/RAM, puede nos sean útiles. 
    - Bajar el CPU para ahorrar nuestros créditos de GCP redujo la capacidad de procesamiento de nuestra aplicación.


