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

# Resultados

## Prueba 1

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

Los resultados son los siguientes:

