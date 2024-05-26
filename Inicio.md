# Internal FPV drone racing league

Desarrollo de software en la nube - 2024 - 12

***

## Integrantes
Andres Felipe Lozada Luna (af.losada@uniandes.edu.co) 

Cristian Pinzon Hernández (cc.pinzonh1@uniandes.edu.co)

Juan Carlos De Jesus (j.dejesus@uniandes.edu.co)

Santiago Alvarez (s.alvarez112@uniandes.edu.co)

***

## Reglas de Juego

1. Martes nos encontramos a las 7:30 p.m. para revisar lo que hay que entregar en la semana.
2. Comunicarse con empatía.
3. Canales de comunicación: Slack y correo electrónico.
4. Flexibilidad en temas de presencialidad.
5. Comunicar impedimentos, levantar la mano y comunicarse con el equipo mediante los canales de comunicación de manera oportuna.

## Contenido
* Arquitectura y diseños

La vamos a hacer en un MIRO.

* Plan de pruebas de cargas



* Resultados y evidencias

## Entrega 1

- [x] API Rest funcional [LINK](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league)
- [x] Implementación de despliegue en contenedores. (docker-compose) [LINK](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league)
- [x] Video de presentación (con todos los integrantes). [LINK](https://www.youtube.com/watch?v=vm-lXyCUTZw).
- [x] Documento de la arquitectura. Se deberá entregar un documento E1-Arquitectura-de-la-aplicación. [LINK](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/tree/release-v1.0/documents)
- [x] Colecciones, documentación y escenarios de pruebas en Postman. [LINK](https://api.postman.com/collections/9218623-c77a7c97-b5e8-40f7-be54-e627db5a2e45?access_key=PMAT-01HVFE1JD9JFGJCG2ZKN0A8Q8P).
- [x] Plan de analisis de capacidad. [LINK](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/wiki/E1%E2%80%90Plan-de-an%C3%A1lisis-de-capacidad)

# Twitter

[Twitter X.pptx](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/files/14972745/Twitter.X.pptx)



## Entrega 2

- [x] API Rest funcional [LINK](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league)
     * Se realizaron ajustes según comentarios de entrega pasada 
- [x] Implementación de despliegue en GCP. (Google Cloud Platform) [LINK](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/releases/tag/v2.0)
     * Se designaron 6 máquinas virtuales y 1 instancia de Cloud SQL:
       * [api-gateway-instance](https://console.cloud.google.com/compute/instancesDetail/zones/us-east1-b/instances/api-gateway-instance?project=ifpv-drone-racing-league-003)
       * [authenticator-instance](https://console.cloud.google.com/compute/instancesDetail/zones/us-east1-b/instances/authenticator-instance?project=ifpv-drone-racing-league-003)
       * [nfs-server](https://console.cloud.google.com/compute/instancesDetail/zones/us-east1-b/instances/nfs-server?project=ifpv-drone-racing-league-003)
       * [prometheus-grafana](https://console.cloud.google.com/compute/instancesDetail/zones/us-central1-a/instances/prometheus-grafana?project=ifpv-drone-racing-league-003)
       * [uploader-instance](https://console.cloud.google.com/compute/instancesDetail/zones/us-east1-b/instances/uploader-instance?project=ifpv-drone-racing-league-003)
       * [worker](https://console.cloud.google.com/compute/instancesDetail/zones/us-east1-b/instances/worker?project=ifpv-drone-racing-league-003)
       * [ instancia-db](https://console.cloud.google.com/sql/instances/instancia-db/overview?project=ifpv-drone-racing-league-003)
       * [documentación]()
- [x] Video de presentación (con todos los integrantes). [LINK](https://www.youtube.com/watch?v=VwFvGBcAGjc).
- [x] Documento de la arquitectura. Se deberá entregar un documento E2-Arquitectura-de-la-aplicación. [E2 Arquitectura de la aplicación.pdf](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/files/15056183/E2.Arquitectura.de.la.aplicacion.pdf)

- [x] Colecciones, documentación y escenarios de pruebas en Postman. [LINK](https://documenter.getpostman.com/view/9218623/2sA3BobXsu).
- [x] Plan de análisis de capacidad.
  - [Escenario 1](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/wiki/Escenario-1-Semana-2#entorno)
  - [Escenario 2](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/wiki/Escenario-2-Semana-2#entorno)


## Entrega 3

[Video](https://www.youtube.com/watch?v=CP3G9ABz7Ec).

Minuto 3 en adelante.


- [x] Documento. [entrega 3 cloud.pdf](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/files/15215986/entrega.3.cloud.pdf)
- [x] Balanceador de carga para el servicio de subida de archivos.
     * [External Load Balancer](https://console.cloud.google.com/net-services/loadbalancing/details/httpAdvanced/uploader-load-balancer?project=ifpv-drone-racing-league-003)
     * Autoscaling basado en el uso del CPU (60%)
- [x] Autoscaling 
     * 60% de uso de CPU
       * [Autoscaling](https://console.cloud.google.com/compute/instanceGroups/details/us-east1-b/uploader-mig-updated?project=ifpv-drone-racing-league-003)
       * [http-health-check](https://console.cloud.google.com/compute/healthChecks/details/http-health-check?project=ifpv-drone-racing-league-003)
- [x] Bucket de cloud storage para almacenar objetos.
     * [ifpv-videos
](https://console.cloud.google.com/storage/browser/ifpv-videos;tab=objects?forceOnBucketsSortingFiltering=true&project=ifpv-drone-racing-league-003&prefix=&forceOnObjectsSortingFiltering=false)
     * Modificaciones de web y worker para que use este bucket de cloud.
- [x] Requerimientos funcionales. [Minutos 1-3](https://www.youtube.com/watch?v=CP3G9ABz7Ec)
- [x] Colecciones, documentación y escenarios de pruebas en Postman. [LINK](https://documenter.getpostman.com/view/9218623/2sA3BobXsu).
- [x] [Plan de análisis de capacidad](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/wiki/E2-%E2%80%90-Plan-de-An%C3%A1lisis-de-Capacidad). 
  - [Escenario 1](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/wiki/Escenario-1-Semana-5#entorno)
  - [Escenario 2](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/wiki/Escenario-2-Semana-5#entorno)


## Entrega 4

[Release](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/releases/tag/v4.0)

[Video](https://www.youtube.com/watch?v=5x68zEnIlOE).

- [x] Documento. [E4 Application Architecture (2).pdf](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/files/15284804/E4.Application.Architecture.2.pdf)
- [x] Balanceador de carga para el servicio de worker con autoescalamiento.
     * [Internal Load Balancer](https://console.cloud.google.com/compute/instanceGroups/details/us-west3-a/subscriber-worker-west-group?project=ifpv-drone-racing-league-003&hl=en)
     * Autoscaling basado en el uso del CPU (60%)
     * [Worker instance group](https://console.cloud.google.com/storage/browser/ifpv-videos;tab=objects?forceOnBucketsSortingFiltering=true&project=ifpv-drone-racing-league-003&prefix=&forceOnObjectsSortingFiltering=false)
- [x] Balanceador de carga entre regiones para la API [con autoescalamiento por región](https://console.cloud.google.com/net-services/loadbalancing/details/httpAdvanced/uploader-load-balancer?project=ifpv-drone-racing-league-003&hl=en)
- [x] Requerimientos funcionales. 
- [x] Colecciones, documentación y escenarios de pruebas en Postman. [LINK](https://documenter.getpostman.com/view/9218623/2sA3BobXsu).
- [x] [Plan de análisis de capacidad](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/wiki/E3-%E2%80%90-Plan-de-An%C3%A1lisis-de-Capacidad). 
  - [Escenario 1](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/wiki/Escenario-1-Semana-5#entorno)
  - [Escenario 2](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/wiki/Escenario-2-Semana-5#entorno)


## Entrega 5

[Release](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/releases/tag/v4.0)

[Video](https://www.youtube.com/watch?v=5x68zEnIlOE).

- [x] Documento. [E5 Application Architecture.pdf](
[E5- Arquitectura de la aplicación.pdf](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/files/15448387/E5-.Arquitectura.de.la.aplicacion.pdf)
)
- [x] Balanceador de carga para el servicio de worker con autoescalamiento.
     * [Internal Load Balancer](https://console.cloud.google.com/compute/instanceGroups/details/us-west3-a/subscriber-worker-west-group?project=ifpv-drone-racing-league-003&hl=en)
     * Autoscaling basado en el uso del CPU (60%)
     * [Worker instance group](https://console.cloud.google.com/storage/browser/ifpv-videos;tab=objects?forceOnBucketsSortingFiltering=true&project=ifpv-drone-racing-league-003&prefix=&forceOnObjectsSortingFiltering=false)
- [x] Balanceador de carga entre regiones para la API [con autoescalamiento por región](https://console.cloud.google.com/net-services/loadbalancing/details/httpAdvanced/uploader-load-balancer?project=ifpv-drone-racing-league-003&hl=en)
- [x] Requerimientos funcionales. 
- [x] Colecciones, documentación y escenarios de pruebas en Postman. [LINK](https://documenter.getpostman.com/view/9218623/2sA3BobXsu).
- [x] [Plan de análisis de capacidad](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/wiki/E3-%E2%80%90-Plan-de-An%C3%A1lisis-de-Capacidad). 
  - [Escenario 1](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/wiki/Escenario-1-Semana-5#entorno)
  - [Escenario 2](https://github.com/MISW4204-2024-desarrollo-sw-nube/interna-FPV-drone-racing-league/wiki/Escenario-2-Semana-5#entorno)