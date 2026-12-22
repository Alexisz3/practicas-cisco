# Práctica 3 · Configuración básica de un router Cisco

**Laboratorio 1.7.3 en Packet Tracer** · Router ISR4331, switch 2960 y dos PC.

El objetivo fue comunicar dos redes mediante IPv4 e IPv6 y administrar R1 por SSH a través de Loopback0.

## 1. Cableado y direcciones

| Origen | Destino | Cable |
|---|---|---|
| PC-A Fa0 | Switch1 Fa0/6 | Directo |
| Switch1 Fa0/5 | R1 G0/0/1 | Directo |
| R1 G0/0/0 | PC-B Fa0 | Cruzado |

En **Desktop → IP Configuration** se configuraron las dos PC con máscara IPv4 `255.255.255.0`, prefijo IPv6 `/64` y puerta de enlace IPv6 `fe80::1`.

| Equipo | IPv4 | Puerta IPv4 | IPv6 inicial |
|---|---|---|---|
| PC-A | 192.168.1.10 | 192.168.1.1 | 2001:db8:acad:1::10 |
| PC-B | 192.168.0.10 | 192.168.0.1 | 2001:db8:acad::10 |

## 2. Configuración de R1

Reemplaza cada marcador entre ángulos por una clave distinta de al menos 12 caracteres. Cuando IOS pregunte por el tamaño de la clave RSA, escribe `2048`.

```text
enable
configure terminal
hostname R1
ip domain-name ccna-lab.com
no ip domain-lookup
service password-encryption
security passwords min-length 12
username SSHadmin secret <CLAVE_SSH>
enable secret <CLAVE_PRIVILEGIADA>
crypto key generate rsa
2048
ip ssh version 2
line console 0
 password <CLAVE_CONSOLA>
 exec-timeout 4 0
 login
 exit
line vty 0 15
 password <CLAVE_VTY>
 exec-timeout 4 0
 transport input ssh
 login local
 exit
banner motd #Acceso no autorizado prohibido.#
login block-for 120 attempts 3 within 60
ipv6 unicast-routing
```

Con `login local`, SSH usa la cuenta local. Las sesiones inactivas se cierran tras cuatro minutos. Tres intentos fallidos en 60 segundos activan un bloqueo de 120 segundos.

## 3. Interfaces y guardado

```text
interface GigabitEthernet0/0/0
 description Conexion a PC_B
 ip address 192.168.0.1 255.255.255.0
 ipv6 address 2001:db8:acad::1/64
 ipv6 address fe80::1 link-local
 no shutdown
 exit
interface GigabitEthernet0/0/1
 description Conexion a Switch1
 ip address 192.168.1.1 255.255.255.0
 ipv6 address 2001:db8:acad:1::1/64
 ipv6 address fe80::1 link-local
 no shutdown
 exit
interface Loopback0
 description Administracion remota de R1
 ip address 10.0.0.1 255.255.255.0
 ipv6 address 2001:db8:acad:2::1/64
 ipv6 address fe80::1 link-local
 no shutdown
 exit
end
clock set 19:46:00 21 Dec 2026
show clock
show login
copy running-config startup-config
```

Ajusta la fecha y la hora al repetir la práctica. Pulsa Enter para aceptar el nombre de destino. El mensaje `[OK]` confirma el guardado. Si se reinicia antes, se pierden los cambios pendientes.

## 4. Conectividad y SSH

Desde **PC-A → Desktop → Command Prompt**, ejecuta los comandos de uno en uno. Usa `exit` para cerrar cada sesión SSH antes de iniciar la siguiente.

```text
ping 192.168.0.10
ping 2001:db8:acad::10
ssh -l SSHadmin 10.0.0.1
ssh -l SSHadmin 2001:db8:acad:2::1
```

Los dos pings recibieron **4 de 4 respuestas**. Ambos accesos SSH mostraron el aviso de seguridad y el indicador `R1>`. SSH cifra la sesión. Telnet transmite las credenciales en texto claro.

## 5. Consultas de IOS

Desde PC-B se accedió por SSH a `2001:db8:acad:2::1`. Para las consultas privilegiadas se utilizó la consola de R1 en `R1#`. También se puede entrar con `enable` desde la sesión SSH.

| Comando | Qué permite verificar |
|---|---|
| `show version` | IOS 16.6.4, imagen `isr4300-universalk9.16.06.04.SPA.bin`, NVRAM de 32768 K y flash de 3207167 K |
| `show version \| include register` | Registro `0x2102`, arranque normal con la configuración guardada |
| `show running-config` | Configuración activa en RAM |
| `show startup-config` | Configuración guardada en NVRAM. En este equipo se observaron secretos de tipo 5 y contraseñas de línea de tipo 7 |
| `show startup-config \| section vty` | Grupos VTY 0–4 y 5–15, autenticación local y acceso exclusivo por SSH |
| `show ip route` | Tres rutas C directamente conectadas y tres rutas L locales |
| `show ip interface brief` | Estado y dirección IPv4. Si aparece `administratively down`, revisar `no shutdown` |
| `show ipv6 interface brief` | Direcciones IPv6. El estado `up/up` indica que la interfaz y el protocolo de línea están activos |
| `show interfaces` | Prefijo de cada dirección para detectar una máscara incorrecta |

Las tres redes conectadas fueron `192.168.0.0/24`, `192.168.1.0/24` y `10.0.0.0/24`. G0/0/2 quedó sin utilizar.

## 6. Autoconfiguración IPv6 de PC-B

Tras salir de SSH, se cambió solo IPv6 a **Automatic**. PC-B obtuvo `2001:db8:acad:0:204:9aff:fe91:1d29/64` con puerta de enlace `fe80::1`. La dirección puede variar según la tarjeta de red.

```text
ipconfig /all
ping fe80::1
ping 2001:db8:acad::1
```

Ambos pings recibieron **4 de 4 respuestas, sin pérdidas**. Para repetir la prueba desde PC-A después de este cambio, utiliza la nueva IPv6 de PC-B.
