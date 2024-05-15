# Síntesis de la metodología seguida para el montaje, configuración y verificación del funcionamiento de la topología en Cisco Packet Tracer:

# 1. Desarrollo del esquema de direccionamiento IPv6 e IPv4:
Para la intranet de Bogota, Madrid y DMZ e ISP (en este caso representando cada una la conexión entre el router de ISP España y R España, la otra de la misma manera ISP Bogota y R Bogota) se realizó su desarrollo de esquema con su respectivo subneteo. 
Para la última imagen se hace referencia al subneteo para el internet y sus divisiones establecidas
### 1.a Subneteo de la intranet BOG:
Para Bogota se le asignó una Vlan para pc1 y pc3, pc2 y pc4, server e impresora y finalmente uno para native.
![](https://i.ibb.co/f2JbVWg/BOg.png)
![](https://i.ibb.co/S6gwGzV/intranet-bog.png)

### 1.b Subneteo de la intranet MAD:
![](https://i.ibb.co/cF3J4Mp/MAD.png)
![](https://i.ibb.co/WFVgbwR/intranet-mad.png)

### 1.c Subneteo DMZ e ISP BOG:
![](https://i.ibb.co/0nMVfYF/DMZ.png)
![](https://i.ibb.co/r58LTz8/Captura-de-pantalla-2024-04-05-181944.png)

### 1.d Subneteo ISP ESP:
![](https://i.ibb.co/0hsZGv9/ISP-ESP.png)

### 1.e Subneteo routers:
![](https://i.ibb.co/8YT8wGX/routers.png)
![](https://i.ibb.co/SNqJHCr/subneteo-routers.png)

# 2. Montaje de la topología de red en Cisco Packet Tracer y configuración de servicios de red:
![](https://i.ibb.co/Ct1XK8H/topologia.png)
## Configuración de red BOG:
* Para una asignación eficiente, al contener una cantidad de dispositivos limitada, optamos por una asignación estática.
### Switches:
Se aplicaron los modelos establecidos de Router y los Switch 
Para la realización, en los switches de la red de Bogotá Gig0/1 y el Gig0/2 se hace modo Trunk para el traspaso de información, consecuentemente se realiza la creación de cada VLAN creándole su respectivo nombre y después su salida, el paso a seguir es que se le asigna cada VLAN a la salida (ver imagen).

![](https://i.ibb.co/GM28TpT/Switch-BOG.png)

### Router:
El router genera la conexión entre todas las Vlans, es necesario incluir ipv6 unicast-routing, en el Fa0/0 se introduce el comando no shut para encenderlo, y se le introduce config-flag para que se realice el manejo de la configuración de cada ip. 
Ahora se crea cada una de las interfaces, en el caso de Bog es la salida 0.0 la configuración de la Vlan se muestra como int Fa0/0.10, con su dirección ip con su encapsulamiento, y de la misma manera con las demás, finalmente se guarda la configuración.
Con esto listo, se asigna de manera manual la dirección para cada uno, dado que el servidor no se ultilizo para DHCP a este se le puede dar otro uso como la venta, se eligió la forma estática dado que no son muchos los dispositivos que tiene la red y facilita su implementación.

![](https://i.ibb.co/v37BNgX/router-BOG.png)

## Configuración de red MAD:
* Para una asignación eficiente, optamos por usar stateful.
* Con esto conseguimos que, desde el principio, cada dispositivo tiene una IP asignada y conoce la información de su servidor DNS.
### Switches 2960:
Para los dos switches 2960 se aplicó el modo Trunk para el traspaso de toda la información, luego se nombró cada una de las VLANs, y por último se nombra cada switch y la VLAN que posee (ver imagen).

![](https://i.ibb.co/y0WBYX1/switch-mad.png)
### Multilayer Switch 3650:
* El funcionamiento de este switch es bastante similar al de un router, aunque posee de mas funcionalidades.
* Lo primero que se hace es crear un IPv6 unicast-routing, con el fin de que entienda de IPv6, y seguidamente se nombran todas las VLANs y por último se agrega el modo Trunk de la entrada 1 hasta la 3 (ver imagen).

![](https://i.ibb.co/VLfbW89/mls.png)
### Router:
* Lo primero que se hace es crear un IPv6 unicast-routing, con el fin de que entienda de IPv6, consecuentemente encendemos la interfaz que lo conecta al MLS, luego, encapsulamos y creamos una interfaz para cada una de las VLANs (ver imagen).

![](https://i.ibb.co/pfTCR5n/router-mad1.png)

* Para hacerlo stateful, lo primero que se hizo fué crear un DHCP pool para cada una de las VLANs y ponemos en cada una desde que dirección reciben las IPs,de igual manera, a cada una de ellas se les agregó el servidor DHCP (ver imagen).

![](https://i.ibb.co/PYkk1ZF/stateful-MAD.png)

## Configuración DMZ:
Primero se especifica en el router cuál interfaz conecta y su red, en este caso con un 1 al inicio dado que es el Gateway (para comunicación y envío de datos), se pone la interfaz y la dirección de la misma, en el caso del DNS server se apagan sus servicios y solamente se deja encendido el DNS, al crearlo, se agrega el nombre y la dirección del servidor web, se guarda y en configuración de FastEthernet se incluye la dirección Ip de IPv6, y el Gateway. 
Para el servidor Web DNS server ya debe actualizar su dirección con la configuración anteriormente planteada, lo mismo con el Gateway, de la misma manera los servicios se apagan y solamente se deja en encendido en este caso HTTP.

![](https://i.ibb.co/JyVPZkf/DNS.png)
![](https://i.ibb.co/87PTVVz/webserver.png)
# 3. Configuración de filtros de paquetes:
## ¿Qué es una ACL?
* Una ACL (Access Control List) es una lista de reglas que se utiliza para controlar el tráfico de red al permitir o denegar el paso de paquetes de datos basándose en diversos criterios. Estos criterios pueden incluir direcciones IP de origen y destino, puertos TCP/UDP, protocolos de red, entre otros.
* En este caso la VLAN 10 se conecta por http (puerto 80) y las otras VLANs se conectan a través del https (puerto 443).
### Configuración en el router:
![](https://i.ibb.co/gP7NtMF/Router-ACL.png)
![](https://i.ibb.co/d70p91v/conf-acl.png)
* Se crea el Access Control List IPv6 y le asignamos un nombre.
* Bloqueamos las tres VLAN y digitamos la ip del servidor web (destino) para que exclusivamente la VLAN 10 pueda acceder por medio de http.
* ![](https://i.ibb.co/YNbR5Ff/2ACL.png)
* Aquí se agrega manualmente el ACL a cada VLAN y se filtra únicamente el tráfico de los paquetes de entrada, se realiza el mismo proceso para la interfaz de la VLAN 20, 30 y 40.
* ![](https://i.ibb.co/p4YN4BG/3ACL.png)
* Para la VLAN se quiere utilizar únicamente http, por lo tanto, se crea una ACL que bloquee el puerto 443 (https) y se le agrega a la VLAN 10. 
# 4. Configuración de protocolos para comunicación intra e inter VLANs y enrutamiento:
## Configuración inter-VLAN IPv6:
* Crear las VLANS y configurar el enlace trunk.
* Configurar direcciones IPV6 a las subinterfaces de los routers, incluir tanto enlace local como GUA.
* Configurar IPV6 en los PCs de cada LAN.
De esta manera los switches pueden comunicarse dentro de las mismas VLANs y gracias a los routers se pueden comunicar entre VLANs.

# 5. Configuración del servicio de migración:
## Configuración Tunnel ISATAP:
* La interfaz 0/3/0 debe tener una IP IPv6 y una IPv4

Para la realización del mismo este, utilizamos de guía esta imagen.

![](https://i.ibb.co/0cdC6Dd/tunnelisatap.png)

Para la configuración del túnel, hay ciertas modificaciones que se tuvieron que realizar para nuestro proyecto, en la segunda línea de código podemos ver como se utiliza una dirección en el source, nosotros utilizamos la interfaz del router (0/3/0), luego, activamos el modo isatap y creamos una red aparte que sirve como llamado. Para el ruteo también cambia ya que nosotros solo contamos con la conexión en dos routers, es por eso que en la Routing Configuration solo nombramos estos dos.
# Cronograma de reuniones:
![](https://i.ibb.co/PTwLj5y/excel333.png)

# Pregunta Resultados y analisis
## Compare  y expliquelas  tablas  de  enrutamiento IPv4  e  IPv6 de  los  routers  ISP_BOG  e  ISP_ESP.  ¿Qué información relevante arrojan? ¿Qué criterio utilizan para escoger la mejor ruta?

<img width="468" alt="image" src="https://github.com/gianni28/LA-2-Admin-Redes/assets/78186138/df4c50b3-9a4c-44bc-a420-a6705a1a8fc5">

La información es bastante relevante, pues muestra de qué manera encuentran las diferentes redes, mostrando la interfaz conectada, la red por donde pasa y el tiempo que se demora. Las tablas de enrutamiento ipv4 son bastante parecidas pues ambos utilizan el protocolo de enrutamiento EIGRP y este escoge la mejor ruta.

<img width="468" alt="image" src="https://github.com/gianni28/LA-2-Admin-Redes/assets/78186138/4efec2cf-fc25-4dbe-bf4b-c496f94c7c9a">

Para estas tablas de enrutamiento ipv6, la principal diferencia es la cantidad de redes, pues en la de BOG también están enrutadas las de DMZ. Además, se puede ver todas las vlan de cada una de las redes (BOG y MAD), como el túnel realizado para la comunicación entre estos. Ninguno de las dos cuentas con protocolo de enrutamiento, lo cual complica la forma de escoger la mejor ruta.