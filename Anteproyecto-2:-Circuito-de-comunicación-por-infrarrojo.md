Por: Esaú Gil
     Romer Mena

Introducción:

Con el desarrollo de este sistema de comunicación por infrarrojo, se busca que sea posible enviar información a través de una torre configurada como maestro a otras configuradas como esclavos, por lo tanto, será nuestra misión desarrollar la interfaz grafica y el firmware necesario para poder cumplir con el objetivo de enviar y recibir data, en un formato especifico, a traves de dichos sensores.

A través de diagramas de bloques se presentaran las etapas que componen el funcionamiento de este sistema de comunicación y se explicarán los requerimientos técnicos que debe cumplir.

Objetivo general:

El objetivo general de este segundo proyecto es construir un sistema de comunicación por infrarrojo, tomando como base al  Solindar, el cual será capaz de enviar un mensaje a otras "torres" cuando esté configurado como "Maestro" y de recibir el mensaje o transmitirlo, sirviendo como puente, cuando éste configurado como "esclavo".

Descripción del proyecto: Sistema de comunicación por infrarrojo:

Algunos de los sensores que vamos a emplear en este nuevo proyecto serán los mismos del Solindar, agregandole un receptor de infrarrojo. En el [enlace](https://github.com/USB-EC3883-III-2019/EC3883-G03/wiki/Anteproyecto-1.-SOLINDAR-(SONAR-LIDAR)#-sensores) pueden consultar los que se emplearon en el Solindar.

En este caso, se agrega uno nuevo para detectar la información enviada a través del infrarrojo, el mismo es el TSOP11. Abajo, sus principales características, y para mayor información su [datasheet](https://github.com/USB-EC3883-III-2019/EC3883-G03/blob/master/docs/Datasheet/datasheet%20TSOP11.pdf).

![](https://github.com/USB-EC3883-III-2019/EC3883-G03/blob/master/docs/Anteproyecto%202/Imagenes/TSOP11%20caracteristicas.JPG)






