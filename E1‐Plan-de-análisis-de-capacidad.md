# ¿Cuál es su entorno de prueba?

El entorno de pruebas es actualmente una colección de contenedores de docker orquestados por un `docker-compose`. Los contenedores que se orquestan son los siguientes: 
- api en flask
- broker en redis
- postgreSQL 
- worker en celery
- api gateway de nginx

Estos contenedores van a correr en la máquina local.

# ¿Cuáles son los criterios de aceptación?

## Objetivos

Bajo alta cantidad de usuarios haciendo peticiones de procesamientos de videos:

- tiempo promedio de respuesta del endpoint de carga de videos: 20ms.
- 95% de respuestas válidas (no responden con errores 500)
- tiempo promedio de procesamiento de un video: 5 minutos
- tiempo promedio de procesamiento de un video pequeño (< 20 segundos de duración): 6 segundos. 3Mbs
- tiempo promedio de procesamiento de un video grande (máximo 1 minutos de duración): 45 segundos
- Cantidad de archivos pequeños (< 20 segundos de duración) procesados por unidad de tiempo: 10/min
- Cantidad de archivos grandes (máximo 1 minutos de duración) procesados por unidad de tiempo: 1.3/min
- utilización de la máquina: que hace el procesamiento de videos: 60% de uso de CPU y 60% de uso de RAM.

## Restricciones

- Se corren todos los contenedores sobre una misma máquina. Esto puede hacer que varios contenedores compitan por recursos. 
- Tecnologías:
  - Contenedores docker basados en linux
  - Python 3.8
  - Celery
  - Redis
  - PostgreSQL
  - Nginx

Las configuraciones o capacidades de cada tecnología restringen la capacidad de procesamiento de la aplicación.

## Fuera del alcance

Medir la disponibilidad a profundidad, es decir, cuando factores externos a la implementación afectan la misma. Por ejemplo que el computador que corre los contenedores se apague.
Medir la seguridad de la implementación.

# ¿Cuáles son los escenarios de prueba? 

## [Escenario 1](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/wiki/Escenario-1-Semana-2)

Determinar numero de usuarios concurrentes que la aplicación soporta sin degradar su rendimiento.

### Métricas

- Tiempo promedio de respuesta
- Cantidad de memoria siendo usada
- Cantidad de CPU siendo usado
- Porcentaje de respuestas válidas (no 500)
- Cantidad de usuarios concurrentes
- Cantidad de solicitudes por minuto

### Diagrama de despliegue adaptado

![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/7afca516-a6a6-4b57-8293-98c87c4edaee)


## [Escenario 2](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/wiki/Escenario-2-Semana-2)

Asegurar que el tiempo promedio de procesamiento de un video sea aceptable, es decir, que esté entre 6 y 45 segundos.

### Métricas

- Tiempo de procesamiento de video (Celery)
- Cantidad de memoria siendo usada
- Cantidad de CPU siendo usado
- Porcentaje de respuestas válidas (no 500)

### Diagrama de componentes adaptado

![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/57eaa473-668c-43e4-ae2b-bb771b15d411)


## Escenario 3

Determinar la cantidad máxima de tareas que se pueden procesar por minuto sin degradar el rendimiento de la aplicación.

### Métricas

- Tiempo de procesamiento de video (Celery)
- Cantidad de memoria siendo usada
- Cantidad de CPU siendo usado
- Cantidad de solicitudes por minuto
- Escrituras en la base de datos

### Diagrama de despliegue adaptado

![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/f9b00a7b-3a1b-4949-82cf-33c144d74752)

# ¿Cuáles son los parámetros de configuración?

- El sistema debe estar desplegado de manera reciente.
- Todos los contenedores deben estar sanos.
- Las herramientas (APM) para tomar mediciones sobre la aplicación están configuradas y funcionando correctamente.
- Las herramientas para hacer las pruebas de carga sobre la aplicación están configuradas correctamente.

# Escenarios clave

- [escenario capa web](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/wiki/Escenario-1-Semana-2)
- [escenario procesamiento por lotes](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/wiki/Escenario-2-Semana-2)

# Herramientas

Se usará una máquina de EC2 que está configurada con un proyecto Gatling para correr las pruebas de carga. Esta máquina es de tipo t2.micro, pues es la que está disponible para estudiantes. 

Sus características son:

- 1 vCPU
- 1 GiB de memoria
- 30 GiB de memoria en disco (EBS)

Herramienta: 

Pruebas de carga: 
- [Gatling vs JMeter](https://www.bing.com/search?q=What+is+the+Microsoft+Copilot%3F&qs=ds&showconv=1&filters=wholepagesharingscenario%3A%22Conversation%22&shareId=57e19442-1665-47c7-958e-5e5c81bedc60&shtc=0&shsc=Codex_ConversationMode&form=EX0050&shid=e533c471-4900-49d9-9a57-86307286c91f&shtp=GetUrl&shtk=am1ldGVyIG9yIGdhdGxpbmc%3D&shdk=SGVyZSdzIGFuIGFuc3dlciBJIGdvdCB1c2luZyBNaWNyb3NvZnQgQ29waWxvdCwgdGhlIHdvcmxkJ3MgZmlyc3QgQUktcG93ZXJlZCBhbnN3ZXIgZW5naW5lLiBTZWxlY3QgdG8gc2VlIHRoZSBmdWxsIGFuc3dlciBvciB0cnkgaXQgeW91cnNlbGYuIA%3D%3D&shhk=YlzLd2FQl4bDNtXxrHciwDCPglk9oamsmV2ZVY9%2FJ24%3D&shth=OBFB.73FF6ADE8CC93B6ED1EDA1CE557E2E09)
- Gatling

APM:

 - [Prometheus + Grafana (servicios)](https://dev.to/ablx/monitoring-setup-with-docker-compose-part-2-grafana-385b)
 - [Celery Monitoring](https://docs.celeryq.dev/en/stable/userguide/monitoring.html#workers)

Se configurará Gatling como se require en ambos escenarios, pero desde una aplicación de Kotlin compilada con gradle como manejador de versiones. Un ejemplo [acá](https://github.com/gatling/gatling-gradle-plugin-demo-kotlin). Se puede probar de manera local que las pruebas estén funcionando de manera correcta, pero las iteraciones se harán desde la instancia de ec2.