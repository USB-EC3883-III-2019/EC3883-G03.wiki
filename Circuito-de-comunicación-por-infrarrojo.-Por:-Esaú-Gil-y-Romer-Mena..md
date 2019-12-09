Funcionamiento:

Circuito de adquisición:

Nuestro Circuito de comunicación por infrarrojo tiene como primera etapa de funcionamiento un circuito de adquisición, en el cual, para cada uno de los sensores empleados, Sonar, Lidar, Receptor Led y circuito emisor de la señal a través de un led, y motor de paso, se tomaron en cuenta sus características de funcionamiento. 

En lo que respecta al  circuito de adquisición del Sonar, el Lidar, y el motor de paso, el circuito es el mismo que se empleó en la primera parte del curso para la elaboración del Solindar, por ello, para conocer lo referente al circuito de adquisición para estos sensores, pueden emplear el siguiente [enlace](https://github.com/USB-EC3883-III-2019/EC3883-G03/wiki/Solindar.-Por:-Esa%C3%BA-Gil-y-Romer-Mena#circuito-de-adquisici%C3%B3n). 

En cuanto al circuito emisor, a través del cual se va a enviar el mensaje, está conformado por una compuerta AND, la cual tiene como entradas la señal del PWM, señal portadora, y la que viene del puerto que envía la información del mensaje desde el DEMOQE128. Luego, la salida de la compuerta AND va conectada a la base del transistor y la salida del mensaje es un diodo led que está conectado en el colector de nuestro transistor. Por otro lado, el sensor receptor del led, el TSOP11, funciona con un voltaje Vcc= 5V, sin embargo, la señal de salida debió ser atenuada con una resistencia para que el valor de dicha señal no superara los 3V y pudiera ir directamente conectada al puerto receptor de información del DMOQE128. 

A continuación, una imagen del circuito de adquisición completo:

## Recursos empleados:

En el siguiente [enlace](https://github.com/USB-EC3883-III-2019/EC3883-G03/wiki/Solindar.-Por:-Esa%C3%BA-Gil-y-Romer-Mena#sensores) pueden conocer sobre los sensores empleados en la primera parte del curso para la elaboración del Solindar y que estuvieron también relacionados con este proyecto.

Con relación al TSOP11, en la siguiente imagen pueden ver sus principales caracteristicas:

![](https://github.com/USB-EC3883-III-2019/EC3883-G03/raw/master/docs/Anteproyecto%202/Imagenes/TSOP11%20caracteristicas.JPG)

## Demoqe 128:

Sobre el ya hemos indicado sus funcionalidades en los diferentes proyectos anteriores, por lo cual pasaremos a lo referente a su programación.

A continuación, una imagen del circuito completo:


## Programación del Demoqe128:

Para el desarrollo de este segundo proyecto, fue necesaria la implementación de dos DEMOQE128, ya que se necesitaba enviar y recibir información a través del puerto serial, desde y hacia la interfaz de la aplicación. En uno de los Demoque128 se copió el código referente al envío del mensaje, que para el desarrollo de la aplicación, enviaba un mensaje fijo, y en el otro, estaba conectada la sección del circuito referente a la recepción del mensaje, cuyo código tenía cargado. Es importante destacar que el Demoqe128 presenta ciertas restricciones que no le permiten enviar y recibir información al mismo tiempo, por lo cual se copiaron en Demoqe diferentes los códigos de envío y recepción de mensajes. 

Una vez lista la aplicación, el código de envío y recepción del mensaje fue habilitado en uno de los Demoqe128 puesto que, cómo el envío y recepción de mensajes no se va a hacer de manera simultanea, el mensaje va a tardar lo que tarde en estar libre los puertos.

  