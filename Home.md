# 📑 Índice del Proyecto – Implementación de Protocolo CoAP

## 1. Introducción

* Objetivo del proyecto
* Contexto: Smart Manufacturing e IoT
* Motivación del uso de CoAP

El objetivo de este apartado es explicar como se realizo el proyecto, para abordar el desarrollo de este proyecto realizamos un [backlog](https://marendonq.atlassian.net/jira/software/projects/SCRUM/boards/1atlOrigin=eyJpIjoiZGQ5MDI1YThlOWQ3NDYxMmFjMmIwZWM1YjY3NWUwNGUiLCJwIjoiaiJ9) y usamos agilismo para llevar acabo este proyecto. Las tecnologias del proyecto y grandes aspectos técnicos fueron escogidos en concordancia con las habilidades técnicas del equipo y dimos espacios para adaptarse con las mismas; la interface UDP, el funcionamiento de los strcu 

## 2. Antecedentes

* Descripción del protocolo CoAP (RFC 7252)
* Tipos de mensajes: CON, NON, ACK, RST
* Métodos soportados: GET, POST, PUT, DELETE
* API de sockets de Berkeley

### 4.2 Compilación y Ejecución

* Uso de `make` con Makefile
* Ejecución del servidor:

  ```bash
  ./server <PORT> <LogFile>
  ```
* Ejecución de clientes (ESP32 y consola)

### 4.3 Despliegue en AWS EC2

* Configuración de instancia EC2
* Asignación de Elastic IP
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
