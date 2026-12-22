# Práctica 2 · Respaldo y restauración de configuraciones

Laboratorio 1.6.8 · Cisco Packet Tracer

**Resultados en Packet Tracer**

- S1 transfirió 1889 bytes a TFTP. Tras devolverle el nombre S1, la restauración de `Switch1-confg.txt` recuperó el indicador `Switch1#`.
- R1 guardó 871 bytes en flash y otros 871 en TFTP. Para verificar cada copia se cambió temporalmente el nombre del router. Ambas restauraciones recuperaron `R1#`.
- Las pruebas se hicieron sobre la configuración activa. El reinicio desde cero y la sección USB se incluyen como procedimiento sin verificar.

## 1. Preparar la red

Conectar con cobre directo PC-A Fa0 a S1 Gi1/0/6 y S1 Gi1/0/5 a R1 G0/0/1. Se utilizó un Catalyst 9200L, un ISR4331 y un Server-PT (Server0 en el diagrama) como PC-A para disponer de TFTP.

| Equipo | Interfaz | IPv4 /24 | Puerta de enlace |
|---|---|---|---|
| R1 | G0/0/1 | 192.168.1.1 | — |
| S1 | VLAN 1 | 192.168.1.11 | 192.168.1.1 |
| PC-A | Fa0 | 192.168.1.3 | 192.168.1.1 |

En PC-A abrir **Desktop → IP Configuration** y usar máscara 255.255.255.0. En **Services → TFTP** seleccionar **On**. TFTP no autentica ni cifra las transferencias. Usarlo solo en el laboratorio aislado.

### Router R1

Reemplazar los marcadores por las claves del laboratorio. Pulsar Enter para aceptar el destino de cada guardado.

```text
enable
configure terminal
hostname R1
no ip domain-lookup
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
exit
interface g0/0/1
 description Enlace a S1
 ip address 192.168.1.1 255.255.255.0
 no shutdown
end
copy running-config startup-config
```

### Switch S1

Los puertos de acceso 5 y 6 permanecen activos. Adaptar los rangos si cambia el modelo.

```text
enable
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
exit
interface range gi1/0/1 - 4
 shutdown
 exit
interface range gi1/0/7 - 24
 shutdown
 exit
interface vlan 1
 ip address 192.168.1.11 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.1.1
end
copy running-config startup-config
```

Desde PC-A comprobar ambos destinos antes de transferir archivos.

```text
ping 192.168.1.11
ping 192.168.1.1
```

## 2. Respaldar S1 y restaurarlo con otro nombre

En S1 revisar las opciones con `copy ?` y `copy flash: ?`. Ejecutar `copy running-config tftp:`, indicar `192.168.1.3` y usar `s1-confg`. Confirmar que aparece en la lista de archivos del servicio TFTP.

Conservar el original. En una copia de texto cambiar `hostname S1` por `hostname Switch1` y excluir las claves criptográficas autogeneradas si existen. Guardar como `Switch1-confg.txt`. Si el servidor simulado no permite editar archivos, generar la segunda copia desde S1:

```text
configure terminal
hostname Switch1
end
copy running-config tftp:
```

Indicar el mismo servidor y el nombre `Switch1-confg.txt`. Antes de restaurar, volver a poner `hostname S1` en modo de configuración y regresar con `end`.

Ejecutar `copy tftp: running-config`, indicar `192.168.1.3`, escribir `Switch1-confg.txt` y aceptar el destino. Verificar que el indicador cambia a `Switch1#` y comprobar `show running-config`. La copia fusiona las configuraciones. Las órdenes que no figuran en el respaldo pueden permanecer activas.

## 3. Restaurar R1 desde TFTP

En R1 ejecutar `copy running-config tftp:`. Indicar `192.168.1.3` y guardar como `r1-confg`. Comprobar que terminó la transferencia y que el archivo está en el servidor.

Solo después de verificar el respaldo, guardar una copia del proyecto y usar `erase startup-config` y `reload` en el router simulado. Si pregunta si se deben guardar cambios, responder **no**. Rechazar el asistente inicial y recuperar la conectividad mínima.

```text
enable
configure terminal
interface g0/0/1
 ip address 192.168.1.1 255.255.255.0
 no shutdown
end
ping 192.168.1.3
copy tftp: running-config
```

Indicar `192.168.1.3`, origen `r1-confg` y aceptar el destino. Verificar el nombre R1, las líneas y las interfaces con `show running-config` y `show ip interface brief`. Guardar con `copy running-config startup-config`.

## 4. Respaldo local en flash

La configuración de arranque se guarda en **NVRAM**. Verificar que haya al menos 1 MiB libre en flash.

```text
show file systems
dir flash:
copy running-config flash:
```

Usar el nombre `R1-running-config-backup`. Verificarlo con `dir flash:` y, si está disponible, `more flash:R1-running-config-backup`. Respetar mayúsculas y minúsculas.

Con la copia verificada, repetir el reinicio limpio del apartado anterior. Desde el modo privilegiado restaurar sin depender de la red.

```text
copy flash: running-config
```

Cuando IOS pida el origen, escribir `R1-running-config-backup`. Aceptar el destino con Enter y comprobar la interfaz.

```text
show ip interface brief
```

Si G0/0/1 conserva la IP pero aparece administrativamente apagada, habilitarla y guardar.

```text
configure terminal
interface g0/0/1
 no shutdown
end
ping 192.168.1.3
copy running-config startup-config
```

## 5. USB opcional y preguntas de reflexión

Comprobar con `show file systems` si existe `usb0:`. Si el modelo lo admite, respaldar con `copy running-config usb0:` y verificar con `dir usb0:`. En la copia de texto incluir `no shutdown` bajo G0/0/1 antes de restaurar con `copy usb0:R1-running-config-backup.txt running-config`.

| Operación | Comando |
|---|---|
| Copiar de flash a USB | `copy flash:R1-running-config-backup usb0:` |
| Copiar de USB a TFTP | `copy usb0:R1-running-config-backup tftp:` |

En el segundo caso introducir la dirección del servidor cuando IOS la solicite. Para compartir resultados, omitir las credenciales y los archivos de configuración sin depurar.
