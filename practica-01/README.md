# Práctica 1 · Configuración básica de un switch

Laboratorio 1.2.11 · Cisco Packet Tracer · Catalyst C9200L-24T-4G-E

## 1. Conexión inicial

Conectar RS-232 de PC-A a Console de S1. La consola permite configurar el equipo antes de asignar una IP de administración y habilitar acceso remoto. Después, conectar Fa0 de PC-A a Gi1/0/6 de S1 con cobre directo.

| Equipo | IPv4 /24 | IPv6 /64 | Enlace local |
|---|---|---|---|
| S1, VLAN 1 | 192.168.1.2 | 2001:db8:acad:1::2 | fe80::2 |
| PC-A | 192.168.1.10 | 2001:db8:acad:1::10 | Automático |

En PC-A usar **Desktop → IP Configuration**. No se necesita puerta de enlace para comunicarse dentro de la misma subred.

## 2. Comprobar el estado inicial


```text
enable
show running-config
show startup-config
show interfaces vlan 1
show version
show interfaces gi1/0/6
show vlan brief
dir flash:
```

En el arranque se identificó IOS XE 17.12.5 con la imagen `cat9k_lite_iosxe.17.12.05.SPA.bin`. La MAC base y la de VLAN 1 fueron `0002.16d7.1d76`. El switch no tenía configuración guardada en NVRAM. VLAN 1 estaba sin IP y administrativamente apagada.

## 3. Configurar y guardar

Desde el modo privilegiado, sustituir los marcadores por las claves del laboratorio.

```text
configure terminal
hostname S1
no ip domain lookup
service password-encryption
enable secret <CLAVE_ENABLE>
banner motd #Acceso no autorizado prohibido.#
line console 0
password <CLAVE_LINEA>
login
logging synchronous
exit
line vty 0 15
password <CLAVE_LINEA>
login
transport input telnet
exit
interface vlan 1
description Gestion de S1
ip address 192.168.1.2 255.255.255.0
ipv6 address 2001:db8:acad:1::2/64
ipv6 address fe80::2 link-local
no shutdown
exit
ip default-gateway 192.168.1.1
end
write memory
```

La orden `login` exige la clave de línea. Se configuraron las VTY 0 a 15. Telnet se usa solo en esta simulación. SSH protege las credenciales en tránsito, mientras que `service password-encryption` solo oculta las claves de línea en la configuración.

## 4. Resultados observados en S1

| Comprobación | Resultado |
|---|---|
| Puertos de datos | 0 FastEthernet, 24 GigabitEthernet de acceso y 4 GigabitEthernet de enlace ascendente |
| VLAN 1 | Nombre default, activa, VLAN Ethernet predeterminada. Incluye Gi1/0/1–24 y Gi1/1/1–4 |
| Gi1/0/6 | up/up, 100 Mb/s, dúplex completo, MAC 0050.0fba.c806 |
| Interfaz virtual | Ancho de banda indicado de 100000 Kbit/s. El protocolo subió tras activar la interfaz y conectar un puerto de la VLAN |
| PC-A | MAC 0002.171a.6ed6 |
| Guardado | IOS confirmó [OK] |
| Tabla tras limpiar las entradas dinámicas | 22 estáticas y 0 dinámicas |

## 5. Pruebas desde PC-A y aprendizaje MAC

En **Desktop → Command Prompt** comprobar primero la propia tarjeta y después la interfaz de administración.

```text
ipconfig /all
ping 192.168.1.10
ping 2001:db8:acad:1::10
ping 192.168.1.2
ping 2001:db8:acad:1::2
telnet 192.168.1.2
```

Introducir la clave de línea. En la sesión remota ejecutar `enable`, introducir la clave privilegiada, guardar con `copy running-config startup-config` y salir con `exit`.

Desde la consola de S1 ejecutar las dos primeras órdenes, repetir el ping de PC-A a S1 y consultar de nuevo la tabla.

```text
clear mac address-table dynamic
show mac address-table
show mac address-table
show mac address-table ?
show mac address-table dynamic
show mac address-table static
```

El switch aprende la MAC de origen de las tramas que recibe. Se espera encontrar la MAC de PC-A asociada a Gi1/0/6 en VLAN 1. Las entradas estáticas se conservan al borrar las dinámicas.

La PDU simple ICMP de PC-A a S1 dio **Successful**.

El ping IPv6 a `2001:db8:acad:1::2` recibió 4 de 4 respuestas. Telnet abrió la conexión con `192.168.1.2` y solicitó la contraseña. El tiempo de espera expiró antes de confirmar el acceso. Quedan por comprobar el inicio de sesión, el recuento MAC después del tráfico y las opciones de ayuda.
