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


# Netstat:

Windows define este comando de la siguiente manera. "Muestra las conexiones TCP activas, los puertos en los que escucha el equipo, las estadísticas de Ethernet, la tabla de enrutamiento IP, las estadísticas IPv4 (para los protocolos IP, ICMP, TCP y UDP) y las estadísticas de IPv6 (para los protocolos IPv6, ICMPv6, TCP sobre IPv6 y UDP sobre IPv6). Este comando, que se usa sin parámetros, muestra las conexiones TCP activas." [4]. En simples palabras, este comando nos muestra las conexiones activas con otros dispositivos y/o servicios con el nuestro, nos dice a través de que puerto se están conectando estos a nuestro dispositivo, además de la dirección física o lógica de estos servicios o dispositivos. Este comando es útil para descubrir conexiones no autorizadas o maliciosas. Al usarlo sin ningún parametro se ve así: 

![image](https://user-images.githubusercontent.com/101367533/189464777-9474a219-5a43-452d-8b49-033a20564036.png)

Como se evidencia nuevamente, el comando tiene una gran cantidad de parámetros que podemos usar para personalizar la solicitud ICMP, todos los argumentos juntos se verían así: `netstat [-a] [-b] [-e] [-n] [-o] [-p <Protocol>] [-r] [-s] [<interval>]`

Un comando muy interesante es `netstat -s -p tcp`: Muestra las conexiones del protocolo especificado, en este caso TCP. Organizadas de tal manera que cada uno tenga su espacio.

![image](https://user-images.githubusercontent.com/101367533/189464857-5c458ac3-c088-40bb-9413-cc2e0a97dd1f.png)

Y otro sería `netstat -e -s`: Nos muestra estadísticas del ethernet, entre estos los bytes y paquetes enviados y recibidos, además de todos los protocolos activos. 

![image](https://user-images.githubusercontent.com/101367533/189464901-a416ea1d-6e7a-422b-933f-3e6dc24799cb.png)


# PathPing: 
Nos permite conocer información sobre la latencia (ping) de la red. Windows la define como: "Proporciona información sobre la latencia de red y la pérdida de red en saltos intermedios entre un origen y un destino. Este comando envía varios mensajes de solicitud de eco a cada enrutador entre un origen y un destino durante un período de tiempo y, a continuación, calcula los resultados en función de los paquetes devueltos de cada enrutador. Dado que este comando muestra el grado de pérdida de paquetes en cualquier enrutador o vínculo determinado, puede determinar qué enrutadores o subredes podrían tener problemas de red. Este comando, que se usa sin parámetros, muestra ayuda." [5], Al usarlo de manera simple con el DNS publico de Google de la siguiente manera pathping 8.8.8.8`, es resultado es el siguiente: 

![image](https://user-images.githubusercontent.com/101367533/189465064-a5b78e39-d43c-40b7-a3d1-60835815b8f4.png)

Nos muestra la ruta que siguió la solicitud, con sus ip, paquetes enviados y recibidos, porcentaje de perdida de paquetes y el tiempo de respuesta promedio de la solicitud en cada salto.


# Telnet: 
Nos permite acceder de manera remota a dispositivos, esto a tráves del protocolo TCP/IP. Windows lo define como: "Se comunica con un equipo que ejecuta el servicio de servidor telnet. Al ejecutar este comando sin parámetros, puede escribir el contexto telnet, como se indica en el símbolo del sistema telnet (Microsoft telnet>). Desde el símbolo del sistema telnet, puede usar comandos telnet para administrar el equipo que ejecuta el cliente telnet." [6]. Este solo se aplica a las versiones "Server" de Windows.

# Net:
El comando de NET es utilizado configurar y administrar cualquier tipo de red. Al usarla solo nos mostrará unos sub apartados que podremos elegir con cada subcomando especializado.

![image](https://user-images.githubusercontent.com/101367533/189465209-963b6203-8850-4dab-9959-ba5a6305f67b.png)


# Route:

El comando Routte permite realizar entradas manuales en las tablas de enrutamiento de la red. El comando de ruta distingue entre rutas a hosts y rutas a redes al interpretar la dirección de red de la variable Destino, que se puede especificar por nombre simbólico o dirección numérica. [7]


![image](https://user-images.githubusercontent.com/101367533/189465290-47cc345f-2f53-4422-9c05-b111581af6b7.png)

# Arp:

Como sabemos de antemano, es un protocolo usado de resolución de direcciones muy usado en comunicaciones, con este comando podemos ver y modificar las entradas del mismo en del dispositivo, Windows lo define como: "Muestra y modifica las entradas en la caché del Protocolo de resolución de direcciones (ARP). La caché ARP contiene una o varias tablas que se usan para almacenar direcciones IP y sus direcciones físicas Ethernet o Token Ring resueltas. Hay una tabla independiente para cada adaptador de red Ethernet o Token Ring instalado en el equipo. Usado sin parámetros, arp muestra información de ayuda." [8].

![image](https://user-images.githubusercontent.com/101367533/189465368-ce296a90-7206-43be-aeb0-436a6a90a1e8.png)

# Nbtstat:
Es una herramienta de diagnóstico de NetBios sobre TCP/IP, está diseñada para ayudar en la resolución de problemas de nombres de NetBios. Windows la define como: "Muestra las estadísticas del protocolo NetBIOS sobre TCP/IP (NetBT), las tablas de nombres NetBIOS para el equipo local y los equipos remotos, y la memoria caché de nombres NetBIOS. Este comando también permite actualizar la caché de nombres NetBIOS y los nombres registrados con Windows Internet Name Service (WINS). Este comando, que se usa sin parámetros, muestra información de ayuda.

Este comando solo está disponible si el protocolo de Internet (TCP/IP) está instalado como un componente en las propiedades de un adaptador de red en Conexiones de red." [9].

![image](https://user-images.githubusercontent.com/101367533/189465424-94b36430-fea8-4c63-9693-fb5b9c555ca8.png)

# Netsh:
Es una utilidad de scripting para modificar la configuración de un dispositivo remoto o local en caliente, Windows la define como: "La utilidad de scripting de línea de comandos de Shell de red que le permite, ya sea local o remotamente, mostrar o modificar la configuración de red de un equipo que se está ejecutando actualmente. Puede iniciar esta utilidad en el símbolo del sistema o en Windows PowerShell." [10]

![image](https://user-images.githubusercontent.com/101367533/189465474-88e0e65f-6fd1-476b-86c7-0ce3e12ef2a7.png)

# Getmac:

Es un comando usado para obtener las direcciones físicas (MAC) de nuestras tarjetas de red. Windows la define como "Devuelve la dirección de control de acceso multimedia (MAC) y la lista de protocolos de red asociados a cada dirección para todas las tarjetas de red de cada equipo, ya sea localmente o a través de una red. Este comando es especialmente útil cuando desea escribir la dirección MAC en un analizador de red o cuando necesita saber qué protocolos están actualmente en uso en cada adaptador de red de un equipo." [11].

![image](https://user-images.githubusercontent.com/101367533/189465520-66733e69-de3a-4eb3-abe8-1f7fb9a011b6.png)


