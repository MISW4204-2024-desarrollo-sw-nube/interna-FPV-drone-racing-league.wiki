# Objetivo

Asegurar que el tiempo promedio de procesamiento de un video sea aceptable, es decir, que esté entre 6 y 45 segundos.

# Objetivos específicos

tiempo promedio de procesamiento de un video: 45 segundos
tiempo promedio de procesamiento de un video pequeño (< 20 segundos de duración): 6 segundos. 3Mbs
tiempo promedio de procesamiento de un video grande (máximo 1 minutos de duración): 45 segundos

# Descripción general

Hacer pruebas de carga, con un video corto, donde la cantidad de usuarios va incrementando con el tiempo. Se espera hacer multiples pruebas de carga y medir el tiempo de respuesta y la cantidad de respuestas válidas e inválidas. 

# Tipos de pruebas a realizar

Pruebas de carga.

# Criterios de aceptación

tiempo promedio de procesamiento de un video: 5 minutos
tiempo promedio de procesamiento de un video pequeño (< 20 segundos de duración): 6 segundos. 3Mbs
tiempo promedio de procesamiento de un video grande (máximo 1 minutos de duración): 45 segundos
Cantidad de archivos pequeños (< 20 segundos de duración) procesados por unidad de tiempo: 10/min
Cantidad de archivos grandes (máximo 1 minutos de duración) procesados por unidad de tiempo: 1.3/min

# Datos de prueba

Archivos de video pequeños de 20 segundos y cuyo peso sea de máximo 3Mbs.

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

Pruebas de carga: JMeter / Gatling / ApacheBench

APM: ???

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