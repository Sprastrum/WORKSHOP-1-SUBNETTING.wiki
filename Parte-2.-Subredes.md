# 2.1 Resultados

En esta sección se documentara los resultados obtenidos en el trabajo de dividir las redes de área local (LAN Bógota y LAN España), usando los pasos:

1. Tomar el número de host requeridos y transformarlo en binario, contar el número de bits, este número sera los host que tenemos que dividir la red.
2. Cambiamos la mascara de subred, bloqueando ceros (0) dependiendo del número de bits obtenidos en el paso 1, y con esto sacar el incremento.
3. Con la cantidad de unos (1) podemos sacar la cantidad de subredes.
4. Hacer la división de la red requeridas.

## 2.1.2 LAN Bógota

### Información:

* IP para red empresarial 172.46.0.0/16.
* LAN Bógota (950 Usuarios por cada subred).
* Mascara de subred: 255.255.0.0.

### Paso 1:

Decimal: 950 a Binario: 1110110110.

(10 bits) 2^10 host = 1024 host – 2 host = 1022 (por cada subred).

### Paso 2:

Nueva mascara de subred: 11111111.11111111.11111`1`00.00000000 (255.255.252.0).

Incremento: 4.

128 - 64 - 32 - 16 - 8 - `4` - 2 - 1   
 1 - 1 - 1 - 1 - 1 - `1` - 0 - 0

### Paso 3:

Cantidad de subredes: 2^6 = 64.

### Paso 4: 

172.46.0.0    ------------------   172.46.3.255	VLAN 50 Ingenieria.

172.46.4.0    ------------------   172.46.7.255	VLAN 100 Tecnología.

172.46.8.0    ------------------   172.46.11.255 VLAN 60 Gestión.


## LAN España

### Información:

* IP para red empresarial 10.106.0.0/16.
* LAN_ESPAÑA (450 usuarios por cada subred).
* Mascara de subred: 255.255.0.0.

### Paso 1:

Decimal: 450 a Binario: 111000010.

(9 bits) 2^9 = 512 – 2 hosts = 510 (por cada subred).

### Paso 2:

Nueva mascara de subred: 11111111.11111111.111111`1`0.00000000 (255.255.254.0).

Incremento: 2

128 - 64 - 32 - 16 - 8 - 4 - `2` - 1   
1 - 1  -  1  -   1  - 1 - 1 - `1` - 0

### Paso 3:

Cantidad de subredes: 2^7 = 128.

### Paso 4:

10.106.0.0    ------------------   10.106.1.255	VLAN 25 Ingenieria.

10.106.2.0    ------------------   10.106.3.255	VLAN 75 Ingenieria.

10.106.4.0    ------------------   10.106.5.255	VLAN 125 Ingenieria.

## WAN

### Información:

* IP para red empresarial: 192.90.216.0/24.
* Mascara de subred: 255.255.255.0.

![image](https://user-images.githubusercontent.com/78430563/167049036-7b8c1ae0-3722-46a1-80c1-c320edea2241.png)

### Paso 1:

* Decimal: 7 a Binario: 111.

(3 bits) 2^3 = 8 – 2 hosts = 6 (por cada subred).

* Como son 7 hosts los que se necesitan (nos falta 1 host para WAN) agregamos un bit.

(4 bits) 2^4 = 16 – 2 hosts = 14 (por cada subred).

### Paso 2:

Nueva mascara de subred: 11111111.11111111.11111111.111`1`0000 (255.255.255.240).

Incremento: 16.

128 - 64 - 32 - `16` - 8 - 4 - 2 - 1   
1 - 1 - 1 - `1` - 0 - 0 - 0 - 0

### Paso 3:

Cantidad de subredes: 2^4 = 16.

### Paso 4:

192.90.216.0   ------------------    192.90.216.15	WAN.