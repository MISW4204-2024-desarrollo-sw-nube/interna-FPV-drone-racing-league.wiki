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

[escenario-1](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/wiki/Escenario-1-Semana-2)
[escenario-2](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/wiki/Escenario-2-Semana-2)

# ¿Cuáles son los parámetros de configuración?

# Escenarios clave

# Herramientas