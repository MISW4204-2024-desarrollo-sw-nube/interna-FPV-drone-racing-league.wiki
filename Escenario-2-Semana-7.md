# Objetivo

Determinar numero de usuarios concurrentes que la aplicación soporta sin degradar su rendimiento.

# Objetivos específicos

- Identificar cual es el tiempo de procesamiento de un video pequeño o grande en situaciones de baja y alta carga.
- Validar si el sistema cumple con los requisitos esperados.
  - Procesamiento video corto: 6 segundos
  - Procesamiento video largo: 5 minutos

# Descripción general

Hacer pruebas de carga, con un video corto, donde la cantidad de usuarios va incrementando con el tiempo. Se espera hacer multiples pruebas de carga y medir el tiempo de procesamiento de un video. 

# Tipos de pruebas a realizar

Pruebas de carga: Con una carga inicial baja (1 video en 10 segundos), pero que va aumentando hasta 10 videos por segundo.

# Entorno

Las pruebas se dispararán a las máquinas virtuales que están montadas en GCP. Las máquinas requeridas son:

- Cloud Run de la API con autoscaling (1VCPU y 512MiB RAM) (0-5)
- VM de Autenticador 
- Cloud Run de workers (1VCUP y 1Gb Ram) (0-70)
- Cloud Pub/Sub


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
- Gatling

APM: 
 - Cloud Monitoring

# Métricas

- Tiempo de procesamiento de video (calculado con la base de datos)
- Cantidad de CPU siendo usado
- Porcentaje de respuestas válidas (no 500)
- Cantidad de usuarios concurrentes
- Cantidad de solicitudes por minuto

# Riesgos

No se va a medir:

- Cantidad de archivos de video de un mismo tamaño por intervalo de tiempo
- Tiempo de encolamiento de un video
- Capacidad de encolamiento de videos (google cloud pub/sub)

# Entorno

Las pruebas se dispararán a las máquinas virtuales que están montadas en GCP. Esto se hará desde el computador local de el tester que es capaz de correr y configurar [gatling](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/blob/develop/load-tests/src/gatling/kotlin/cloud/Escenario1Simulation.kt).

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

[escenario2Iteracion1.zip](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/files/15448923/escenario2Iteracion1.zip)

1. El sistema encola las tareas que no ha podido asignar a un cloud instance
2. El sistema se demora entre 120s y 300s para procesar un video (por el tiempo que duró encolando)
3. El uso de memoria y CPU de los workers está siempre cerca al 100%.  
  -  ![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/e6543245-9ee2-4f07-840e-2b7abf3bd52d)
4. Todos los videos se procesan de manera efectiva. 
Encolamiento:

![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/9704cc99-d84e-4ee1-a009-ee011f2481e5)

### Iteración 2: *Cómo disminuimos el tiempo de encolamiento para que se mantengan estables los tiempos de procesamineto de videos*

```kotlin
init {
    setUp(
      signupLogin.injectOpen(atOnceUsers(1)),
      processVideo.injectOpen(
        rampUsersPerSec(1/30.0).to(1/10.0).during(180)
      )
    ).protocols(httpProtocol)
  }
```

| Usuarios Concurrentes Iniciales | Usuarios concurrentes máximos| Tiempo para incrementar | 
| ----------------------| ---------- | --------------------- |
| 1 cada 30 segundos | 1 cada 10 segundos | 3 minutos |

En este caso se es capaz de cargar una instancia para cada una las llamadas que no se encolan. La cantidad de instancias que están corriendo al mismo tiempo es baja (3) por lo que podemos asumir que se demora entre 

![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/ffe6e3b5-ae2e-4752-8a4e-a1b8e9daecc1)

![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/c35b771f-d7d7-4d2c-9b24-db0b45dc3344)

![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/eac9125a-83ac-4b79-a3ac-2991fa943ad6)

![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/7a385f89-71bb-47b6-97ab-337ea2bcbab9)

[escenario2Iteracion2.zip](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/files/15449023/escenario2Iteracion2.zip)

### Iteración 3: *evitar encolamiento de manera constante*

```kotlin
init {
    setUp(
      signupLogin.injectOpen(atOnceUsers(1)),
      processVideo.injectOpen(
        constantUsersPerSec(1/15.0).during(180)
      )
    ).protocols(httpProtocol)
  }
```

| Usuarios Concurrentes Iniciales | Usuarios concurrentes máximos| Tiempo para incrementar | 
| ----------------------| ---------- | --------------------- |
| 1 cada 60 segundos | 1 cada 30 segundos | 3 minutos |

![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/0828cde6-af41-4be5-91f5-53d4bb678f33)
  
[escenario2Iteracion3.zip](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/files/15284666/escenario2Iteracion3.zip)

![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/0233d06f-51f6-4342-90c3-ad348fced7fa)

1. La cantidad máxima de tareas por minuto son 6. Esto depende del momento donde se envíen
2. El promedio de tiempo que toma una tarea en procesar por cada archivo de video (pequeño) es de 30 segundos.
3. No hubo encolamiento pues el tiempo de procesamiento se mantuvo estable.
4. El tiempo promedio de procesamiento fue de 50 segundos por video.

| Usuarios Concurrentes Iniciales | Tiempo  | 
| ----------------------| --------------------- |
| 1 cada 15 segundos | 3 minutos |

1. 1 cada 15 segundos son 4 videos por minuto, capacidad que en el mejor o el peor de los casos implica cuatro instancias de workers concurrentes.

[escentario2Iteracion3.zip](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/files/15449101/escentario2Iteracion3.zip)

![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/d0159078-0528-4dbe-9a4e-bc77c2ca980b)

![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/9765c3bd-77f8-43f5-9c58-31d766359c76)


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

[escenario2Big.zip](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/files/15449115/escenario2Big.zip)

## Conclusiones

Sin bajar la calidad del servicio.

1. El sistema, en su estado actual, soporta 4 tareas por minuto si las tareas son cortas
2. El sistema soporta 3 tarea de encolamiento cada 5 minutos~ para tareas largas.
3. El sistema es capaz de escalar a una alta cantidad de servidores si los necesita (debido al sistema pub/sub)

### Cuellos de botella

1. La librería que estamos usando puede estar haciendo procesamiento extra. Podemos usar FFMPEG (que es lo que usa moviepy por debajo).
2. El dinero que estamos dispuestos a gastar creando 1 instancia por video, pues esto nos permite procesar mucho más rápido pero cuesta mucho mas.
