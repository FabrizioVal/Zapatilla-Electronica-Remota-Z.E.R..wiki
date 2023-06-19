
En esta sección se encuentra información acerca de los códigos usados para la aplicacion movil, metodología de desarrollo, diseño de la interfaz gráfica, sitios y programas usados, entre otros aspectos.

# Introducción

Para que nuestro proyecto pueda funcionar, uno de sus elementos principales debe ser una aplicación móvil, a través de la cual el cliente puede comunicarse con Z.E.R.

Con el fin de lograr esto, se usó [Android Studio](https://developer.android.com/studio?gclid=CjwKCAjw-b-kBhB-EiwA4fvKrHWF7dEld5L7j7yGSOrwoIUlW2tFNFikGnJIyNGhKSecBbmhIshDMhoCdiIQAvD_BwE&gclsrc=aw.ds) como programa de desarrollo y JavaScript como lenguaje de programación. Debido a que estamos usando MQTT, necesitamos poseer un servidor/broker de pruebas. En este caso, usamos [shiftr.io](https://www.shiftr.io/). 
Por último, el protocolo necesita usar una librería de donde extraer sus funciones, para este proyecto se usaron [Eclipse Paho Libraries](https://www.eclipse.org/paho/).

## Android Studio

Los dos componentes principales que se trabajan en esta sección son interfaz gráfica y código de funcionamiento. 

Por un lado, el código se conectará con el broker a través de [TCP](https://openwebinars.net/blog/que-es-tcpip/#:~:text=TCP%20es%20el%20Protocolo%20de,un%20transporte%20fiable%20de%20datos) (Transmission Control Protocol).

El broker no solo puede ser shiftr.io, podría ser cualquiera siempre y cuando se lo conecte adecuadamente. Después de esto, el código se suscribe automáticamente a los “topics” que necesita. Estos son los espacios donde se guardan y sobrescriben los datos que uno envíe. (ON, OFF, etc). 

Al lograr la conexión necesaria, el código habilita la interacción del usuario-broker. Ya que el dispositivo móvil se encuentra suscrito a sus topics, se podrá visualizar el estado de los tomas de corriente.

Por otro lado, la interfaz gráfica posibilita el encendido y apagado de los tomas de forma manual. Además, se puede ver la información del cliente en la parte superior. 

![image](https://github.com/FabrizioVal/Zapatilla-Electronica-Remota-Z.E.R./assets/133114947/d194bf07-dfdb-42bf-8e53-74724fa4f87f)
(Prueba BETA de la interfaz grafica)

## Pruebas de conexiones remotas al servidor

Durante y después de la programación de la aplicación, se necesitan hacer pruebas de funcionamiento. Para hacer esto, primero se crea e inicializa una instancia (servidor) en shiftr.io, y acto seguido se conecta el emulador a probar. 
Las pruebas necesarias se pueden realizar con o sin la parte física conectada.

<img src="https://github.com/FabrizioVal/Zapatilla-Electronica-Remota-Z.E.R./assets/133114947/08fcc3e0-d807-406d-882c-0ba7e52c748d" width="1000" height="500" />

## Páginas web y material usados.

[Codigo base usado proviene de este video](https://www.youtube.com/watch?v=aK9PV4GZgzs)

[Idea de codigo descartada](https://www.emqx.com/en/blog/android-connects-mqtt-using-kotlin)

[Introduccion simple de funcionamiento MQTT-Android y codigos de ejemplo](https://medium.com/swlh/android-and-mqtt-a-simple-guide-cb0cbba1931c)

[Explicacion compleja de codigo MQTT-Android usando HiveMQ como broker](https://www.hivemq.com/article/mqtt-client-library-enyclopedia-paho-android-service/)