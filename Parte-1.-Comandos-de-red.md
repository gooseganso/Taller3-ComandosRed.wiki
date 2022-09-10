# Generalidades.
En esta sección se documentará las pruebas hechas de los comandos de red en el cmd de Windows con sus respectivas imágenes, además, de suministrar un análisis de los resultados obtenidos, explicaciones de su uso y por último su funcionamiento.

# IPConfig:

Como se evidencia en la imagen de abajo, el comando `ipconfig /all` enla terminal de windows nos muestra información relevante de nuestra configuración actual de red y NIC, como si el estado de DHCP, servidor DNS de nuestro Gateway, nuestro Gateway, la IP de nuestro dispositivo en la LAN, la mascara de subred; e información relevante de nuestra NIC como su fabricante y dirección MAC [1]

![image](https://user-images.githubusercontent.com/101367533/189463169-fe601c66-e706-417e-8b0a-369e6b237e42.png)

Además podemos con el comando `ipconfig -displaydns` ver las paginas que están en el cache DNS por nuestra sesión de navegación actual, como se evidencia en la siguiente imagén.
 
![image](https://user-images.githubusercontent.com/101367533/189463840-a755b728-9bcf-48c8-aa57-5168147612dc.png)


# Ping:

Es un comando útil para probar nuestra interconexión con otras IP y/o dominios. Esto lo hace a través de llamados eco por medio de solicitudes ICMP (Protocolo de mensajes de control de Internet), "Se muestra la recepción de los mensajes de respuesta de eco correspondientes, junto con los tiempos de ida y vuelta. ping es el comando TCP/IP principal que se usa para solucionar problemas de conectividad, facilidad de acceso y resolución de nombres" [2]. En la imagen siguiente se puede ver la sección de ayuda del comando `ping` en la consola de Windows.

![image](https://user-images.githubusercontent.com/101367533/189463424-097b6e61-476b-40f1-8d1e-79b8c10162ff.png)

Como se evidencia, el comando tiene una gran cantidad de parámetros que podemos usar para personalizar la solicitud ICMP, todos los argumentos juntos se verían así: `ping [/t] [/a] [/n ] [/l ] [/f] [/I ] [/v ] [/r ] [/s ] [{/j | /k }] [/w ] [/R] [/S ] [/4] [/6]`

Con algunos de estos comandos podemos personalizar la solicitud como: 
`ping \t`: Especifica que ping siga enviando mensajes de solicitud de eco al destino hasta que se interrumpa.
`ping \n "#"`: Especifica el número de mensajes de solicitud de eco que se enviarán.
`ping \l "#mb"`: Especifica la longitud, en bytes, del campo Datos en los mensajes de solicitud de eco. El valor predeterminado es 32. El tamaño máximo es 65 527.

Se hace una prueba simple de comando ping:

    1: `ping www.google.com`




![image](https://user-images.githubusercontent.com/101367533/189463987-565c5a0c-6e07-4240-b35b-c451a2ae9909.png) 

Aquí se evidencia la resolución de nombres de dominio, el tiempo de vida promedio de la solicitud, la ip a la que fue enviada (Hallado con DNS), y el tiempo de ida y vuelta de la solicitud.  

    2: `ping 8.8.4.4`

![image](https://user-images.githubusercontent.com/101367533/189464230-dbf99b54-e676-426c-8ea0-f00e96e5353d.png)

Se evidencia lo mismo que el anterior pero sin DNS.

   3: `ping 172.0.01`

![image](https://user-images.githubusercontent.com/101367533/189464276-b90da4ca-9458-476e-a4f9-f3a6793d9ea2.png)

Aquí se evidencia el ping a una IP que usualmente es privada y que no está configurada en mi LAN, por ende no es posible hacer un llamado a la misma.

# Tracert:
Es un comando ampliamente utilizado para descubrir que ruta sigue una solicitud ICMP desde nuestro dispositivo hasta el host al que enviamos la solicitud. Windows la define como "Esta herramienta de diagnóstico determina la ruta de acceso que se toma a un destino mediante el envío de mensajes de solicitud de eco del Protocolo de mensajes de control de Internet (ICMP)" [3]. Al acceder a este comando en la consola de windowsse muestra lo siguiente:

![image](https://user-images.githubusercontent.com/101367533/189464451-d15ec3df-1e75-4ba5-b31f-6f1f20ac4214.png)

Como se evidencia nuevamente, el comando tiene una gran cantidad de parámetros que podemos usar para personalizar la solicitud ICMP, todos los argumentos juntos se verían así: `tracert [/d] [/h ] [/j ] [/w ] [/R] [/S ] [/4][/6]`

Al hacer un tracert a un host bien conocido como google con el comando simple de `tracert www.google.com`se evidencia lo siguiente: 

![image](https://user-images.githubusercontent.com/101367533/189464542-0301fd69-eb7d-4da8-9aff-3010d9cae37b.png)

Que camino tomó desde salir de nuestro Gateway (IP 192.168.0.1) hasta llegar al host de www.google.com, con cada salto intermedio (nuevo nodo) con su IP y tiempo de respuesta promedio. 


# Netstat

Windows define este comando de la siguiente manera. "Muestra las conexiones TCP activas, los puertos en los que escucha el equipo, las estadísticas de Ethernet, la tabla de enrutamiento IP, las estadísticas IPv4 (para los protocolos IP, ICMP, TCP y UDP) y las estadísticas de IPv6 (para los protocolos IPv6, ICMPv6, TCP sobre IPv6 y UDP sobre IPv6). Este comando, que se usa sin parámetros, muestra las conexiones TCP activas." [4]. En simples palabras, este comando nos muestra las conexiones activas con otros dispositivos y/o servicios con el nuestro, nos dice a través de que puerto se están conectando estos a nuestro dispositivo, además de la dirección física o lógica de estos servicios o dispositivos. Este comando es útil para descubrir conexiones no autorizadas o maliciosas. Al usarlo sin ningún parametro se ve así: 
![image](https://user-images.githubusercontent.com/101367533/189464777-9474a219-5a43-452d-8b49-033a20564036.png)






