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

<img width="701" height="621" alt="diagramaComponentesCoAPProyecto1" src="https://github.com/user-attachments/assets/6defe9dd-ab07-414b-b59a-7f7cb23d2831" />  

La idea de este diagrama es similar a la de la arquitectura general, pero representada a nivel de “clases” en el código y con sus métodos más importantes, con el fin de observar cómo se comporta el sistema y qué funciones cumple. Por ejemplo, `CoAP API` corresponde al módulo que expone las funcionalidades de nuestro protocolo al servidor, facilitando su uso. La lógica del servidor hace referencia al subconjunto de funcionalidades del protocolo CoAP que satisfacen las necesidades de nuestra arquitectura general.

También se observa el *Logger* con todo su conjunto de funcionalidades, el *Parser* y el *Router*. El primero se encarga de recibir los bits del *buffer* obtenido mediante la API de Berkeley, convertirlos en información manipulable dentro de un `struct` de C y, además, realizar la serialización. El segundo se encarga de identificar el `URI Path` del mensaje parseado y enviarlo a su respectivo *handler* registrado. El *Logger* puede ser invocado desde cualquiera de los módulos para registrar eventos relevantes en el funcionamiento del protocolo.

## 3. Cliente de Consulta (Consola/Escritorio)

# TODO: Documentar

* Funcionalidades: GET, PUT, DELETE
* Ejemplos de uso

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


### Manejo de tokens e IDs

Para cada respuesta el token y el ID son copiados inmediatamente ya que solo mandamos respuesta con el contenido solicitado adentro. Y el recurso de acceso al disco no demora en consumirse.