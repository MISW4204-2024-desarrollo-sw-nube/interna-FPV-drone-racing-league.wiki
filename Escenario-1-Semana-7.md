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

1. Se encontró una cantidad máxima de usuarios concurrentes donde el sistema se mantiene estable (10000ms de tiempo de respuesta promedio y 95% de respuestas válidas).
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
- Cantidad de CPU siendo usado
- Porcentaje de respuestas válidas (no 500)
- Cantidad de usuarios concurrentes
- Cantidad de solicitudes por minuto

# Riesgos

- El tamaño de los videos no hará parte del análisis
- No se van a medir tiempos de procesamiento

# Entorno

Las pruebas se dispararán a las máquinas virtuales que están montadas en GCP. Las máquinas requeridas son:

- Cloud run de la API con autoscaling (0-5 instancias con 512 MiB de RAM y 1VCPU)
- VM de Autenticador 
- Cloud run de workers  (0-5 instancias con 1 GiB de RAM y 1VCPU)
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

![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/a205a859-64fc-4dbf-b8e0-a632b1c52f0c)

Conclusiones: 

1. Hay una mejora sustancial, ahora el sistema es capaz de soportar alrededor de 150 usuarios concurrentes con > 95% de respuesta y < 4000 ms de tiempo de respuesta.
2. Creemos que esto sucede porque cloud run tiene una mejor configuración de las máquinas que corren nuestras imágenes de docker
3. También creemos que esto sucede porque los balanceadores de carga de cloud run están configurados de mejor manera para balancear la carga de manera correcta (por lo que Cloud Run es PaaS).

[escenario1simulation-20240526191702367.zip](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/files/15448682/escenario1simulation-20240526191702367.zip)

## Iteración 2 *Aumentar la cantidad de usuarios para tener una mayor tasa de respuestas de error*


| Usuarios Concurrentes | Incremento | Tiempo por incremento | Cantidad de incrementos |
| ----------------------| ---------- | --------------------- | ----------------------- |
| 150| 10 | 10 | 10 |


```kotlin
init {
    setUp(
      signupLogin.injectOpen(atOnceUsers(1)),
      processVideo.injectClosed(
        constantConcurrentUsers(0).during(10),
        incrementConcurrentUsers(10)
          .times(10)
          .eachLevelLasting(10)
          .separatedByRampsLasting(2)
          .startingFrom(150)
      )
    ).protocols(httpProtocol)
  }
```

Resultados:

![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/9ce7cf99-3d01-493a-89c8-b221b2f8d69f)  

![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/239a0b0a-825f-4085-bdd5-30407de41dd8)  

[escenario1Iteracion2.zip](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/files/15448709/escenario1Iteracion2.zip)

Conclusiones:

1. Se mantiene un promedio de respuesta > a 95% de respuesta hasta alrededor de 280 usuarios concurrentes.
2. Tenemos una mayor cantidad de instancias corriendo en simultáneo  
  - ![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/f3fdd7b0-18d2-467d-b97c-27999486502f)

## Iteración 3 *Explorar cantidad máxima de usuarios concurrentes con 8 instancias*

| Usuarios Concurrentes | Incremento | Tiempo por incremento | Cantidad de incrementos |
| ----------------------| ---------- | --------------------- | ----------------------- |
| 250| 20 | 10 | 20 |

```kotlin
init {
    setUp(
      signupLogin.injectOpen(atOnceUsers(1)),
      processVideo.injectClosed(
        constantConcurrentUsers(0).during(10),
        incrementConcurrentUsers(20)
          .times(10)
          .eachLevelLasting(10)
          .separatedByRampsLasting(2)
          .startingFrom(250)
      )
    ).protocols(httpProtocol)
  }
```

![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/85340c81-7051-4609-954a-5c8ed923be8c)

![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/29c5636f-1f31-4347-9599-b9ad08e7a7f1)

![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/b91a820e-f478-4a6a-92d3-62f1c382ab27)


Conclusiones: 

Ha aumentado sustancialmente la capacidad de la aplicación. Se soportan más de 100 usuarios por instancia de la aplicación en cloud run.

![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/2b496684-8d72-4bfb-8cf0-d821a416d706)

![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/1236760a-1abc-480d-9c61-508f6b834f9b)

![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/211f86b2-cd10-4997-86bd-ed43316c29eb)

![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/b50df653-5155-4ea5-af44-30163fd80e12)

![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/4e99de7c-87ba-43e4-b89e-9229de9b0396)

[escenario1Iteracion3.zip](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/files/15448721/escenario1Iteracion3.zip)

## Conclusiones generales

1. Hay pocos o 0 errores en el sistema
2. Se soporta una cantidad estable de usuarios concurrentes usando cloud run
3. Podemos tener hasta 100 usuarios concurrentes por instancia sin afectar el tiempo de respuesta y la cantidad de errores de la aplicación. (95% y 10000ms).

### Cuellos de botella

1. Conexiones de la base de datos. Al aumentar la cantidad de instancias nos estamos acercando al límite de conexiones concurrentes de cloud sql a un PostgreSQL
2. Cantidad de instancias de cloud run. El límite de instancias en cloud run es la cantidad de carga que podemos recibir de manera concurrente a la API del uploader. 


