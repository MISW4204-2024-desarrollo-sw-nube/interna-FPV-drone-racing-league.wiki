# Objetivo

Asegurar que el tiempo promedio de procesamiento de un video sea aceptable, es decir, que esté entre 6 y 45 segundos.

# Objetivos específicos

- Identificar cual es el tiempo de procesamiento de un video pequeño o grande en situaciones de baja y alta carga.
- Validar si el sistema cumple con los requisitos esperados.
  - Procesamiento video corto: 6 segundos
  - Procesamiento video largo: 5 minutos

# Descripción general

Hacer pruebas de carga, con un video corto, donde la cantidad de usuarios va incrementando con el tiempo. Se espera hacer multiples pruebas de carga y medir el tiempo de procesamiento de un video. 

# Tipos de pruebas a realizar


Pruebas de carga: Con una carga inicial baja (1 video en 10 segundos), pero que va aumentando hasta 10 videos por segundo.

# Criterios de aceptación

- tiempo promedio de procesamiento de un video: 5 minutos
- tiempo promedio de procesamiento de un video pequeño (< 20 segundos de duración): 6 segundos. 3Mbs
- tiempo promedio de procesamiento de un video grande (máximo 1 minutos de duración): 5 minutos

# Datos de prueba

- Cuenta de usuario con login y password compartida por todos los usuarios concurrentes.
- Archivos de video pequeños de 20 segundos y cuyo peso sea de máximo 3Mbs.
- Archivos de video grandes de 1 minuto o más

# Iteraciones

La idea es hacer varias iteraciones con dos objetivos:

1. Encontrar la cantidad máxima de usuarios concurrentes donde el sistema se mantiene estable. Esto debe suceder una cantidad indefinida de veces hasta cumplir el objetivo.
2. Verificar si la cantidad máxima encontrar si cumple con los criterios de aceptación.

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

- Tiempo de procesamiento de video (Celery)
- Cantidad de memoria siendo usada
- Cantidad de CPU siendo usado
- Porcentaje de respuestas válidas (no 500)
- Cantidad de usuarios concurrentes
- Cantidad de solicitudes por minuto

# Riesgos

No se va a medir:

- Cantidad de archivos de video de un mismo tamaño por intervalo de tiempo
- Tiempo de encolamiento de un video
- Capacidad de encolamiento de videos (celery)


# Entorno

Las pruebas se dispararán a las máquinas virtuales que están montadas en GCP. Esto se hará desde el computador local de el tester que es capaz de correr y configurar [gatling](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/blob/develop/load-tests/src/gatling/kotlin/cloud/Escenario1Simulation.kt).

# Resultados

Antes de hacer las pruebas por escenarios, nos parece valioso hacer un análisis de los resultados obtenidos haciendo las pruebas al escenario 1. Primero, los archivos con los que se hicieron las pruebas de carga eran del mismo tamaño y longitud (3Mb y 20s). Segundo, la cantidad de carga que se ingresa al sistema parece no afectar la velocidad de procesamiento de celery. Ahora mismo, y como se verá en la siguiente imágen, hay una cola con 15,000 llamados de procesamiento.

![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/7d806d5a-444d-464d-9305-73c583ab6db0)

A su vez, esta cola parece que no afecta la velocidad de procesamiento, cuando se pasa cierto número de solicitudes encoladas. Por eso mismo vemos que la gráfica de tiempo de procesamiento (de la tarea reportada en ese intervalo de tiempo) se comporta de manera logarítmica. 

Para cada iteración se ejecutaron los siguientes comandos en la máquina virtual del worker:

```bash
sudo docker compose stop celery
sudo docker compose stop broker
sudo docker compose rm celery
sudo docker compose rm broker
sudo docker compose rm celery-exporter

```

## Archivos pequeños

### Iteración 1 *tiempo promedio de procesamiento dado 1 usuario cada 10 segundos hasta 10 usuarios por segundo*


```kotlin
init {
    setUp(
      signupLogin.injectOpen(atOnceUsers(1)),
      processVideo.injectOpen(
        rampUsersPerSec(0.1).to(10.0).during(180)
      )
    ).protocols(httpProtocol)
  }
```


| Usuarios Concurrentes Iniciales | Usuarios concurrentes máximos| Tiempo para incrementar | 
| ----------------------| ---------- | --------------------- |
| 1 cada 10 segundos | 10 | 3 minutos |

[escenario2iteracion1.zip](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/files/15055192/escenario2iteracion1.zip)

1. El sistema empieza a encolar aun cuando se envía 1 proceso cada 10 segundos. Esto puede ser porque el tiempo que requiere para procesar un video es mayor a 10 segundos, lo que empieza a hacer una bola de nieve de encolamiento.

![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/be42c9fa-d3b4-48b0-a8b7-fbd358cc6ad4)


### Iteración 2: *cual es el tiempo mínimo de procesamiento que mantiene los workers estables*


| Usuarios Concurrentes Iniciales | Usuarios concurrentes máximos| Tiempo para incrementar | 
| ----------------------| ---------- | --------------------- |
| 1 cada 30 segundos | 1 cada 10 segundos | 2 minutos |

[escenario2iteracion2.zip](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/files/15055227/escenario2iteracion2.zip)

1. Las tareas tiene un tiempo relativamente constante. Todavía hay un leve encolamiento que aumenta la métrica de tiempo promedio por tarea
2. El tiempo promedio por tarea está alrededor de 40s

![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/3067b07d-21f8-4cd3-9fb0-49210b8ea9f9)

### Iteración 3: *cómo evito encolar*

Para entender la capacidad de archivos pequeños que se pueden corren por unidad de tiempo es importante saber cual es el tiempo promedio que se demora un broker, con dos procesadores, en procesar un archivo de video. Esto lo podemos ver si la gráfica de las anteriores secciones es plana, en vez de logarítimo. Para esto se decidió inyectar una cantidad muy baja de usuarios, 1 cada 60 segundos que va aumentando hasta 1 cada 30 segundos. El objetivo es ver si la capacidad de celery de procesar un video está en este intervalo de tiempo.

```kotlin
init {
    setUp(
      signupLogin.injectOpen(atOnceUsers(1)),
      processVideo.injectOpen(
        rampUsersPerSec(1/60.0).to(1/30.0).during(300)
      )
    ).protocols(httpProtocol)
  }
```


| Usuarios Concurrentes Iniciales | Usuarios concurrentes máximos| Tiempo para incrementar | 
| ----------------------| ---------- | --------------------- |
| 1 cada 60 segundos | 1 cada 30 segundos | 3 minutos |
  
[escenario2iteracion3.zip](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/files/15055315/escenario2iteracion3.zip)
![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/dfe8734e-47f8-4ed7-9658-e7ff3a408072)

1. La cantidad máxima de tareas por minuto son 2. 
2. El promedio de tiempo que toma una tarea en procesar por cada archivo de video (pequeño) es de 30 segundos.
3. No hubo encolamiento, la gráfica se mantuvo estable.

## Archivos grandes

Para la ejecución de estas iteraciones de usa el archivo Escenario2BigSimulation `gradle gatlingRun-cloud.Escenario2BigSimulation`

# Iteración 1 *como evito encolar*

Por lo visto en las iteraciones de archivos pequeños es importante entender cómo evito el encolamiento de archivos de procesamiento. 

```kotlin
init {
    setUp(
      signupLogin.injectOpen(atOnceUsers(1)),
      processVideo.injectOpen(
        rampUsersPerSec(1/60.0).to(1/30.0).during(300)
      )
    ).protocols(httpProtocol)
  }
```

| Usuarios Concurrentes Iniciales | Usuarios concurrentes máximos| Tiempo para incrementar | 
| ----------------------| ---------- | --------------------- |
| 1 cada 60 segundos | 1 cada 30 segundos | 3 minutos |

1. Se encolaron, pero la primera tarea en terminar duró 230 segundos en terminar.
  - ![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/28220e45-f262-4eb6-b49c-6454ad8236ce)
2. Para evitar encolamiento, y que las tareas no se demoren para los usuarios es importante que, si son tareas largas, no haya mas de una cada 240 segundos0

[escenario2iteracion2.1.zip](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/files/15055523/escenario2iteracion2.1.zip)


## Conclusiones

Sin bajar la calidad del servicio.

1. El sistema, en su estado actual, soporta 2 tareas de encolamiento por minuto para tareas cortas.
2. El sistema soporta 1 tarea de encolamiento cada 5 minutos~ para tareas largas.

### Cuellos de botella

1. Tener un sólo worker de celery limita la capacidad de carga que se puede soportar. Podríamos tener workers para tareas pequeñas y para tareas grandes.
2. La capacidad de procesamiento de la máquina que corre el worker también limita las capacidades de procesamiento en paralelo de celery, pues si hay dos cores celery puede usarlos para procesar dos tareas.
3. La librería que estamos usando puede estar haciendo procesamiento extra. Podemos usar FFMPEG (que es lo que usa moviepy por debajo).