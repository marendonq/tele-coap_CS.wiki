# 1 Estructura del Código

El servidor CoAP implementado en este proyecto se organiza en distintos módulos, cada uno con una responsabilidad específica dentro del ciclo de vida de un mensaje. Esta modularización permite separar la lógica de red, el parseo de mensajes, el enrutamiento hacia funciones de aplicación y el registro de eventos, facilitando tanto la comprensión como la extensión futura del sistema.

En primer lugar, el módulo `server_thread_per_request.c` es el encargado de manejar las comunicaciones UDP a bajo nivel. Este abre un socket en el puerto definido y queda a la espera de datagramas entrantes. Cada mensaje recibido se encapsula en una estructura con la información relevante (buffer, dirección del cliente, tamaño, etc.) y se asigna a un nuevo thread para su procesamiento. La estrategia adoptada es de tipo *thread-per-request*, donde cada datagrama se atiende en paralelo, de manera independiente. Esto simplifica el manejo concurrente y permite escalar cuando hay múltiples clientes interactuando con el servidor.

Una vez recibido un paquete, el siguiente paso es pasarlo al *parser*. El archivo `coap_parser.c` implementa las funciones de conversión entre los bytes crudos obtenidos del socket y una representación estructurada en memoria (`coap_message_t`). Durante este proceso se validan campos como la versión, el tipo de mensaje, la longitud del token, el código de operación y el identificador de mensaje. Si la deserialización es exitosa, la información resultante se entrega al *router*; de lo contrario, el mensaje se considera inválido y se registra en los logs como tráfico no reconocido.

El *router*, implementado en `coap_router.c`, se encarga de identificar el recurso solicitado a partir de las opciones `Uri-Path` y delegar la petición al *handler* adecuado. Cada ruta puede estar asociada a un método específico (GET, POST, PUT o DELETE) y a una función de aplicación encargada de generar la respuesta. En este sentido, el router es la pieza que conecta la lógica del protocolo con las funcionalidades que se quieran exponer en el servidor.

Otro componente fundamental es el *logger*, definido en `logger.c`, que mantiene un registro persistente de las actividades del servidor. Este módulo se invoca tanto desde la lógica de red como desde el parser y el router, almacenando información sobre mensajes recibidos, respuestas enviadas, errores o situaciones excepcionales. Su función es clave para la depuración y para dejar trazabilidad de las pruebas realizadas.

Finalmente, la construcción de respuestas sigue un proceso similar al de la recepción. Una vez que el router decide qué código debe devolverse (por ejemplo, un `2.05 Content` o un `4.04 Not Found`), el módulo de mensajes (`message.c`) ensambla una nueva estructura CoAP. Posteriormente, esta se serializa de vuelta a un arreglo de bytes y se envía al cliente por el socket. En caso de tratarse de mensajes NON (no confirmables), la lógica evita enviar respuesta, respetando la semántica del protocolo.

A nivel de flujo, el camino que sigue cada mensaje puede representarse de la siguiente manera: 

<img width="1050" height="462" alt="diagramaClasesProyecto1" src="https://github.com/user-attachments/assets/db430c75-b29f-4885-9b92-ad203618d09b" />



En caso de error en cualquiera de las etapas, se genera un log correspondiente y, si es posible, se devuelve un código acorde a la situación.

En cuanto a los mensajes, durante las pruebas fue posible visualizar tanto su forma en bruto (hexadecimal) como su interpretación estructurada. Por ejemplo, un request típico puede llegar como una secuencia de bytes `44 01 ab cd b2 ...` que, una vez parseada, se interpreta como un `CON GET` con cierto identificador y token. El sistema imprime ambos niveles de detalle, lo que permite validar que la implementación es consistente con la especificación.

El manejo de errores también se contempla en distintos niveles. Si el recurso solicitado no existe, el router genera un código `4.04 Not Found`. En caso de errores internos en la ejecución de un handler, se devuelve un `5.00 Internal Server Error`. Los mensajes malformados, por su parte, se descartan y quedan registrados como datos sin parsear. De esta forma, se asegura que el servidor se mantenga robusto frente a situaciones inesperadas.

---

# 2. Resultados y Pruebas

Durante la etapa de validación, se realizaron diversas pruebas de comunicación entre clientes y el servidor CoAP. Los logs del sistema muestran claramente el ciclo de vida de cada petición: desde la recepción de bytes en el socket, pasando por el parseo exitoso, la invocación del handler correspondiente y la respuesta generada. Cada evento se registra con detalle, incluyendo la dirección IP y el puerto del cliente, el tamaño del mensaje y el thread que estuvo a cargo de procesarlo.

Los ejemplos de requests y responses evidencian el correcto funcionamiento de la implementación. Al enviar un `GET` hacia un recurso disponible, el servidor responde con el código adecuado (`2.05 Content`) y el payload esperado. En el caso de un `POST`, los datos son almacenados y confirmados con un `2.01 Created`. Para recursos inexistentes, el sistema devuelve consistentemente un `4.04 Not Found`, mientras que errores intencionalmente provocados en los handlers generan un `5.00 Internal Server Error`.

Un aspecto importante fue la validación con múltiples clientes concurrentes. Gracias a la estrategia de *thread-per-request*, el servidor logró atender varias solicitudes en paralelo, asignando un thread distinto a cada una y registrando en los logs cuántos hilos estaban activos en cada momento. Esta prueba demostró la capacidad del sistema para manejar simultáneamente distintos clientes sin que se bloqueen entre sí, manteniendo además estadísticas globales de mensajes procesados.

En general, los resultados muestran que la implementación cumple con los objetivos planteados: soporta las operaciones básicas del protocolo CoAP, maneja correctamente casos de éxito y error, y ofrece trazabilidad completa de lo ocurrido en el servidor. Al mismo tiempo, la arquitectura modular facilita la extensión futura, ya sea para agregar nuevos recursos, mejorar la persistencia o implementar mecanismos más sofisticados de control de concurrencia.

