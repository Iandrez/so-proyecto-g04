# Sprint 1 — Infraestructura Base y Conectividad (Grupo 04)

## 1. VM gráfica `g04-grafica` (Debian)
- **Qué se hizo:** Instalación de la máquina virtual gráfica con particionado manual e instalación de dos navegadores y dos editores.
- **Comandos:**
  - Verificación de discos, montajes y tabla de archivos: `lsblk`, `df -h`, `cat /etc/fstab` y `date`.
- **Explicación del particionado:**
  - `/`: partición raíz del sistema donde residen el kernel y los programas base.
  - `swap`: espacio de intercambio para respaldar la memoria ante picos de carga.
  - `/home`: espacio destinado a los directorios y archivos personales de usuario.
- **Capturas:** *(Pendiente subir a `capturas/` con `prompt` y `date` sin recortes)*.

## 2. VM consola `g04-consola` (AlmaLinux)
- **Qué se hizo:** Configuración de VM en disco de 25 GB y 2 CPU con particionado manual y verificación de herramientas (`make`, `rsync`, `curl`, `git`, `wget`).
- **Comandos:**
  - Verificación de particiones y montajes: `lsblk`, `df -h`, `cat /etc/fstab` y `date`.
- **Explicación del particionado:**
  - `/var` (10 GB): almacena datos variables como logs y datos de servicios/contenedores sin saturar `/`.
  - `/` (5 GB): contiene los archivos esenciales del sistema operativo y binarios base.
  - `swap` (1 GB): área de intercambio para memoria virtual.
  - `/home` (1 GB): almacena los datos del usuario en el sistema.
- **Capturas:** *(Pendiente subir a `capturas/` con `prompt` y `date` sin recortes)*.

## 3 y 4. Red y SSH
- **Qué se hizo:** Configuración de dos adaptadores por VM (NAT y red solo-anfitrión), pruebas de `ping` en ambos sentidos y conexión SSH desde `g04-grafica` hacia `g04-consola`.
- **Comandos:** `ip a`, `ping`, `ssh` y `date`.
- **Capturas:** *(Pendiente subir a `capturas/` con `prompt` y `date` sin recortes)*.

## 5. Instantáneas, video y código
- **Qué se hizo:** Toma de instantánea `instalacion-limpia` con cada VM apagada, registro de `codigo_sprint1.txt` y enlace del video de máximo 3 minutos.
- **Comandos:** `cat codigo_sprint1.txt` y `date`.
- **Enlace de video:** *(Agregar enlace del video de máximo 3 minutos)*.
