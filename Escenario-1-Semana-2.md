# Objetivo

Determinar la cantidad de usuarios concurrentes que la aplicación soporta sin degradar su rendimiento.

# Objetivos específicos

Determinar limite superior de usuarios concurrentes con un tiempo promedio de respuesta del endpoint de carga de videos menor a 20ms.
Determinar limite superior de usuarios concurrentes donde el 95% de las respuestas sean válidas.

# Descripción general

Hacer pruebas de carga, con un video corto, donde la cantidad de usuarios va incrementando con el tiempo. Se espera hacer multiples pruebas de carga y medir el tiempo de respuesta y la cantidad de respuestas válidas e inválidas. 

# Tipos de pruebas a realizar

Pruebas de carga.

# Criterios de aceptación

Se encontró una cantidad máxima de usuarios concurrentes donde el sistema se mantiene estable (20ms de tiempo de respuesta promedio y 95% de respuestas válidas).
El uso de la CPU y la RAM no deben superar el 60% y 60% respectivamente.

# Datos de prueba

Archivos de video pequeños (<5minutos)

# Iteraciones

# Configuración del sistema

# Herramientas para la prueba

# Métricas

# Riesgos