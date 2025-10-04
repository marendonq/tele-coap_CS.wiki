## Diseño del Sistema

### 1 Arquitectura General

## Flujo de comunicación
![Diagrma de flujo de los mensajes](https://github.com/user-attachments/assets/298f8f17-6efb-4fb8-996d-2973ca8c0963)

Nuestra implementacion se enfoca en la utilidad del protocolo para el servidor, primero se deberia registrar una funcion que se encargue de manejar el contenido y exponer el recurso ofrecido por el servidor a determinado URI con determinado metodo, no tiene sentido inciar el servidor sin tener el recurso todavia pero se puede. Una vez realizado esto se inicia el servidor CoAP, con el comando `coap_server_start` y ahora si se esta escuchando, para el monitoreo del servidor existe una entidad en nuestro protocolo conocida como el *Logger* que se encarga de escribir en un archivo `.log` todos los eventos importantes que suceden con el protocolo como mensajes recibidos errores y respuesta enviadas. Una vez llegue un mensaje UDP, se crea un hilo para no bloquear, el hilo principal que escucha por mensajes y se la pasa el payload del mesanje UDP al hilo para que continue con su procesamiento. En el diagrama no aparece pero el mensaje se presupone tiene una estrcutura de mensaje CoAP correcta y en caso de que no el Parser falla y se registra un error en el servidor pero se ignora el mensaje como indica el RFC. 




* Diagrama de interaccion entre entidades importantes del protocolo (ESP32 → Servidor CoAP en EC2 → Cliente de consulta)
<img width="701" height="621" alt="diagramaComponentesCoAp" src="https://github.com/user-attachments/assets/fffa8f55-ea06-4d42-86e0-15ac1ef0b223" />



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