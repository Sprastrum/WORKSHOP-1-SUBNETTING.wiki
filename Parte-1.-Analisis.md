# 1.1 Topología

En esta sección se analizara la topología de red dada por la empresa, primero dando un resumen general, sin detallar protocolos, medios de comunicación, interfaces, etc. Y segundo, un análisis por todas las partes de la topología, siendo lo más detallada posible.

## 1.1.1 General

Podemos apreciar en general que se divide en cinco (5) partes importantes LAN Bógota, LAN España, Servidores APPs, Usuarios y WAN. Los usuario consisten en PC, estos se conectan con sus equipos a las redes de área local (tanto como la LAN Bógota y LAN España cuentan con usuarios conectados), mientras que estas y los servidores a su vez están conectadas por la WAN.

## 1.1.2 Usuarios

Los sección de usuarios se componen exclusivamente de equipos PCs o nodos terminales, conectadas a los switches de los LANs mediante cables de cobre. Los protocolos de DHCP afecta esta parte, agregándoles IPs dinámicas a cada PC que se conecte a las LANs, siendo 172.46.0.0/16 a LAN Bógota y 10.106.0.0/16 a LAN España