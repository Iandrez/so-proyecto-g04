# Sprint 1 — Infraestructura Base y Conectividad (Grupo 04)

**1er Estudiante:** Rembrandt Ernesto Erazo Almanza (202569906)  
**2do Estudiante:** Edward Andres Rengifo Ramos (202478159)  
**Programa:** Tecnología en Desarrollo de Software (3.er Semestre) – Universidad del Valle (Sede Yumbo)  
**Entorno:** `g04-consola` (AlmaLinux, `192.168.56.101`, SSH puerto `2222`) y `g04-grafica` (Debian con XFCE, `192.168.56.102`, SSH puerto `2223`)  
**Usuario de trabajo:** `cosyweb`

---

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

  ![Particionado manual en g04-grafica](../../Evidencias/sprint-1/s1-01-grafica-particionado.jpeg)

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

  ![Evidencia en g04-consola](../../Evidencias/sprint-1/s1-02-consola-particionado-fstab.jpeg)

## 3 y 4. Red y SSH
- **Qué se hizo:** Configuración de dos adaptadores por VM (NAT y red solo-anfitrión), pruebas de `ping` en ambos sentidos y conexión SSH desde `g04-grafica` hacia `g04-consola`.
- **Comandos:** `ip a`, `ping`, `ssh` y `date`.
- **Capturas:**
  - Verificación de red, `ping` y `ssh` entre máquinas virtuales:

  ![Red, ping y SSH entre VMs](../../Evidencias/sprint-1/s1-03-red-ping-ssh.png)

  - Segunda interfaz (`enp0s8`, red solo-anfitrión) en `g04-grafica` (`192.168.56.102/24`) y `ping` hacia `g04-consola` (`192.168.56.101`):

  ![ip a y ping en g04-grafica](../../Evidencias/sprint-1/s1-04-grafica-ip-ping.webp)

  - `ping` en ambos sentidos y sesiones `ssh` entre `g04-grafica` y `g04-consola`:

  ![Ping y SSH bidireccional entre ambas VMs](../../Evidencias/sprint-1/s1-05-red-ping-ssh-bidireccional.jpg)

## 5. Instantáneas, video y código
- **Qué se hizo:** Toma de instantánea `instalacion-limpia` con cada VM apagada, registro de `codigo_sprint1.txt` y enlace del video de máximo 3 minutos.
- **Comandos:** `cat codigo_sprint1.txt` y `date`.
- **Enlace de video:** *(Agregar enlace del video de máximo 3 minutos)*.
