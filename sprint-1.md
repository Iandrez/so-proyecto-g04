# Sprint 1 — Infraestructura Base y Conectividad (Grupo 04)

## 1. VM gráfica `g04-grafica` (Debian)
- **Qué se hizo:** Instalación de la máquina virtual gráfica con particionado manual e instalación de dos navegadores y dos editores.
- **Comandos:**
  - Verificación de discos, montajes y tabla de archivos: `date; lsblk`, `date; df -h`, `cat /etc/fstab` y `date`.
- **Explicación del particionado:**
  - `/` (`sda1`, 14G): partición raíz del sistema donde residen el kernel, los binarios base y los paquetes de Debian.
  - `swap` (`sda5`, 1,9G): espacio de intercambio para respaldar la memoria ante picos de carga.
  - `/home` (`sda6`, 9,2G): espacio destinado a los directorios y archivos personales de usuario separado del sistema.
- **Capturas:**
  - Evidencia de particionado y montajes en `g04-grafica` (`date; lsblk` y `date; df -h`, prompt y fecha visibles sin recortes):

  ![Particionado manual en g04-grafica](WhatsApp%20Image%202026-12-04%20at%205.34.14%20PM.jpeg)

## 2. VM consola `g04-consola` (AlmaLinux)
- **Qué se hizo:** Configuración de VM en disco de 25 GB y 2 CPU con particionado manual e instalación/verificación de herramientas (`make`, `rsync`, `curl`, `git`, `wget`).
- **Comandos:**
  - Verificación de particiones, montajes, fecha y paquetes: `date; lsblk`, `date; df -h`, `date; cat /etc/fstab` y `rpm -q make rsync curl git wget`.
- **Explicación del particionado:**
  - `/var` (10 GB): almacena datos variables como logs y datos de servicios/contenedores sin saturar `/`.
  - `/` (5 GB): contiene los archivos esenciales del sistema operativo y binarios base.
  - `swap` (1 GB): área de intercambio para memoria virtual.
  - `/home` (1 GB): almacena los datos del usuario en el sistema.
- **Capturas:**
  - Evidencia de particionado, montajes, fecha y paquetes en `g04-consola` (prompt y `date` visibles sin recortes):

  ![Evidencia en g04-consola](image.png)

## 3 y 4. Red y SSH
- **Qué se hizo:** Configuración de dos adaptadores por VM (NAT y red solo-anfitrión), pruebas de `ping` en ambos sentidos y conexión SSH desde `g04-grafica` hacia `g04-consola`.
- **Comandos:** `ip a`, `ping`, `ssh` y `date`.
- **Capturas:**
  - Segunda interfaz (`enp0s8`, red solo-anfitrión) en `g04-grafica`: con `dhclient` no disponible, se le asignó la IP `192.168.56.102/24` con `ip addr add`:

  ![ip a en g04-grafica](capturas/s1-red-grafica-ip.png)

  - Ping de `g04-grafica` (192.168.56.102) a `g04-consola` (192.168.56.101):

  ![Ping de g04-grafica a g04-consola](capturas/s1-red-grafica-ping.webp)

  - Ping de `g04-consola` a `g04-grafica` y sesiones SSH entre las dos VMs:

  ![Ping en el otro sentido y SSH](capturas/s1-red-ssh.jpg)

## 5. Instantáneas, video y código
- **Qué se hizo:** Toma de instantánea `instalacion-limpia` con cada VM apagada, registro de `codigo_sprint1.txt` y enlace del video de máximo 3 minutos.
- **Comandos:** `cat codigo_sprint1.txt` y `date`.
- **Enlace de video:** *(Agregar enlace del video de máximo 3 minutos)*.
