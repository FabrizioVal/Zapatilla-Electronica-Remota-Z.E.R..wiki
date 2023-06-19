![image](https://github.com/FabrizioVal/Zapatilla-Electronica-Remota-Z.E.R./assets/133114947/3a847ce1-5721-448f-8d8a-93ee6678d749)

1. ¿Que es nuestro proyecto?
2. ¿Cómo funciona el sistema operativo del proyecto?
3. Contenidos

##  ¿Que es nuestro proyecto?

Hay ocasiones en las cuales nos encontramos fuera de casa y puede ocurrir que dejemos algo enchufado accidentalmente. 
Para evitar esto, uno puede usar ZER (Zapatilla Electrónica Remota) la cual puede activar o desactivar el toma que necesitemos. Como su nombre lo dice, esta es una zapatilla electrónica que puede ser controlada de forma inalámbrica. Además, los estados de conexión de sus tomas de corriente pueden ser monitoreados desde un dispositivo celular.


##  ¿Cómo funciona el sistema operativo del proyecto? 

El proyecto se divide en 3 partes principales:

1. Parte física (zapatilla)
2. Intermediario (Servidor)
3. Aplicación Móvil

Por un lado, la parte que el cliente usará para comunicarse con ZER es la Aplicación Móvil. Esta enviará mensajes para sobrescribir los estados de conexión existentes (Por ejemplo “ON” o “OFF”). Los mensajes son enviados y recibidos a través del protocolo de comunicación MQTT. La información enviada desde la parte móvil se almacena en un servidor, también llamado broker. (En este caso, estaremos usando el broker "EMQX")

Por otro lado, la parte física es donde se conectan los dispositivos a cargar o usar. La zapatilla tiene incorporado un microcontrolador, el cual actualiza los estados de conectividad en base a lo que se publica en el servidor.

<img src="https://github.com/FabrizioVal/Zapatilla-Electronica-Remota-Z.E.R./assets/133114947/bf0d843f-fc38-4f06-86a5-f68bc4dab72c" width="800" height="500" />

A continuacion, se adjuntan material e sitios web relacionados con lo anteriormente nombrado:

* [Sitio oficial de MQTT](https://mqtt.org/)

* [Sitio oficial de EMQX](https://www.emqx.io/)

## Contenido del proyecto

Por ahora, las subramas de las cuales se compone este proyecto son: 

[Codigo Android Studio](https://github.com/FabrizioVal/Zapatilla-Electronica-Remota-Z.E.R./wiki/Codigo-Android-Studio)

[Codigo Arduino](https://github.com/FabrizioVal/Zapatilla-Electronica-Remota-Z.E.R./wiki/Codigo-Arduino)

[Esquematicos-y-PBC´s](https://github.com/FabrizioVal/Zapatilla-Electronica-Remota-Z.E.R./wiki/Esquematicos-y-PBC%E2%80%99s)

## Colaboradores

Abajo se adjuntan las cuentas de los participantes de este trabajo:

**Aplicacion Movil**

[FabrizioVal](https://github.com/FabrizioVal)

[Octaviolx](https://github.com/Octaviolx)

**PCB's, Esquematicos y estructura fisica de Z.E.R.**

[Pierini Franco](https://github.com/Pierini-Franco)

[juanjopsk](https://github.com/juanjopsk)

**Programacion de la parte fisica**

[RodrigoSturm14](https://github.com/RodrigoSturm14)

