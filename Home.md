# 📑 Índice del Proyecto – Implementación de Protocolo CoAP

## 1. Introducción

* Objetivo del proyecto
* Contexto: Smart Manufacturing e IoT
* Motivación del uso de CoAP

## 2. Antecedentes

* Descripción del protocolo CoAP (RFC 7252)
* Tipos de mensajes: CON, NON, ACK, RST
* Métodos soportados: GET, POST, PUT, DELETE
* API de sockets de Berkeley



## 4. Implementación

### 4.1 Estructura del Código

* Organización en módulos (`coap_parser.c`, `coap_router.c`, `server_thread_per_request.c`, etc.)
* Descripción de funciones principales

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

## 6. Documentación del Protocolo

* Diagramas de flujo de interacción
* Ejemplo de mensajes (hex + formato parseado)
* Casos de error y manejo (404 Not Found, 500 Internal Server Error, etc.)

## 7. Resultados y Pruebas

* Logs de ejecución del servidor
* Ejemplos de requests y responses
* Pruebas con múltiples clientes concurrentes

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
