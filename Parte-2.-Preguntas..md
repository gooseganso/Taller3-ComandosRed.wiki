# A: Un administrador de red digita el comando de red mostrado en la Figura 1. ¿Qué significa la dirección de red que se encuentra entre los corchetes?


![image](https://user-images.githubusercontent.com/101367533/189465586-1c0a0c86-88d1-4907-b11d-2880c96e2f64.png)

Respuesta: Es una dirección de destino o host con el que se quiere verificar conectividad, además podemos ver como el DNS resolvió a esa IP desde el nombre de dominio "www.google.com.co".

# B: Un administrador de red digita el comando de red mostrado en la Figura 2. ¿Qué quiere decir tiempo de espera agotado para esta solicitud?

![image](https://user-images.githubusercontent.com/101367533/189465683-f3db17b1-3cf0-488c-954b-d37a9dd23669.png)

Respuesta: Quiere decir que fue imposible conectar con el host y que por ende todos los paquetes enviados fueron perdidos. 

# C: Un administrador de red digita el comando de red mostrado en la Figura 3. Explique el significado de: (1) bytes=32, (2) tiempo=7ms, y (3) TTL=64

![image](https://user-images.githubusercontent.com/101367533/189465758-18251b6d-ed9e-4af3-b0ac-c39a746a2be9.png)


Respuesta: Son los parámetros de respuesta de la solicitud ICMP eco:
1. Tamaño del mensaje enviado: 32 bytes.

2. tiempo de respuesta que tomo el paquete en salir del destino, llegar al origen y volver al destino en milisegundos.

3. Es el tiempo de vida del paquete o Time To Live, que nos dice cuantos segundos deben pasar antes de que el paquete se vuelva inválido y se borre del router

# D: Un administrador de red digita el comando de red mostrado en la Figura 4. ¿Qué direcciones IP y físicas se muestran en la figura? ¿Qué significa direccionamiento dinámico?

![image](https://user-images.githubusercontent.com/101367533/189465902-32eb52f5-4c55-486e-9d93-231b55a0c8b3.png)

Respuesta: 
* Direcciones IP: 192.168.1.213 (192.168.1.1 a 192.168.1.229) son las asignadas a los dispositivos conectados a la red, los últimos 3 dígitos cambian, ya que determinan el dispositivo. Las direcciones físicas: Interfaz 0x2 (00-0c-f1-86-5e-b9 00-80-ad-04-4e-29) esta dirección nunca cambiará, siempre será la misma, ya que son asociadas a las tarjetas de red.
* Direccionamiento Dinámico: Se nos ofrece una IP que puede cambiar con el tiempo a razón de dar mejor uso a las escasas IP y que haya un acceso más eficiente a la red.

# E: Un administrador de red digita el comando de red mostrado en la Figura 5. Explique los términos Destino de red, Máscara de red, Puerta de acceso, Interfaz, Métrica

![image](https://user-images.githubusercontent.com/101367533/189466008-ea3f16a0-5e83-4389-a7e2-ae2f054412b4.png)

Respuesta: 
* Destino de Red: Representa un rango de direcciones Host y algunas veces de rango de direcciones de red y también Host
* Mascara de red: Es una dirección de 4 octetos de bits que sirve para ámbito de una red de ordenadores, su función principal es indicar la subred en la cual se encuentra una IP.
* Puerta de Acceso: Es el dispositivo que actúa de puente entre aparatos y dispositivos el cual logra una conexión entre estos que permita compartir recursos. 
* Interfaz: Sirve para nombrar ya sea una conexión funcional entre dos sistemas ya sea programas, dispositivos o componentes de cualquier tipo.
* Métrica: Es un valor que se asigna a una ruta IP para una interfaz de red en particular que identifica el costo de usar esa ruta de red.

# F: Un administrador de red digita el comando de red mostrado en la Figura 6. ¿Para qué sirve esa información? ¿Realiza la misma función de netstat –p TCP?

![image](https://user-images.githubusercontent.com/101367533/189466087-09feaf80-3770-4dc4-add5-899569875e89.png)

Respuesta: La información que se muestra mostrada por netstat sirve para monitorizar las conexiones dentro de la red pudiendo detectar problemas o trafico sospechoso. El comando netstat -p TCP hace lo mismo, pero con la diferencia que solo va a mostrar específicamente las conexiones de protocolo TCP.

# G: Un administrador de red digita el comando de red mostrado en la Figura 7. ¿Qué significa Traza? ¿Qué indica el número de saltos? ¿Qué significa el <1 ms en cada salto? ¿Para qué se realiza una traza? ¿En qué momento es útil utilizar el comando Tracert?

![image](https://user-images.githubusercontent.com/101367533/189466182-68be5de6-28d7-4f23-b736-3fe5a47a599c.png)

Respuesta: Traza es protocolo que sirve para enviar y recibir de vuelta mensajes de estado con cierta información útil para diagnosticar una red. A su vez, el número de saltos índica cuantos nuevos host o nodos intermedios se debieron visitar para llegar al nodo final. El <1ms Significa la latencia de la solicitud en cada host. Una traza se realiza para conocer la ruta desde nuestro Gateway hasta un host específico. Una traza es útil cuando no podemos acceder a un recurso en la nube en específico, pero conocemos de antemano que nuestro internet no está fallando ni el recurso está caído, así podemos identificar donde se pierde la traza.