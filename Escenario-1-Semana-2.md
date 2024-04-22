# Objetivo

Determinar numero de usuarios concurrentes que la aplicación soporta sin degradar su rendimiento.

# Objetivos específicos

* Determinar cantidad de usuarios concurrentes cuyo tiempo promedio de respuesta del endpoint de carga de videos sea hasta 20ms.
* Determinar cantidad de usuarios concurrentes cuyo porcentaje de respuestas validas (respuestas del servidor con status 201) retornadas por el endpoint de carga de videos sea del 95% como mínimo.
* Determinar limite superior de solicitudes procesadas por minuto dadas la condiciones de 20ms de tiempo de respuesta con un 95% de respuestas válidas.

# Descripción general
Implementar pruebas de rendimiento que permitan evaluar y determinar las capacidades y limitaciones en los tiempos de respuestas (latencia) y capacidad de procesamiento de un Rest API para el procesamiento asíncrono o en batch de archivos de videos. 

# Tipos de pruebas a realizar

Pruebas de capacidad. Se busca encontrar la capacidad máxima de usuarios concurrentes, que quieran editar videos, que soporta el sistema.

# Criterios de aceptación

Se encontró una cantidad máxima de usuarios concurrentes donde el sistema se mantiene estable (20ms de tiempo de respuesta promedio y 95% de respuestas válidas).
El uso de la CPU y la RAM no deben superar el 60% y 60% respectivamente.

# Datos de prueba

Archivos de video pequeños de 20 segundos y cuyo peso sea de máximo 3Mbs.

# Iteraciones

La idea es hacer varias iteraciones con dos objetivos:

1. Encontrar la cantidad máxima de usuarios concurrentes donde el sistema se mantiene estable. Esto debe suceder una cantidad indefinida de veces hasta cumplir el objetivo.
  1. La primera iteración empieza con 100 usuarios concurrentes.
  2. Se duplica la cantidad de usuarios concurrentes. Si no cumple con los objetivos planteados se reduce a la mitad entre la anterior iteración y la actual.
  3. Se va probar hasta máximo 1000 usuarios concurrentes. 
2. Verificar si la cantidad máxima encontrada si cumple con los objetivos de 20ms y 95%. Esto debe poderse replicarse 3 veces seguidas obteniendo los mismos resultados.

# Configuración del sistema

- El sistema debe estar desplegado de manera reciente.
- Todos los contenedores deben estar sanos.
- Las herramientas (APM) para tomar mediciones sobre la aplicación están configuradas y funcionando correctamente.
- Las herramientas para hacer las pruebas de carga sobre la aplicación están configuradas correctamente.

# Herramientas para la prueba

Pruebas de carga: 
- [Gatling vs JMeter](https://www.bing.com/search?q=What+is+the+Microsoft+Copilot%3F&qs=ds&showconv=1&filters=wholepagesharingscenario%3A%22Conversation%22&shareId=57e19442-1665-47c7-958e-5e5c81bedc60&shtc=0&shsc=Codex_ConversationMode&form=EX0050&shid=e533c471-4900-49d9-9a57-86307286c91f&shtp=GetUrl&shtk=am1ldGVyIG9yIGdhdGxpbmc%3D&shdk=SGVyZSdzIGFuIGFuc3dlciBJIGdvdCB1c2luZyBNaWNyb3NvZnQgQ29waWxvdCwgdGhlIHdvcmxkJ3MgZmlyc3QgQUktcG93ZXJlZCBhbnN3ZXIgZW5naW5lLiBTZWxlY3QgdG8gc2VlIHRoZSBmdWxsIGFuc3dlciBvciB0cnkgaXQgeW91cnNlbGYuIA%3D%3D&shhk=YlzLd2FQl4bDNtXxrHciwDCPglk9oamsmV2ZVY9%2FJ24%3D&shth=OBFB.73FF6ADE8CC93B6ED1EDA1CE557E2E09)
- Gatling

APM:

 - [Prometheus + Grafana (servicios)](https://dev.to/ablx/monitoring-setup-with-docker-compose-part-2-grafana-385b)
 - [Celery Monitoring](https://docs.celeryq.dev/en/stable/userguide/monitoring.html#workers)

# Métricas

- Tiempo promedio de respuesta
- Cantidad de memoria siendo usada
- Cantidad de CPU siendo usado
- Porcentaje de respuestas válidas (no 500)
- Cantidad de usuarios concurrentes
- Cantidad de solicitudes por minuto

# Riesgos

- El tamaño de los videos no hará parte del análisis
- No se tendrá en cuenta la disponibilidad del sistema (cuando tenga un fallo). Esto debido a que las pruebas se harán sobre una máquina local sin sistemas de detección y reacción frente a fallos
- No se van a medir tiempos de procesamiento

# Entorno

Las pruebas se dispararán a las máquinas virtuales que están montadas en GCP. Esto se hará desde el computador local de el tester que es capaz de correr y configurar [gatling](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/blob/develop/load-tests/src/gatling/kotlin/cloud/Escenario1Simulation.kt).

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
| 1 | 2 | 5 | 10 |


```kotlin
init {
    setUp(
      signupLogin.injectOpen(atOnceUsers(1)),
      processVideo.injectClosed(
        incrementConcurrentUsers(2)
          .times(10)
          .eachLevelLasting(5)
          .separatedByRampsLasting(2)
          .startingFrom(1)
      )
    ).protocols(httpProtocol)
  }
```

En el primer caso, como se ve en el snippet de código superior, se modificó el escenario1 para que corriera con 1 usuario concurrente que va aumentando de 2 en dos cada 5 segundos. Esto se hará 10 veces.

Los resultados se pueden explorar en el siguiente zip:

[escenari1iteracion1.zip](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/files/15053437/escenari1iteracion1.zip)

Pero en resumen se puede pensar lo siguiente:

1. El tiempo de respuesta no puede ser mínimo 20ms, pues en los casos más bajos se demora 700ms.
  - ![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/abb1f62e-8577-4242-930d-9d1729e36cdc)
2. Hubo un 100% de respuestas válidas con esta cantidad de usuarios.
3. El cpu no se aumentó con la carga máxima (35 usuarios concurrentes). 
  - ![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/c7c7a0ac-c36a-4110-8e20-5fe207a51dd6)
4. La memoria no se acercó al 100% (2Gb) estuvo en 86 MiB (4%).

## Iteración 2 *máximo usuarios concurrentes para tener un uso del CPU y/o RAM > 60%*

| Usuarios Concurrentes | Incremento | Tiempo por incremento | Cantidad de incrementos |
| ----------------------| ---------- | --------------------- | ----------------------- |
| 10 | 5 | 5 | 20 |

```kotlin
init {
    setUp(
      signupLogin.injectOpen(atOnceUsers(1)),
      processVideo.injectClosed(
        incrementConcurrentUsers(5)
          .times(20)
          .eachLevelLasting(5)
          .separatedByRampsLasting(2)
          .startingFrom(10)
      )
    ).protocols(httpProtocol)
  }
```
En la segunda iteración se buscó incrementar la cantidad de usuarios concurrentes inicial y la cantidad de usuarios que se aumentan en cada sub-iteración. Se inició con 10, se aumentá de 5 en 5 para llegar alrededor de 110 usuarios concurrentes.

[escenario1iteracion2.zip](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/files/15053466/escenario1iteracion2.zip)

Conclusiones:

1. La cantidad de MS mínimos que esperabamos como criterio de aceptación es muy bajo. En la siguiente imágen se pueden ver los resultados para una candidad baja de usuarios concurrentes.
  - ![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/55a9995c-3764-460c-b4ca-a88a32a1856c)
2. El 73% de los usuarios que hicieron solicitudes durante este tiempo recibieron respuesta en 1200 segundos o más.
  - ![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/fd7ffc33-cd3a-4e0d-b870-fb915cde7a6d)
3. La CPU superó la cantidad esperada, 60% de uso, a la mitad de la prueba.
  - ![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/27724c56-ad1c-42e2-85cc-7c652b9d4961)
  - Esto sucedió cuando se estaban enviando 84 usuarios concurrentes. 
    - ![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/3e32540e-ee72-4440-897f-ae02b4363376)

## Iteración 3 *máximo usuarios concurrentes para tener porcentaje de error =~ 95%*

| Usuarios Concurrentes | Incremento | Tiempo por incremento | Cantidad de incrementos |
| ----------------------| ---------- | --------------------- | ----------------------- |
| 50 | 10 | 5 | 20 |

```kotlin
init {
    setUp(
      signupLogin.injectOpen(atOnceUsers(1)),
      processVideo.injectClosed(
        incrementConcurrentUsers(10)
          .times(20)
          .eachLevelLasting(5)
          .separatedByRampsLasting(2)
          .startingFrom(50)
      )
    ).protocols(httpProtocol)
  }
```

Como se ve en el código superior se incrementó sustancialmente la cantidad de usuarios concurrentes y la cantidad de usuarios que se ingresan por iteración. Se inició con 10, se incrementa 20 veces y se llega alrededor de 250 usuarios concurrentes.

Pueden ver un ejemplo de los resultados de prueba:

[escenario1iteracion3.zip](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/files/15053506/escenario1iteracion3.zip)

Conclusiones: 
1. La carga de 250 usuarios, o número cercanos, empieza a tener una tasa de respuestas incorrectas mayor. Cuando los usuarios se acercam a los 250 empiezan a tener errores. 
 - ![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/743d1e90-8c41-4313-9e9f-b90af85895ec)
2. Esto se puede ver reflejado en el uso de CPU por los procesos, pues sobrepasan los límites de las máquinas.  
![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/934628c5-4139-4268-9aa9-4ee74190708c)
3. El 92% de las llamadas duran más de 1200ms. Revelando lo difícil que es cumplir el criterio de aceptación de 20ms o menos de tiempo de respuesta.
4. Los datos se mantienen haciendo varias iteraciones con la misma cantidad de usuarios concurrentes. Más de 250 concurrentes degrada la aplicación.

![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/a90c9486-fad4-4950-b947-efdb6924939e)

[escenario1iteracion3-1.zip](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/files/15054098/escenario1iteracion3-1.zip)

## Conclusiones generales

1. La base de datos no afecta el rendimiento:
![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/2e82e2ef-b403-4c23-b463-be11b6c9e53a)
2. Un criterio de aceptación de 20ms es muy bajo y nuestro sistema no lo soporta. Podríamos soportar un tiempo de respuesta de máximo de 2s.
3. La cantidad máxima de usuarios que podemos soportar manteniendo el criterio de aceptación de 60% de CPU y ram es alrededor de 85 concurrentes.
  - ![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/0254f4d3-e320-4df1-abd2-d63e833962fb)
4. Para veríficar la hipótesis se corrió el escenario 1 con:
```kotlin
 init {
    setUp(
      signupLogin.injectOpen(atOnceUsers(1)),
      processVideo.injectClosed(
        rampConcurrentUsers(50).to(85).during(60)
      )
    ).protocols(httpProtocol)
  }

```
Buscando probar que se es capaz de mantener la CPU bajo 60 durante 20s cuando se tiene 75 usuarios concurrentes, iniciando en 50. Se puuede comprobar que estar alrededor de 85(<80) la aplicación se mantiene estable.

- [escenario1iteracion3-2.zip](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/files/15054568/escenario1iteracion3-2.zip)
- [escenario1iteracion3-3.zip](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/files/15054601/escenario1iteracion3-3.zip)
- [escenario1iteracion3-4.zip](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/files/15054606/escenario1iteracion3-4.zip)

![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/bfe06e9a-dd9c-4168-ac3c-0a6f47ab3a0c)

## Conclusiones

1. La cantidad máxima de usuarios concurrentes que mantiene el servicio estable (por lo menos CPU) está alrededor de 75. 
2. Tener como criterio de aceptación 20ms no es posible dado nuestro caso de uso, puede subir a 1200 o 2000. 
3. La cantidad máxima de usuarios sin degradar el sistema (95% de respuestas válidas) es 250 concurrentes.
4. La memoria no es usada por nuestra aplicación.

### Cuellos de botella

1. Guardado de imágenes
  - Creemos que el gran cuello de botella de la API de flask es guardar archivos de manera síncrona al responder un llamado de un cliente. Guardar un archivo depende del tamaño del mismo y hace que los llamados a la api sean lentos.
2. Transacciones en la base de datos
  - Después de guardar un archivo se guarda información en la base de datos, que no es mucha, pero igual es una conexión a un api externa que se hace de manera síncrona.
3. Capacidad de cpu:
  - Hay máquinas de GCP que tiene mejor balances de CPU/RAM, puede nos sean útiles. 


