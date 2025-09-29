# 📑 Índice del Proyecto – Implementación de Protocolo CoAP

## 1. Introducción

* Objetivo del proyecto
* Contexto: Smart Manufacturing e IoT
* Motivación del uso de CoAP

El objetivo de este apartado es explicar como se realizo el proyecto, para abordar el desarrollo de este proyecto realizamos un [backlog](https://marendonq.atlassian.net/jira/software/projects/SCRUM/boards/1atlOrigin=eyJpIjoiZGQ5MDI1YThlOWQ3NDYxMmFjMmIwZWM1YjY3NWUwNGUiLCJwIjoiaiJ9) y usamos agilismo para llevar acabo este proyecto. Las tecnologías del proyecto y grandes aspectos técnicos fueron escogidos en concordancia con las habilidades técnicas del equipo y dimos espacios para adaptarse con las mismas; la interfaz UDP, el manejo de hilos y la capa lógica de la interfaz por ejemplo son aspectos elegidos por el equipo basados en el tiempo y alcance del proyecto.

## 2. Antecedentes

* Descripción del protocolo CoAP (RFC 7252)
* Tipos de mensajes: CON, NON, ACK, RST
* Métodos soportados: GET, POST, PUT, DELETE
* API de sockets de Berkeley

El protocolo CoAP es un protocolo que para ser ligero deja muchas decisiones de implementacion en manos del desarrollador, nuestro desarrollo denota la sencillez de protocolo y como este con un simple codigo ya comenzar a funcionar en ciertos casos, es importante para que la robustez y compatibilidad del protocolo cumplir con los "must" o obligaciones del protocolo pero, debido a la complejidad de la implementación optima de estas obligaciones y el tiempo del proyecto nuestro, la implmentación de nuestro protocolo tiene un enfoque a cumplir las necesidades de la arquitectura general del proyecto y escalar en las partes donde debe por ejemplo (El manejo de hilos para cada mensaje en contraste con la falta de dinamismo para los tamaños de los buffer y las opciones).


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



## 8. Conclusiones

* Aprendizajes
* Retos encontrados
* Posibles mejoras

## 9. Referencias

* RFC 7252 (CoAP)
* Beej’s Guide (C y Network Programming)
* Otros recursos

---

👉 Con este índice puedes dividir el repositorio en carpetas así:

```
/server
   ├── coap_parser.c
   ├── coap_router.c
   ├── logger.c
   ├── ...
/client
   ├── esp32/
   └── console/
/docs
   ├── README.md
   ├── diseño.md
   └── protocolo.md
```
