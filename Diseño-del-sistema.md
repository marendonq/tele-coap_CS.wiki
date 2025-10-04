## Diseño del Sistema

### 1 Arquitectura General

## Flujo de comunicación

Nuestra implementación se enfoca en la utilidad del protocolo desde la perspectiva del servidor. En primer lugar, se debe registrar una función encargada de manejar el contenido y exponer el recurso ofrecido por el servidor a través de un URI y un método específicos. No tendría sentido iniciar el servidor sin haber definido un recurso, aunque técnicamente es posible hacerlo. Una vez realizado este registro, se inicia el servidor CoAP mediante el comando coap_server_start, quedando listo para escuchar solicitudes. Para el monitoreo, el protocolo incluye una entidad llamada Logger, responsable de registrar en un archivo .log todos los eventos relevantes, como mensajes recibidos, errores detectados y respuestas enviadas.

![Diagrma de flujo de los mensajes](https://github.com/user-attachments/assets/298f8f17-6efb-4fb8-996d-2973ca8c0963)

Cuando llega un mensaje UDP, el servidor crea un hilo independiente con el fin de no bloquear el hilo principal encargado de la escucha. A este nuevo hilo se le pasa el payload del mensaje para que continúe con su procesamiento. Aunque no aparece en el diagrama, se asume que el mensaje recibido sigue correctamente la estructura definida por el protocolo CoAP. En caso contrario, el Parser detecta el error, lo registra en el servidor y descarta el mensaje, tal como lo indica el RFC.

Si el mensaje se parsea correctamente, se revisan sus opciones. Actualmente, solo se soportan COAP_OPTION_URI_PATH (11) y COAP_OPTION_CONTENT_FORMAT (12), lo que permite encaminar la solicitud hacia su handler correspondiente. El handler es la función que interactúa con la capa de persistencia. Una vez finalizada esta interacción, el hilo procede a responder al cliente, siempre que la solicitud original sea de tipo CON.

### Diagrama de interaccion entre entidades importantes del protocolo 
<img width="701" height="621" alt="diagramaComponentesCoAp" src="https://github.com/user-attachments/assets/fffa8f55-ea06-4d42-86e0-15ac1ef0b223" />



### 2. Servidor CoAP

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