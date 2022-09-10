# Generalidades.
En esta sección se documentará las pruebas hechas de los comandos de red en el cmd de Windows con sus respectivas imágenes, además, de suministrar un análisis de los resultados obtenidos, explicaciones de su uso y por último su funcionamiento.

# IPConfig:

Como se evidencia en la imagen de abajo, el comando `ipconfig /all` enla terminal de windows nos muestra información relevante de nuestra configuración actual de red y NIC, como si el estado de DHCP, servidor DNS de nuestro Gateway, nuestro Gateway, la IP de nuestro dispositivo en la LAN, la mascara de subred; e información relevante de nuestra NIC como su fabricante y dirección MAC [1]

![image](https://user-images.githubusercontent.com/101367533/189463169-fe601c66-e706-417e-8b0a-369e6b237e42.png)

# Ping:

Es un comando útil para probar nuestra interconexión con otras IP y/o dominios. Esto lo hace a través de llamados eco por medio de solicitudes ICMP (Protocolo de mensajes de control de Internet), "Se muestra la recepción de los mensajes de respuesta de eco correspondientes, junto con los tiempos de ida y vuelta. ping es el comando TCP/IP principal que se usa para solucionar problemas de conectividad, facilidad de acceso y resolución de nombres" [2]. En la imagen siguiente se puede ver la sección de ayuda del comando `ping` en la consola de Windows.

![image](https://user-images.githubusercontent.com/101367533/189463424-097b6e61-476b-40f1-8d1e-79b8c10162ff.png)

Como se evidencia, el comando tiene una gran cantidad de parametros que podemos usar para personalizar la solicitud ICMP


