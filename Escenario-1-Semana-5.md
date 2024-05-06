# Objetivo

Determinar numero de usuarios concurrentes que la aplicación soporta sin degradar su rendimiento.

# Objetivos específicos

* Determinar cantidad de usuarios concurrentes cuyo porcentaje de respuestas validas (respuestas del servidor con status 201) retornadas por el endpoint de carga de videos sea del 95% como mínimo.
* Determinar la cantidad de usuarios para que la latencia del servicio no supere 5000 ms.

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


