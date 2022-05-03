# 1.1 Topología

En esta sección se analizara la topología de red dada por la empresa, primero dando un resumen general, sin detallar protocolos, medios de comunicación, interfaces, etc. Y segundo, un análisis por todas las partes de la topología, siendo lo más detallada posible.

## 1.1.1 General

Podemos apreciar en general que se divide en cinco (5) partes importantes LAN Bógota, LAN España, Servidores APPs, Usuarios y WAN. Los usuario consisten en PC, estos se conectan con sus equipos a las redes de área local (tanto como la LAN Bógota y LAN España cuentan con usuarios conectados), mientras que estas y los servidores a su vez están conectadas por la WAN. La topología de red es una combinación de árbol en la parte de las LANs y los usuarios, mientras que la WAN es más como una malla.

## 1.1.2 Usuarios

Los sección de usuarios se componen exclusivamente de equipos PCs o nodos terminales, conectadas a los switches de los LANs mediante cables de cobre.

## 1.1.3 LAN Bógota

Esta es la primera red de área local que analizaremos. Esta se compone de tres (3) switches (SW1, SW2 y SW3) (Estos son parte de los nodos intermedios) conectados entre si con cables de cobre, los switches SW2 y SW3 se utilizan para conectar los equipos, el ultimo, el SW1 es para conectar los switches de equipo al router R1_BOG. También, la red utilizan los protocolos de DHCP para la asignación dinámica de IPs a los dispositivos conectados a ella y NAT para el envió de datos a la WAN, con la default gateway 172.46.0.0/16 y la mascara de subred 255.255.0.0.

## 1.1.4 LAN ESPAÑA

La segunda red de área local que se analizara. Las interfaces de red que tiene esta LAN son: dos (2) switches (SW4 y SW5) y un multilayer switch (MLSW) (Estos son parte de los nodos intermedios) conectados entre si con cables de cobre, en este caso el SW4 y SW5 son utilizados para la entrada a la red de los usuarios, además de que se conectan al MSLW. En adición, los protocolos que usa son el DHCP para las IPs dinámicas, el NAT para el envió de datos a otras redes, la default gateway de la LAN España es 10.106.0.0/16 y mascara de subred 255.255.0.0.

## 1.1.5 WAN

