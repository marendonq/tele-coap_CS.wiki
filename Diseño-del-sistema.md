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