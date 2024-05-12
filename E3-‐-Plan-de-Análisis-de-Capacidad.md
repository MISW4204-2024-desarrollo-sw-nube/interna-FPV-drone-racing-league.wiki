# ¿Cuál es su entorno de prueba?

El entorno de pruebas es actualmente una colección de contenedores de docker orquestados por un `docker-compose`. Los contenedores que se orquestan son los siguientes: 
- api en flask que hace parte de un instance group con un healthcheck cada 5 segundos.
- broker en redis
- postgreSQL 
- worker en celery
- autenticador en flask
- balanceador de carga. mide el CPU promedio de su grupo de instancias y si supera el 60% va escalando hasta que tenga 3 instancias máximo.

Estos contenedores van a correr en GCP.

# ¿Cuáles son los criterios de aceptación?

## Objetivos

Bajo alta cantidad de usuarios haciendo peticiones de procesamientos de videos:

- tiempo promedio de respuesta del endpoint de carga de videos: 5000.
- 95% de respuestas válidas (no responden con errores 500)
- tiempo promedio de procesamiento de un video: 5 minutos
- tiempo promedio de procesamiento de un video pequeño (< 20 segundos de duración): 6 segundos. 3Mbs
- tiempo promedio de procesamiento de un video grande (máximo 1 minutos de duración): 45 segundos
- Cantidad de archivos pequeños (< 20 segundos de duración) procesados por unidad de tiempo: 10/min
- Cantidad de archivos grandes (máximo 1 minutos de duración) procesados por unidad de tiempo: 1.3/min
- utilización de la máquina: que hace el procesamiento de videos: 60% de uso de CPU y 60% de uso de RAM.

## Restricciones

- Se corren los contenedores sobre máquinas diferentes. Esto puede hacer incrementar la latencia y el tráfico de la red entre las mismas. 
- Tecnologías:
  - Contenedores docker basados en linux
  - Python 3.8
  - Celery
  - Redis
  - PostgreSQL
  - Load Balancer de GCP con Autoscaling

Las configuraciones o capacidades de cada tecnología restringen la capacidad de procesamiento de la aplicación.

## Fuera del alcance

Medir la disponibilidad a profundidad, es decir, cuando factores externos a la implementación afectan la misma. Por ejemplo que el computador que corre los contenedores se apague.
Medir la seguridad de la implementación.

# ¿Cuáles son los escenarios de prueba? 

## [Escenario 1](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/wiki/Escenario-1-Semana-6)

Determinar numero de usuarios concurrentes que la aplicación soporta sin degradar su rendimiento.

### Métricas

- Tiempo promedio de respuesta
- Cantidad de memoria siendo usada
- Cantidad de CPU siendo usado
- Porcentaje de respuestas válidas (no 500)
- Cantidad de usuarios concurrentes
- Cantidad de solicitudes por minuto

### Diagrama de despliegue adaptado

<img width="1026" alt="image" src="https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/142267769/619021d8-89f3-4d34-8815-e22642ec348e">


## [Escenario 2](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/wiki/Escenario-2-Semana-6)
Asegurar que el tiempo promedio de procesamiento de un video sea aceptable, es decir, que esté entre 6 y 45 segundos.

### Métricas

- Tiempo de procesamiento de video (Celery)
- Cantidad de memoria siendo usada
- Cantidad de CPU siendo usado
- Porcentaje de respuestas válidas (no 500)

### Diagrama de componentes adaptado

![image](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/assets/31115265/57eaa473-668c-43e4-ae2b-bb771b15d411)
