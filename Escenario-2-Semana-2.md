# Objetivo

Asegurar que el tiempo promedio de procesamiento de un video sea aceptable, es decir, que esté entre 6 y 45 segundos.

# Objetivos específicos

- Identificar cual es el tiempo de procesamiento de un video pequeño o grande en situaciones de baja y alta carga.
- Validar si el sistema cumple con los requisitos esperados.
  - Procesamiento video corto: 6 segundos
  - Procesamiento video largo: 5 minutos
  - Procesamiento video corto: 6 segundos + tiempo de encolamiento
  - Procesamiento video largo: 5 minutos + tiempo de encolamiento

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
2. Verificar si la cantidad máxima encontrar si cumple con los objetivos de 20ms y 95%. Esto debe poderse replicar 3 veces seguidas obteniendo los mismos resultados.

# Configuración del sistema

- El sistema debe estar desplegado de manera reciente.
- Todos los contenedores deben estar sanos.
- Las herramientas (APM) para tomar mediciones sobre la aplicación están configuradas y funcionando correctamente.
- Las herramientas para hacer las pruebas de carga sobre la aplicación están configuradas correctamente.

# Herramientas para la prueba

Pruebas de carga: Gatling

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