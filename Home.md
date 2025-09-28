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

## 3. Diseño del Sistema

### 3.1 Arquitectura General

* Flujo de comunicación

* Diagrama de interaccion entre entidades importantes del protocolo (ESP32 → Servidor CoAP en EC2 → Cliente de consulta)

### 3.2 Servidor CoAP

* Modelo de concurrencia (hilos por request)
* Estructuras de datos y almacenamiento
* Logger y gestión de errores

### 3.3 Cliente ESP32

* Captura de datos de sensores (temperatura, humedad)
* Envío periódico de datos (POST)
* Manejo de respuestas ACK

### 3.4 Cliente de Consulta (Consola/Escritorio)

* Funcionalidades: GET, PUT, DELETE
* Ejemplos de uso

### 3.5 Especificación del Protocolo Implementado

* Formato de mensajes
* Manejo de tokens e IDs
* Opciones soportadas (Uri-Path, Content-Format)
* Reglas de respuesta por método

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
