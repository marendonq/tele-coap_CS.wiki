# Diseño del Sistema

## 1. Arquitectura General

### Flujo de comunicación

Nuestra implementación se enfoca en la utilidad del protocolo desde la perspectiva del servidor. En primer lugar, se debe registrar una función encargada de manejar el contenido y exponer el recurso ofrecido por el servidor a través de un URI y un método específicos. No tendría sentido iniciar el servidor sin haber definido un recurso, aunque técnicamente es posible hacerlo. Una vez realizado este registro, se inicia el servidor CoAP mediante el comando coap_server_start, quedando listo para escuchar solicitudes. Para el monitoreo, el protocolo incluye una entidad llamada Logger, responsable de registrar en un archivo .log todos los eventos relevantes, como mensajes recibidos, errores detectados y respuestas enviadas.

![Diagrma de flujo de los mensajes](https://github.com/user-attachments/assets/298f8f17-6efb-4fb8-996d-2973ca8c0963)

Cuando llega un mensaje UDP, el servidor crea un hilo independiente con el fin de no bloquear el hilo principal encargado de la escucha. A este nuevo hilo se le pasa el payload del mensaje para que continúe con su procesamiento. Aunque no aparece en el diagrama, se asume que el mensaje recibido sigue correctamente la estructura definida por el protocolo CoAP. En caso contrario, el Parser detecta el error, lo registra en el servidor y descarta el mensaje, tal como lo indica el RFC.

Si el mensaje se parsea correctamente, se revisan sus opciones. Actualmente, solo se soportan COAP_OPTION_URI_PATH (11) y COAP_OPTION_CONTENT_FORMAT (12), lo que permite encaminar la solicitud hacia su handler correspondiente. El handler es la función que interactúa con la capa de persistencia. Una vez finalizada esta interacción, el hilo procede a responder al cliente, siempre que la solicitud original sea de tipo CON.

### Diagrama de interaccion entre entidades importantes del protocolo 

En la comunicación participan el servidor montado en una instancia de Amazon Web Services, el cliente ejecutándose en una máquina local y los múltiples ESP32 que alimentan de datos al servidor. Para mantener la comunicación entre estas máquinas utilizamos el protocolo de nivel de aplicación CoAP. En el servidor se encuentra nuestra implementación del protocolo, que expone al desarrollador funcionalidades para interactuar con el mismo (API). La aplicación del cliente consume una implementación ya existente y, en el caso de los ESP32, no encontramos implementaciones útiles del protocolo, por lo que desarrollamos un código que construye los mensajes CoAP con la información y parámetros requeridos, simulando así una librería CoAP funcional.

<img width="701" height="621" alt="diagramaComponentesCoAp" src="https://github.com/user-attachments/assets/fffa8f55-ea06-4d42-86e0-15ac1ef0b223" />

La idea es que en el servidor se registre una URI que responda bajo el método POST, de manera que los ESP32 puedan enviar las temperaturas que registran. Para el cliente, en cambio, se utiliza otra URI distinta en la que se implementan las operaciones CRUD, y cada una de estas solicitudes es respondida con un ACK.

## 2. Servidor CoAP

Por último, se presenta un diagrama que muestra las interacciones y su orden entre componentes abstractos del sistema. Este diagrama no implica que cada componente esté modularizado ni que los nombres de las funciones correspondan exactamente al código; su propósito es explicar cómo funcionan e interactúan las distintas abstracciones y qué roles cumplen para lograr una comunicación exitosa.

<img width="1050" height="462" alt="diagramaClasesProyecto1" src="https://github.com/user-attachments/assets/9c7f14e1-eb0d-44f7-9a58-983a4bc85aa1" />



La idea de este diagrama es similar a la de la arquitectura general, pero representada a nivel de “clases” en el código y con sus métodos más importantes, con el fin de observar cómo se comporta el sistema y qué funciones cumple. Por ejemplo, `CoAP API` corresponde al módulo que expone las funcionalidades de nuestro protocolo al servidor, facilitando su uso. La lógica del servidor hace referencia al subconjunto de funcionalidades del protocolo CoAP que satisfacen las necesidades de nuestra arquitectura general.

También se observa el *Logger* con todo su conjunto de funcionalidades, el *Parser* y el *Router*. El primero se encarga de recibir los bits del *buffer* obtenido mediante la API de Berkeley, convertirlos en información manipulable dentro de un `struct` de C y, además, realizar la serialización. El segundo se encarga de identificar el `URI Path` del mensaje parseado y enviarlo a su respectivo *handler* registrado. El *Logger* puede ser invocado desde cualquiera de los módulos para registrar eventos relevantes en el funcionamiento del protocolo.

## 3. Cliente de Consulta (Consola/Escritorio)

El cliente desarrollado corresponde a una aplicación de terminal que permite interactuar con un servidor CoAP de manera sencilla mediante comandos escritos en consola. La idea de este componente es brindar una herramienta interactiva para enviar solicitudes al servidor y observar sus respuestas en tiempo real, sin necesidad de programar cada interacción manualmente.

Cuando el cliente inicia, se presenta un pequeño menú con los comandos disponibles. Estos incluyen las operaciones principales del protocolo: `GET`, `POST`, `PUT` y `DELETE`, además de la opción `quit/exit` para salir del programa. Cada comando sigue un formato similar, donde el usuario especifica la dirección del host, el puerto, el recurso al que quiere acceder, el tipo de mensaje (confirmable o no confirmable) y, en el caso de `POST` y `PUT`, un payload en formato JSON. De esta manera, es posible realizar consultas, insertar información, actualizar recursos o eliminarlos del servidor con una sola línea en la consola.

Internamente, cada vez que se ejecuta un comando, el cliente construye un mensaje CoAP con los parámetros proporcionados. Para esto, genera un identificador de mensaje (Message ID) y un token aleatorio, ambos necesarios para dar seguimiento a la transacción. Luego se serializa el mensaje y se envía mediante un socket UDP al servidor indicado. En caso de que se trate de un mensaje confirmable (CON), el cliente espera la respuesta dentro de un tiempo límite; si llega, se valida que corresponda al mensaje enviado, se procesa y se muestra en pantalla el código de respuesta junto con el payload recibido. Si la respuesta no llega en el tiempo esperado, se notifica al usuario del timeout, manteniendo la coherencia con el comportamiento definido en el protocolo.

El payload transmitido o recibido se trata como texto plano, aunque en este proyecto se trabaja principalmente con JSON para facilitar la interpretación de la información en los ejemplos. Cuando se utiliza un `POST` o `PUT`, el cliente agrega automáticamente la opción `Content-Format=application/json` para indicar al servidor que el contenido transmitido es de este tipo. De forma similar, el path ingresado por el usuario se fragmenta y se traduce en múltiples opciones `Uri-Path`, siguiendo las reglas de construcción de un mensaje CoAP.

En cuanto a la experiencia de uso, el cliente muestra claramente qué se envió y qué se recibió. Por ejemplo, al ejecutar un `GET` sobre el recurso `/sensors/temp`, la consola imprime tanto el mensaje transmitido (con su identificador y tamaño en bytes) como la respuesta del servidor, incluyendo el código de estado y el payload, en caso de existir. Esto facilita la depuración y comprensión del flujo de comunicación entre cliente y servidor.

En conclusión, este cliente de consulta funciona como una interfaz directa con el protocolo CoAP, implementando los aspectos más relevantes de la especificación: construcción de mensajes, asignación de identificadores, registro de transacciones y manejo de confirmaciones. Al mismo tiempo, mantiene una interacción simple y flexible desde la terminal, que permite probar recursos, validar funcionalidades del servidor y observar en detalle las respuestas del sistema.

## 4. Especificación del Protocolo Implementado

### Formato de mensajes
Para el formato de los mensajes se usa un `struct` donde cada atributo es un `uint8_t` que es un entero de 8 bits donde se guardan los valores del mensaje CoAP, estos son:  
<table>
<tr>
<td>

- ver
- type
- tkl
- code
- mid

</td>
<td>

- token
- options
- options_len
- payload
- payload_len

</td>
</tr>
</table>

Para el URI, tenemos un arreglo de 128 carateres, pero no soportamos opciones de valor o delta extenidos, esto no es necesario debido a que las únicas opciones que damos por reconocidas son el URI y el formato del contenido. Ademas para la simplicidad del protocolo manejas un valor no reservado `COAP_RESPONSE_NO_REPLY` para etiquetar los NON dentro del programa e ignorarlos pero si pasarlos al handler.

### Manejo de Tokens e IDs

En esta implementación de CoAP, la identificación de cada transacción se basa en dos elementos principales: el **Message ID (MID)** y el **Token**. Ambos trabajan en conjunto para garantizar que cada solicitud enviada pueda ser reconocida y correlacionada correctamente con su respuesta.

El **Message ID** se genera de forma incremental a través de la función `next_message_id()`. Este valor numérico permite identificar de manera única cada mensaje en tránsito, lo que resulta fundamental para manejar retransmisiones y evitar duplicados. Cada vez que el cliente envía una solicitud, se le asigna un nuevo MID que permanece activo hasta que se recibe la respuesta correspondiente.

Por otro lado, el **Token** se utiliza para diferenciar solicitudes que puedan compartir un mismo MID. En esta implementación se genera de manera pseudoaleatoria con la función `generate_token()`, con una longitud fija de 2 bytes, aunque el estándar permite entre 1 y 8 bytes. Gracias a este identificador, el cliente puede enviar varias solicitudes en paralelo y, aun si comparten el mismo MID, seguir distinguiendo cada una por su token asociado.

Cuando se emite una solicitud, el par **MID + Token** se almacena en una tabla de transacciones mediante `register_transaction()`. Una vez recibida la respuesta, dicha transacción se elimina con `clear_transaction()`. De esta forma, el manejo de memoria es muy eficiente: los datos solo se mantienen mientras dura la comunicación y se liberan de inmediato al completarse.

En resumen, el Message ID aporta confiabilidad y control frente a duplicados o retransmisiones, mientras que el Token asegura la correlación entre múltiples solicitudes concurrentes. Ambos se generan y procesan de manera inmediata, lo que minimiza el consumo de recursos y evita cualquier retardo en el sistema.
