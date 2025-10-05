# 📑 Índice del Proyecto – Implementación de Protocolo CoAP

## 1. Introducción

El objetivo de este apartado es explicar como se realizo el proyecto, para abordar el desarrollo de este proyecto realizamos un [backlog](https://marendonq.atlassian.net/jira/software/projects/SCRUM/boards/1atlOrigin=eyJpIjoiZGQ5MDI1YThlOWQ3NDYxMmFjMmIwZWM1YjY3NWUwNGUiLCJwIjoiaiJ9) y usamos agilismo para llevar acabo este proyecto. Las tecnologías del proyecto y grandes aspectos técnicos fueron escogidos en concordancia con las habilidades técnicas del equipo y dimos espacios para adaptarse con las mismas; la interfaz UDP, el manejo de hilos y la capa lógica de la interfaz por ejemplo son aspectos elegidos por el equipo basados en el tiempo y alcance del proyecto.

## 2. Antecedentes

El protocolo CoAP es un protocolo que para ser ligero deja muchas decisiones de implementacion en manos del desarrollador, nuestro desarrollo denota la sencillez del protocolo y como este con un simple codigo ya puede comenzar a funcionar en ciertos casos, es importante para que la robustez y compatibilidad del protocolo cumplir con los "must" o obligaciones del protocolo pero, debido a la complejidad de la implementación de estas obligaciones y el tiempo del proyecto, la implmentación de nuestro protocolo tiene un enfoque a cumplir las necesidades de la arquitectura general del proyecto y escalar en las partes donde debe, por ejemplo (El manejo de hilos para cada mensaje en contraste con la falta de dinamismo para los tamaños de los buffer y las opciones).


## 3.Compilación y Ejecución

* Uso de `make` con Makefile

Haciendo `make` en la raiz del proyecto se crean 3 ejecutables, `coap_server`, `coap_cli` y `multi_client`

* Ejecucion usando `gcc` para cada componente

Servidor:
```bash
cd "/server"
gcc -o coap_server main.c coap_api.c server_thread_per_request.c coap_parser.c coap_router.c data_store.c message.c logger.c -lpthread
```

Simulador ESP (solo POST):
```bash
cd "../esp"
gcc -o multi_client multi_client_threaded.c ../server/message.c -lpthread
```

Cliente CLI:
```bash
cd "../client"
gcc -o coap_cli coap_cli.c ../server/message.c
```

#### Ejecución del servidor:

  ```bash
  ./server <PORT> <LogFile>
  ```
Donde PORT es el puerto donde el servidor escucha, este debe ser fijado en `5683` y log file tiene que ser el nombre de un archivo .log donde se guardara el registro de interacciones del servidor.

#### Ejecución de clientes (ESP32 y consola)

Para la aplicacion del cliente que consulta los datos se ejecuta de la siguiente manera 




---
## En desarrollo!@#$%^&*()_+
---




Ademas para pruebas en desarrollo preparamos un programa que simula el múltiple envió de datos desde varios ESP32.

Los argumento para la ejecucion del programa son los siguiente

`./multi_client <host> <puerto> <ruta> <num_devices> [interval_ms=5000] [rounds=0] [mode=non|con]`

Simulador (terminal 2, ejemplos):
```bash
# POST 2 dispositivos, 2 rondas
./multi_client 127.0.0.1 5683 /sensors/temp 2 500 2 con
```
### 4. Despliegue en AWS EC2

* Configuración de instancia EC2

se crea un instancia EC2: 
<img width="438" height="256" alt="image" src="https://github.com/user-attachments/assets/10956dfd-6d93-4bec-b242-91b775403559" />

Se configura para que pueda recibir trafico desde cualquier IP en el puerto de UDP, esto se hace creando un grupo de seguridad con estas característica y agregándolo a la instancia que ya trae por defecto conexión TCP 

* Asignación de Elastic IP

Para poder tener el servidor en la misma direccion IP generamos una direccion IP elastica y la asociamos a la instancia
<img width="1664" height="160" alt="image" src="https://github.com/user-attachments/assets/4c4c2769-3e28-4518-aeb0-f4c890b8bab3" />



* Apertura de puertos (UDP 5683)

## 5. Guía de Uso

* Cómo levantar el servidor
* Cómo interactuar con el cliente ESP32
* Cómo consultar/modificar datos desde la aplicación cliente



## 6. Conclusiones

El desarrollo de este proyecto permitió afianzar conocimientos tanto en el protocolo CoAP como en la programación de sistemas distribuidos en C sobre Linux. Uno de los principales aprendizajes fue comprender en detalle cómo se estructura un mensaje CoAP a nivel de bits y qué papel cumplen cada uno de sus campos (tipo, código, identificador, token y opciones). Asimismo, la construcción del cliente y del servidor permitió interiorizar el ciclo completo de comunicación: desde la creación del socket y el envío de un datagrama UDP, hasta el parseo del mensaje y la generación de una respuesta adecuada. Otro aprendizaje significativo fue la importancia de contar con módulos bien definidos (parser, router, logger, API), ya que esta organización facilita la depuración, el entendimiento del sistema y la posibilidad de reutilizar código en distintos escenarios.

Durante la implementación se presentaron varios retos. El primero fue lograr que la serialización y deserialización de los mensajes se ajustara estrictamente a la especificación del protocolo, pues pequeños errores en la manipulación de bytes podían hacer que los mensajes fueran inválidos. También fue un desafío manejar correctamente la concurrencia mediante la estrategia de thread-per-request, dado que implicaba garantizar que cada hilo trabajara con estructuras aisladas para evitar condiciones de carrera. Otro reto estuvo en la gestión de errores y excepciones, especialmente al decidir cómo debía responder el servidor ante mensajes malformados, timeouts o recursos inexistentes. Finalmente, la integración del cliente interactivo trajo sus propias dificultades, en particular en la interpretación de parámetros y el manejo del payload en formato JSON.

En cuanto a posibles mejoras, una de las principales líneas de trabajo futuro sería la incorporación de soporte para seguridad, siguiendo el estándar CoAPs (basado en DTLS), de manera que la comunicación no solo sea confiable sino también protegida contra accesos no autorizados. Otra mejora potencial sería optimizar el manejo de concurrencia, reemplazando el modelo thread-per-request por un esquema basado en thread pool o incluso en I/O asíncrona, lo que permitiría escalar mejor ante una alta carga de clientes. También sería valioso enriquecer el cliente de consola con funcionalidades de historial de comandos, auto-completado de rutas y un modo de scripting que facilite la ejecución automática de pruebas. Finalmente, a nivel de servidor, podría integrarse un sistema de almacenamiento persistente para que los datos gestionados por recursos POST o PUT no se pierdan entre ejecuciones.

En conclusión, el proyecto no solo cumplió con los objetivos propuestos de implementar un cliente y servidor CoAP funcionales, sino que además dejó abierta la puerta a múltiples extensiones y mejoras que reflejan el potencial de este protocolo en entornos de IoT y comunicaciones ligeras.

## 7. Referencias

* [RFC 7252 (CoAP)](https://datatracker.ietf.org/doc/html/rfc7252)
* [C Crash Course](https://www.youtube.com/watch?v=1uR4tL-OSNI&t=8090s)
* [BSD Socket](https://www.keil.com/pack/doc/mw6/network/html/using_network_sockets_bsd.html)

