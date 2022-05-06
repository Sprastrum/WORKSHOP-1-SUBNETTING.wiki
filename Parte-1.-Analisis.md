# 1.1 Topología

En esta sección se analizara la topología de red dada por la empresa, primero dando un resumen general, sin detallar protocolos, medios de comunicación, interfaces, etc. Y segundo, un análisis por todas las partes de la topología, siendo lo más detallada posible.

## 1.1.1 General

Podemos apreciar en general que se divide en cinco (5) partes importantes LAN Bógota, LAN España, Servidores APPs, Usuarios y WAN. Los usuario consisten en PC, estos se conectan con sus equipos a las redes de área local (tanto como la LAN Bógota y LAN España cuentan con usuarios conectados), mientras que estas y los servidores a su vez están conectadas por la WAN. La topología de red es una combinación de árbol en la parte de las LANs y los usuarios, mientras que la WAN es más como una malla.

## 1.1.2 Usuarios

Los sección de usuarios se componen exclusivamente de equipos PCs o nodos terminales, conectadas a los switches de los LANs mediante cables de cobre.

## 1.1.3 LAN Bógota

Esta es la primera red de área local que analizaremos. Esta se compone de tres (3) switches (SW1, SW2 y SW3) (Estos son parte de los nodos intermedios) conectados entre si con cables de cobre, los switches SW2 y SW3 se utilizan para conectar los equipos, el ultimo, el SW1 es para conectar los switches de equipo al router R1_BOG. También, la red utilizan los protocolos de DHCP para la asignación dinámica de IPs a los dispositivos conectados a ella y NAT para el envió de datos a la WAN, con la default gateway 172.46.0.0/16, la mascara de subred 255.255.0.0 y tienen tres (3) VLANs:

* VLAN 50 - Usuarios Ingeniería.
* VLAN 100 - Usuarios Tecnología.
* VLAN 60 - Usuarios Gestión.

Divididas en las subredes:

* 172.46.0.0 - 172.46.3.255.
* 172.46.4.0 - 172.46.7.255.
* 172.46.8.0 - 172.46.11.255.

Respectivamente.

## 1.1.4 LAN ESPAÑA

La segunda red de área local que se analizara. Las interfaces de red que tiene esta LAN son: dos (2) switches (SW4 y SW5) y un multilayer switch (MLSW) (Estos son parte de los nodos intermedios) conectados entre si con cables de cobre, en este caso el SW4 y SW5 son utilizados para la entrada a la red de los usuarios, además de que se conectan al MSLW. En adición, los protocolos que usa son el DHCP para las IPs dinámicas, el NAT para el envió de datos a otras redes, la default gateway de la LAN España es 10.106.0.0/16, mascara de subred 255.255.0.0 y con tres (3) VLANs:

* VLAN 25 - Usuarios Tesorería.
* VLAN 75 - Usuarios Vicepresidencia.
* VLAN 125 - Usuarios Gestión.

Divididas en las subredes:

* 10.106.0.0 - 10.106.1.255.
* 10.106.2.0 - 10.106.3.255.
* 10.106.4.0 - 10.106.5.255.

Respectivamente.

## 1.1.5 WAN

La única red de área amplía, esta se compone de seis (6) routers (R1_BOG, ISP_BOG, FL, NET, ISP_Esp y R2_Esp) (Estos son nodos intermedios), conectados entre si con cables coaxiales, en esta topología se conecta de modo en malla, siendo las conexiones entre R y ISP con sus respectivo lugar, a su vez los dos (2) ISP están enlazados a FL, NET y a los servidores, también estos FL y NET tienen una conexión entre ellos. Los protocolos usados en la WAN es el RIP para el enrutamiento de mensajes. Algunas otras características son su IP que es 191.90.216.0/24 y su mascara de su red 255.255.255.0.

## 1.1.6 Servidores

La ultima sección de la topología, estos solo se componen de dos servidores HTTP_Server_BOG y HTTP_Server_Esp conectados por cable de cobre a los routers del WAN ISP_BOG y ISP_Esp respectivamente.