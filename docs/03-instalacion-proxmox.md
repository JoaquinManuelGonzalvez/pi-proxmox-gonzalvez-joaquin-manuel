# 03-instalacion-proxmox

## Objetivo

Instalar Proxmox VE de forma virtualizada dentro de una máquina virtual de VirtualBox, comprobando que la virtualización anidada está disponible para el hipervisor.

## Procedimiento

| Paso | Acción |
|---|---|
| 1 | Abrir VirtualBox y registrar su versión: 7.1.2 |
| 2 | Crear la VM Linux de 64 bits pve-gonzalvez (3 CPU, 8 GB de RAM, disco VDI de 80 GB) |
| 3 | Reservar recursos para el sistema anfitrión |
| 4 | Configurar los adaptadores de red: NAT y solo-anfitrión |
| 5 | Con la VM apagada, habilitar la virtualización anidada y comprobar que funciona |
| 6 | Montar la ISO autorizada e instalar Proxmox VE dentro del VDI |
| 7 | Tras la instalación, entrar por la consola de la VM y editar /etc/network/interfaces para añadir, después del bloque de vmbr0, el bridge vmbr1 (tarjeta solo-anfitrión) con la IP 192.168.56.10/24 |

### Características de la máquina virtual

| Apartado | Valor |
|---|---|
| Nombre | pve-gonzalvez |
| Sistema operativo | Debian (64-bit) |
| Memoria base | 8192 MB |
| Procesadores | 3 |
| Orden de arranque | Disquete, Óptica, Disco duro |
| Aceleración | Paginación anidada, VT-x/AMD-V anidado, PAE/NX, paravirtualización KVM |
| Memoria de vídeo | 7 MB (controlador VMSVGA) |
| Almacenamiento | Controlador IDE, disco Proxmox_1.vdi (Normal, 80 GB), unidad óptica vacía |
| Audio | Controlador de anfitrión predeterminado, ICH AC97 |
| Red | Adaptador 1: PCnet-FAST III (NAT) |
| | Adaptador 2: PCnet-FAST III (solo-anfitrión, «VirtualBox Host-Only Ethernet Adapter») |
| USB | Controlador OHCI, EHCI (sin filtros) |
| Carpetas compartidas | Ninguna |
| Escritorio remoto / Grabación | Inhabilitados |

## Comandos usados

```bash
nano /etc/network/interfaces

ls /dev/kvm
egrep -c '(vmx|svm)' /proc/cpuinfo

hostnamectl,
ip -br addr,
pveversion,
df -h
```

## Evidencias

### Panel de Proxmox
![Panel de Proxmox](../evidencias/capturas-o-salidas/s03-panel-proxmox.PNG)

### Red
![Red de Proxmox](../evidencias/capturas-o-salidas/s03-red-proxmox.PNG)

### Almacenamiento
![Almacenamiento de Proxmox](../evidencias/capturas-o-salidas/s03-almacenamiento-proxmox.PNG)

### Salida de comandos
![Salida de comandos](../evidencias/capturas-o-salidas/s03-salida-comandos-proxmox.png)

## Conclusion

Se instaló Proxmox VE dentro de una VM de VirtualBox con 3 CPU, 8 GB de RAM y un disco de 80 GB, usando un adaptador NAT y otro solo-anfitrión. La práctica permitió comprender los requisitos de la virtualización anidada y cómo preparar el entorno para un hipervisor virtualizado.


# Fase 4. Configuración base del nodo

Comprobaciones realizadas desde la consola del nodo 'pve-gonzalvez' y desde el panel web, antes de crear las máquinas.

### Almacenamiento

Se revisó 'Datacenter -> Storage' y se contrastó con la consola:

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
findmnt /
pvesm status
df -h
```

![Revisión Almacenamiento](../evidencias/capturas-o-salidas/s03-revision-almacenamiento.png)

| Almacenamiento | Backend | Ruta o pool real | Disco que lo sostiene | Contenido habilitado | Espacio disponible |
|---|---|---|---|---|---|
| local | Directorio | '/var/lib/vz', dentro del sistema de archivos raíz '/dev/mapper/pve-root' (ext4, 29.9 GB) | Disco VIrtual '/dev/sda' (80 GB, 'Proxmox_1.vdi'), partición sda3 (LVM), volumen lógico 'pve-root' | ISO, plantillas de contenedor y copias (según su configuración) | 23,6 GiB libres de 29,3 GiB (14,16 % usado)
| loval-lvm | LVM-thin |Grupo pve, thin pool pve-data (29,9 GB) | Disco virtual '/dev/sda', partición sda3 (LVM) | Discos de VM y volumenes de contenedor | 29,9 GiB libres de 29,9 GiB (0% usado) |
| backups | Directorio | '/mnt/backups', en el mismo sistema de archivos raíz que local | Disco virtual '/dev/sda' (pve-root) | Destino de los Backups | 23,6 GiB libres de 29,3 GiB (14,16 % usado) |

Para las copias se preparó un directorio propio y se añadió como almacenamiento.

```bash
mkdir -p /mnt/backups
pvesm add dir backups --path /mnt/backups --content backup
pvesm status
```

Comprobación: el almacenamiento 'backups' aparece como 'active'

![Creación Backups](../evidencias/capturas-o-salidas/s03-creacion-backups.png)

**Espacio del anfitrión**: el disco virtual de proxmox es de 80 GB y puede crecer hasta ese tamaño. El espacio libre en la unidad del anfitrión donde está el VDI es de 146,5 GB.

**Riesgo**: las copias se guardan en el mismo disco que el laboratorio, por lo que un fallo de ese disco afectaría tanto a las máquinas como a sus copias.

### Instalación de segundo disco virtual

Se añadió un segundo disco al nodo para separar el almacenamiento de las copias del disco del sistema.

| Paso | Acción | Resultado |
|---|---|---|
| 1 | 'lsblk' inicial y apagado ordenado de la VM | ![lsblk inicial](../evidencias/capturas-o-salidas/s03-lsblk-inicial.png) |
| 2 | Creación del VDI 'pve-datos.vdi' (20 GiB) en VirtualBox | ![Creación del segundo disco](../evidencias/capturas-o-salidas/s03-creacion-disco.png) |
| 3 | 'lsblk' tras arrancar: disco nuevo identificado como 'sdb' | ![Comprobación de lsblk](../evidencias/capturas-o-salidas/s03-lsblk-comprobacion.png) |
| 4 | Creación del Directory 'copias-disco' (ext4) en *Nodo > Disks* | ![Creación del directorio](../evidencias/capturas-o-salidas/s03-creacion-directorio.png) |
| 5 | Contenido *backup*, limitado al nodo y sin *Shared* | ![Edición del directorio](../evidencias/capturas-o-salidas/s03-edicion-directorio.png) |
| 6 | 'lsblk -f', 'findmnt', 'df -h', 'pvesm status' | ![Comprobación del montaje](../evidencias/capturas-o-salidas/s03-comprobacion-montaje.png) |
| 7 | Reinicio del nodo y repetición de comprobaciones | ![Segunda comprobación del montaje](../evidencias/capturas-o-salidas/s03-comprobacion-montaje.png) |

![Configuración de VirtualBox con dos discos](../evidencias/capturas-o-salidas/s03-segundo-disco-virtualbox.png)

**Limitación**: los dos VDI están en el mismo disco físico del anfitrión, por lo que siguen dependiendo de él. El ejercicio separa el almacenamiento dentro del nodo, pero no protege frente a la pérdida del ordenador anfitrión.

### Interfaces y red

```bash
ip -b addr
ip route
ip -br link
```

![Interfaces](../evidencias/capturas-o-salidas/s03-interfaces.png)

|Interfaz / bridge | Adaptador de VirtualBox | Dirección | Función |
|---|---|---|---|
| nic0 / vmbr0 | Adaptador 1 (NAT) | 10.0.2.30/24, gateway 10.0.2.2 | Salida a Internet |
| nic1 / vmbr1 | Adaptador 2 (solo-anfitrion) | 192.168.56.10/24 | Red interna y gestión |

Comprobaciones de conectividad:

```bash
curl -I https://deb.debian.org
apt update
```

![Comprobación Conectividad](../evidencias/capturas-o-salidas/s03-comprobacion-conectividad.png)

Resultado: el nodo resuelve nombres y tiene salida a Internet y 'apt update' funciona.

### Accesos administrativos - crear y probar un acceso limitado

```bash
pveum user list
pveum acl list
ss -tlnp | egrep ':(22|8006)'
pve-firewall status
```

![Comprobación Conectividad](../evidencias/capturas-o-salidas/s03-acceso-administrativo.png)
| Cuenta | Permisos | Usos |
|---|---|---|
| root@pam | Administrador completo del nodo | Administración del nodo por panel y SSH |

Se creó una cuenta de prueba con permisos de solo lectura sobre el nodo para comprobar cómo Proxmox aplica usuarios, roles y ámbitos. Las pruebas se hicieron desde una ventana privada del navegador, manteniendo la sesión administrativa abierta y la consola de VirtualBox disponible por si se perdía el acceso.

| Elemento | Valor |
|---|---|
| Cuenta | 'alumno-lectura@pve' (realm Proxmox VE authentication server) |
| Rol | 'AulaLectura', con solo el privilegio 'Sys.Audit' |
| Ruta del permiso | '/nodes/pve-gonzalvez' |
| Propagar | Desmarcado |

**Procedimiento**

1. Se creó la cuenta en *Datacenter > Permissions > Users*, sin grupos.
2. Se inició sesión con ella sin asignar ningún rol.
3. Se creó el rol 'AulaLectura' en *Datacenter > Permissions > Roles*.
4. Se asignó el rol a la cuenta en la ruta del nodo, sin propagar, y se volvió a iniciar sesión.
5. Se consultaron dos direcciones de la API desde la ventana privada: 'status' (permitida) y 'syslog?limit=1' (denegada).
6. Se retiró la asignación del rol, manteniendo la cuenta, y se repitió la consulta de 'status'.

**Comprobaciones**

| Cuenta y situación | Prueba | Resultado previsto | Resultado obtenido y explicación |
|---|---|---|---|
| 'alumno-lectura@pve', sin ACL | Iniciar sesión | Permitido, sin acceso al estado del nodo | ![Sesión de usuario](../evidencias/capturas-o-salidas/s03-comprobacion-usuario.png) |
| Con 'AulaLectura' en el nodo | Consultar 'status' | Permitido | ![Operación permitida](../evidencias/capturas-o-salidas/s03-operacion-permitida.png) |
| Con 'AulaLectura' en el nodo | Consultar 'syslog' | Denegado, HTTP 403 | ![Operación denegada](../evidencias/capturas-o-salidas/s03-operacion-denegada.png) |
| Tras retirar la asignación | Consultar 'status' | Denegado, HTTP 403 | ![Primera operación ahora denegada](../evidencias/capturas-o-salidas/s03-operacion-denegada-2.png) |

- Puertos en escucha: SSH (22/TCP, servicio sshd, en IPv4 e IPv6) y panel web (8006/TCP, servicio pveproxy), confirmado con 'ss -tlnp'.
- Firewall de Proxmox: desactivado ('pve-firewall status' indica disabled/running), sin reglas configuradas.
- Medidas de aislamiento del laboratorio: separación del tráfico mediante bridges independientes (vmbr0 para la salida externa por NAT y vmbr1 para la red interna solo-anfitrión).

### Reparto de recursos

Recursos de la VM 'pve-gonzalvez' en VirtualBox: 3 CPU, 8192 MB de RAM y 80 GB de disco. Comprobados en el nodo con:

```bash
nproc
free -h
df -h
```

![Comprobación Conectividad](../evidencias/capturas-o-salidas/s03-reparto-recursos.png)

| Elemento | CPU/vCPU | RAM | Disco o almacenamiento | Motivo del reparto |
|---|---|---|---|---|
| Nodo Proxmox | Reserva (3 CPU de la VM, compartidas) | 2 GB (en reposo usa 1,5 GB) | ~38 GB: 30 GB de raíz ('pve-root`, 4,2 GB usados y 24 GB libres) y ~8 GB de swap | Poder administrar el nodo mientras servidor y cliente funcionan |
| srv-aso | 2 vCPU | 2 GB | 15 GB ('local-lvm') | Servicio principal del proyecto |
| cli-linux | 1 vCPU | 1,5 GB | 10 GB ('lovac-lvm') | Máquina de pruebas, con menos carga que el servidor |
Plantillas, ISO, copias y margen | n/a | 2,5 GB de margen | ~ 17 GB de margen en 'local-lvm'; ISO, plantillas y copias van a 'local/backups' (24 GB libres en la raíz) | Plantillas, ISO, copias y espacio libre |

- Recursos de la VM comprobados en el nodo: 'nproc' = 3 CPU, 'free -h' = 7,8 GiB de RAM (1,5 usados y 6,3 disponibles) y disco virtual de 80 GB.
- Total de RAM repartida: 8 GB (los 7,8 Gib que ve el nodo). Total de disco repartido: 80 GB.
- Las vCPU de las máquinas se comparten entre las 3 CPU de la VM.
- Reserva para el anfitrión: el equipo anfitrión (Linux) tiene 8 procesadores y 15 GiB de RAM. La VM usa 3 de los procesadores lógicos del equipo y 8 GB de su RAM, por lo que quedan 5 procesadores y unos 7 Gib de RAM para el sistema anfitrión.

[Volver al indice](../README.md)
