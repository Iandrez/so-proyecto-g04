# Cuadro comparativo del instalador · Grupo 04

Comparación de las tres distribuciones del grupo. Debian y AlmaLinux se instalan en las máquinas virtuales; Rocky Linux se usa como imagen de contenedor, por eso varias filas no le aplican.

| Aspecto | Debian 13 (VM gráfica) | AlmaLinux 10.3 (VM de consola) | Rocky Linux 10 (imagen base) |
|---|---|---|---|
| Instalador | debian-installer, en modo gráfico o de texto | Anaconda | No usa instalador: se descarga como imagen de contenedor. Su ISO usa Anaconda |
| Herramienta de particionado | Particionador del instalador (partman), opción «Manual» | Anaconda, «Configuración de almacenamiento» → «Personalizada» | No aplica a un contenedor |
| Instalar y actualizar paquetes | `sudo apt update`, `sudo apt install paquete`, `sudo apt upgrade` | `sudo dnf install paquete`, `sudo dnf upgrade` | `dnf install paquete` (en la variante `-minimal`: `microdnf install paquete`) |
| Firewall | No trae uno activado por defecto; el marco del sistema es nftables y se puede instalar `ufw` | firewalld, activo por defecto; se administra con `firewall-cmd` | No aplica: el contenedor depende de la red del anfitrión |
| Grupo de administradores | `sudo` | `wheel` | `wheel` (en el Dockerfile se crea un usuario sin permisos de administrador) |
| Iniciar y detener servicios | `sudo systemctl start servicio`, `sudo systemctl stop servicio`, `sudo systemctl enable servicio` | `sudo systemctl start servicio`, `sudo systemctl stop servicio`, `sudo systemctl enable servicio` | Normalmente sin systemd: el proceso principal lo define `CMD` o `ENTRYPOINT` del Dockerfile |

## Diferencias que conviene tener en cuenta

| Diferencia | Por qué importa en el proyecto |
|---|---|
| Debian usa `apt` y AlmaLinux usa `dnf` | Los comandos de instalación cambian entre la VM gráfica y la de consola |
| En Debian, si se deja vacía la contraseña de root durante la instalación, el instalador agrega el primer usuario al grupo `sudo` | Define cómo se obtiene `sudo` en la VM gráfica (Sprint 2) |
| AlmaLinux trae firewalld activo y Debian no trae firewall activo | El punto «Firewall» del Sprint 2 se hace en la VM de consola con `firewall-cmd` |
| El grupo de administradores es `sudo` en Debian y `wheel` en AlmaLinux | Lo pide el punto «sudo y permisos» del Sprint 2 |

## Fuentes

| Fuente | Enlace |
|---|---|
| Guía de instalación de Debian 13 | https://www.debian.org/releases/trixie/amd64/ |
| Wiki de Debian: sudo | https://wiki.debian.org/sudo |
| Wiki de Debian: nftables | https://wiki.debian.org/nftables |
| Guía de instalación de AlmaLinux | https://wiki.almalinux.org/documentation/installation-guide.html |
| Documentación de firewalld | https://firewalld.org/documentation/ |
| Documentación de Rocky Linux | https://docs.rockylinux.org/ |
| Imagen de Rocky Linux en Docker Hub | https://hub.docker.com/r/rockylinux/rockylinux |

[Volver al inicio](index.md)
