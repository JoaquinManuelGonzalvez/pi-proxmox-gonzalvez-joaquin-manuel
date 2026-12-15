# 04-plantilla-linux

## Objetivo

Crear una base Linux ligera (una VM Debian 13 mínima) que se pueda reutilizar para el servidor 'srv-aso' y el cliente 'cli-linux', partiendo de una configuración conocida: hostname base, usuario administrativo no root, SSH, zona horaria correcta, paquetes útiles y agente de invitado de QEMU.

## Procedimiento

Se eligió una **VM Linux mínima** (en lugar de un contenedor LXC) y la instalación se hizo en la red interna 'vmbr1', con la IP temporal '192.168.56.80/24', que no coincide con las de 'srv-aso' y 'cli-linux'.

| Paso | Acción |
|---|---|
| 1 | Comprobar en el nodo que 'vmbr1' tiene salida a Internet por NAT ('ip_forward' y regla 'MASQUERADE' de '192.168.56.0/24' en '/etc/network/interfaces') |
| 2 | Crear la VM (ID 100) con la ISO de Debian 13 netinst |
| 3 | Instalar Debian con IP estática, sin contraseña de root, usuario administrativo 'joaquin', hostname 'linux-base-v1' y dominio '.lab' |
| 4 | Aplicar actualizaciones e instalar los paquetes de la plantilla |
| 5 | Activar el agente QEMU en las opciones de la VM y comprobar que responde |
| 6 | Comprobar el usuario, la zona horaria, el servicio SSH y el acceso por SSH desde el anfitrión |

### Origen y recursos de la VM

| Apartado | Valor |
|---|---|
| Tipo de invitado | VM |
| Distribución y versión | Debian 13 |
| ISO | 'local', 'debian' (netinst, amd64) |
| ID y nombre | 100, linux-base-v1 |
| Sistema | BIOS SeaBIOS, máquina i440fx, controlador SCSI VirtIO SCSI single |
| CPU | 1 socket, 1 core (tipo predeterminado 'x86-64-v2-AES') |
| RAM | 1024 MiB |
| Disco | 'scsi0' de 8 GiB en 'local-lvm', con *Discard* e *IO thread* |
| Red | VirtIO en 'vmbr1', sin firewall |
| Agente QEMU | Activado en *Options* tras la creación |

### Configuración del sistema

| Apartado | Valor |
|---|---|
| Hostname | 'linux-base-v1' (dominio '.lab') |
| Usuario administrativo | 'joaquin' (pertenece al grupo 'sudo'); root sin contraseña |
| Red (temporal) | IP '192.168.56.80/24', gateway '192.168.56.10', DNS '8.8.8.8' |
| Particiones | Una partición ext4 de 8,1 GB para '/' y swap de 503,3 MB |
| Zona horaria | Europe/Madrid, con el reloj sincronizado |
| Paquetes | 'curl', 'vim', 'sudo', 'rsync', 'acl', 'qemu-guest-agent' y 'openssh-server' |

La IP '192.168.56.80' es solo de construcción: cada máquina creada a partir de la plantilla deberá usar la suya.

## Comandos usados

```bash
# En el nodo Proxmox
nano /etc/network/interfaces
qm agent 100 ping

# En la VM (como joaquin)
sudo apt update && sudo apt full-upgrade -y
sudo apt install -y curl vim sudo rsync acl qemu-guest-agent openssh-server
sudo systemctl enable --now qemu-guest-agent
dpkg -l | grep qemu-guest-agent
sudo systemctl list-unit-files | grep -i qemu
id
timedatectl
systemctl status ssh qemu-guest-agent --no-pager

# En el equipo anfitrión
ssh joaquin@192.168.56.80
```

## Evidencias

### Preparación del nodo
Configuración de red del nodo con el NAT de 'vmbr1' hacia 'vmbr0'.

![Configuración NAT del nodo](../evidencias/capturas-o-salidas/s04-nat-nodo.png)

### Creación de la VM

![Sistema operativo e ISO](../evidencias/capturas-o-salidas/s04-creacion-os.png)
![Sistema](../evidencias/capturas-o-salidas/s04-creacion-sistema.png)
![Disco](../evidencias/capturas-o-salidas/s04-creacion-disco.png)
![CPU](../evidencias/capturas-o-salidas/s04-creacion-cpu.png)
![Memoria](../evidencias/capturas-o-salidas/s04-creacion-memoria.png)
![Red](../evidencias/capturas-o-salidas/s04-creacion-red.png)

### Instalación de Debian

![Menú del instalador](../evidencias/capturas-o-salidas/s04-instalador-menu.png)
![Dirección IP](../evidencias/capturas-o-salidas/s04-instalador-ip.png)
![Pasarela](../evidencias/capturas-o-salidas/s04-instalador-gateway.png)
![Servidor DNS](../evidencias/capturas-o-salidas/s04-instalador-dns.png)
![Particionado](../evidencias/capturas-o-salidas/s04-instalador-particiones.png)

### Comprobaciones

Usuario con 'sudo', zona horaria y estado de los servicios SSH y del agente QEMU:

![Usuario, zona horaria y servicios](../evidencias/capturas-o-salidas/s04-comprobacion-servicios.png)

Respuesta del agente desde el nodo y acceso por SSH desde el anfitrión:

![Agente QEMU y acceso SSH](../evidencias/capturas-o-salidas/s04-agente-ssh.png)


## Conclusion

Se creó e instaló una VM Debian 13 mínima de 1 CPU, 1024 MiB de RAM y 8 GiB de disco en 'vmbr1', con usuario administrativo no root ('joaquin'), SSH, zona horaria Europe/Madrid, actualizaciones y los paquetes previstos. Se comprobó que el agente QEMU responde desde el nodo y que se puede acceder por SSH desde el anfitrión. Queda pendiente la limpieza de los datos específicos, la conversión en plantilla y el clon de ensayo.

[Volver al indice](../README.md)
