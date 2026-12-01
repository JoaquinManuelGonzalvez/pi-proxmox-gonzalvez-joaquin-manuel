# Memoria tecnica: nodo Proxmox individual

La memoria presenta el resultado tecnico por temas. Debe explicar como esta
construido el laboratorio, por que se tomaron las decisiones y con que pruebas
se demostro su funcionamiento. Usa la bitacora como fuente, pero no copies el
diario completo: resume la configuracion final, los resultados y las
limitaciones que sigan abiertas.

## Resumen

Este proyecto construye un nodo Proxmox VE individual dentro de una maquina virtual de VirtualBox 7.1.2, sobre un equipo anfitrion Linux, como proyecto de clase. El nodo ('pve-gonzalvez') esta pensado para alojar un servidor ('srv-aso') y un cliente Linux ('cli-linux') en una red de laboratorio aislada (192.168.56.0/24). El resultado esperado es un hipervisor estable y administrable por panel web y SSH, con red, almacenamiento, acceso y reparto de recursos comprobados, listo para crear la plantilla Linux y desplegar las maquinas.

## Necesidad y objetivos

Necesidad que atiende el laboratorio: disponer de un entorno de virtualización propio, aislado y reproducible para practicar la administración de servidores y clientes Linux sin hardware adicional y sin afectar a otras redes.

- Objetivo comprobable 1: instalar Proxmox VE dentro de una VM de VirtualBox (3 CPU, 8 GB RAM y VDI de 80 GB) y acceder a su panel en 'https://192.168.56.10:8006'.
- Objetivo comprobable 2: configurar dos bridges independientes, 'vmbr0' (NAT, 10.0.2.30/24, gateway 10.0.2.2) para la salida a Internet y 'vmbr1' (solo-anfitrion, 192.168.56.10/24) para la red interna, y comprobar la resolución de nombres y el acceso al repositorio de paquetes con 'curl' y 'apt update'.
- Objetivo comprobable 3: dejar una base del nodo revisada y documentada: almacenamientos ('local', 'local-lvm', 'backups' y un segundo disco de 50 GiB), accesos administrativos (incluida una cuenta de solo lectura probada) y un reparto de recursos que deje margen al nodo y al anfitrión.

## Alcance y criterios de aceptacion

Incluye: el diseño de la red, la instalación de Proxmox VE en VirtualBox y la configuración base del nodo (almacenamiento, interfaces, accesos y recursos), con las ampliaciones del segundo disco virtual y del acceso limitado.

Queda fuera: el firewall de Proxmox (se deja desactivado, al no ser obligatorio), la protección frente a la perdida del equipo anfitrion (los dos VDI y las copias estan en el mismo disco fisico).

## Modalidad e inventario

Laboratorio virtualizado: una VM de VirtualBox en un equipo anfitrión Linux de 8 procesadores y 15 GiB de RAM.

[Inventario](01-inventario-hardware.md)

## Diseno de red

Red de laboratorio aislada 192.168.56.0/24, con salida a Internet por NAT a través del nodo y separación del trafico mediante bridges independientes.

| Elemento | Nombre | IP | Función |
|---|---|---|---|
| Nodo Proxmox | pve-gonzalvez | 10.0.2.30/24 ('vmbr0', NAT) y 192.168.56.10/24 ('vmbr1', solo-anfitrion) | Hipervisor y gestión |
| Servidor ASO | srv-aso | 192.168.56.20 | Servicio principal |
| Cliente | cli-linux | 192.168.56.30 | Pruebas |

- Gateway de srv-aso' y 'cli-linux': 192.168.56.10 (el nodo). Gateway del nodo: 10.0.2.2. DNS: 8.8.8.8.
- Puertos necesarios: 8006/TCP (panel web de Proxmox) y 22/TCP (SSH para administrar el nodo y las máquinas).
- Aislamiento: 'vmbr0' para la salida externa por NAT y 'vmbr1' aislado para la red privada interna y los invitados.

[Diagrama y direccionamiento](02-diagrama-red.md)

## Instalacion y configuracion de Proxmox

Proxmox VE se instalo desde la ISO autorizada sobre el VDI de una VM 'pve-gonzalvez' (Debian 64 bits, 3 CPU, 8192 MB de RAM, disco 'Proxmox_1.vdi' de 80 GB, adaptador 1 NAT y adaptador 2 solo-anfitrion, con virtualización anidada y paravirtualización KVM). Despues se añadio 'vmbr1' en '/etc/network/interfaces'.

Configuración base del nodo:

- Almacenamiento: 'local' (directorio '/var/lib/vz'), 'local-lvm' (LVM-thin, pool 'pve-data') y 'backups' (directorio '/mnt/backups'), sobre el disco '/deb/sda'. 'local' y 'backups' comparten el mismo sistema de archivos raíz (29.3 GiB en total, 2,6 GiB libres). Se añadio un segundo disco virtual de 20 GiB ('pve-datos.vdi', 'sdb') como almacenamiento 'copias-disco' (ext4) para copias, y se comprobó su montaje tras reiniciar.
- Red y conectividad: 'nic0'/'vmbr0' (NAT) y 'nic1'/'vmbr1' (solo-anfitrion); el nodo resuelve nombres y 'apt update' funciona.
- Accesos: cuenta 'root@pam' con administración completa; puertos 22 y 8006 en escucha; firewall desactivado. Se creo la cuenta 'alumno-lectura@pve' con el rol 'AulaLectura' (solo 'Sys.Audit') en '/nodes?pve-gonzalvez', sin propagar, y se probaron una consulta permitida ('status'), otra denegada ('syslog', HTTP 403) y la denegación tras retirar el permiso.

| Elemento | CPU/vCPU | RAM | Disco |
|---|---|---|---|
| Nodo Proxmox | 3 CPU de la VM, compartidas | 2 GB | ~38 GB (raiz y swap) |
| srv-aso | 2 vCPU | 2 GB | 15 GB ('local-lvm') |
| cli-linux | 1 vCPU | 1,5 GB | 10 GB ('local-lvm') |
| Plantillas, ISO, copias y margen | n/a | 2,5 GB de margen | ~17 GB en 'local-lvm', más el espacio de 'local' y 'backups' |

[Procedimiento](03-instalacion-proxmox.md)

## Plantilla Linux y despliegue

[Plantilla](04-plantilla-linux.md) y [VMs/LXC](05-vms-lxc.md)

## Servicio ASO

[Instalacion y pruebas](06-servicio-aso.md)

## Automatizacion con Bash y Ansible

[Automatizacion](07-automatizacion.md)

## Copias y restauracion

[Procedimiento y validacion](08-copias-restauracion.md)

## Rendimiento y seguridad

[Resultados](09-rendimiento-seguridad.md)

## Incidencias y decisiones

Decisiones principales:

- Separar el trafico con dos bridges independientes: 'vmbr0' (NAT) para la salda a Internet y 'vmbr1' (solo-anfitrion) para la red interna, de forma que los invitados solo salgan a Internet a través del nodo.
- No consumir todos los recursos: el nodo se reserva 2 GB de RAM y el anfitrión conserva 5 procesadores y unos 7 GB de RAM.
- Dejar el firewall de Proxmox desactivado, ya que no es un objetivo obligatorio, y administrar con 'root@pam', añadiendo solo una cuenta de prueba de solo lectura.
- Usar un segundo disco virtual para separar el almacenamiento de las copias del disco del sistema dentro del nodo.

[Bitacora](00-bitacora.md)

## Presupuesto y sostenibilidad

| Recurso | Asignado al laboratorio | Disponible en el anfitrión |
|---|---|---|
| CPU | 3 procesadores | 8 procesadores |
| RAM | 8 Gb | 15 GB |
| Disco | 'Proxmox_1.vdi' (80 GB) y 'pve-datos.vdi' (20 GiB), ambos dinamicos | 146,5 GB libres en la unidad del VDI |

Los dos discos, sumados, ocupan como máximo unos 100 GB, por debajo del espacio libre medio en el anfitrion.

## Conclusiones

## Fuentes y anexos

[Evidencias](../evidencias/README.md) y [volver al indice](../README.md)
