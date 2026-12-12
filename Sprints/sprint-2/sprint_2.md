# Sprint 2 — Servicios: Seguridad, Scripts, Procesos y Docker (Grupo 04)

**1er Estudiante:** Rembrandt Ernesto Erazo Almanza (202569906)  
**2do Estudiante:** Edward Andres Rengifo Ramos (202478159)  
**Programa:** Tecnología en Desarrollo de Software (3.er Semestre) – Universidad del Valle (Sede Yumbo)  
**Entorno:** `g04-consola` (AlmaLinux, `192.168.56.101`, SSH puerto `2222`) y `g04-grafica` (Debian con XFCE, `192.168.56.102`, SSH puerto `2223`)  
**Usuario de trabajo:** `cosyweb`

---

## 1. Resumen Ejecutivo de los Puntos del Sprint 2

| Punto | Descripción Técnica | Entorno | Estado |
| :--- | :--- | :--- | :--- |
| **1** | Gestión de usuarios, grupos (`cosyweb`, `wheel`, `proyecto`) y directorio `/srv/proyecto` | `g04-consola` / `g04-grafica` | Completado con evidencia |
| **2** | Privilegios `sudo` y permisos de archivos/directorios (`chmod` / `chown`) | `g04-consola` / `g04-grafica` | Completado con evidencia |
| **3** | Configuración de `firewalld` y apertura/prueba del puerto `8080/tcp` | `g04-consola` / `g04-grafica` | Completado con evidencia |
| **4** | Acceso SSH basado en llaves (`ssh-keygen` / `authorized_keys`) y actualización del sistema | `g04-consola` / `g04-grafica` | Completado con evidencia |
| **5** | Script gráfico en Bash con lanzador `.desktop` en escritorio XFCE | `g04-grafica` (Debian) | Completado con evidencia |
| **6** | Script de consola en AlmaLinux con validaciones y códigos de salida | `g04-consola` (AlmaLinux) | Completado con evidencia |
| **7** | Gestión, monitoreo y estados de procesos en Linux | `g04-consola` / `g04-grafica` | Completado con evidencia |
| **8** | Docker Engine activo (`29.10.1`), `cosyweb` en grupo `docker` (`994`) y `docker run hello-world` | `g04-consola` (AlmaLinux) | Completado y verificado |
| **9** | Instantáneas, `codigo_sprint2.txt` en las VMs, scripts en el repo y video de 4 minutos | `g04-consola` / `g04-grafica` / GitHub | Pendiente video (4 min) y cierre final |

---

## 2. Desarrollo Técnico y Evidencias (Puntos 1 al 9)

### Punto 1 — Usuarios, grupos y directorio `/srv/proyecto`
- **Qué hicimos:** Configuramos la administración de cuentas y grupos en el sistema (`cosyweb` con privilegios administrativos vía `wheel` y usuarios/grupo `proyecto` para trabajo colaborativo) junto con el directorio compartido `/srv/proyecto`, verificando pertenencia de grupos y permisos/propiedad del directorio con marca de tiempo (`date`).
- **Comandos clave:** `id cosyweb`, `getent group proyecto`, `ls -ld /srv/proyecto` y `date`.
- **Evidencias:**
  - Verificación de superusuario, grupos y estructura inicial sobre `/srv/proyecto`:

    ![Punto 1 - Parte 1: Superusuario y /srv/proyecto](../../Evidencias/sprint-2/punto-1-parte1-superusuario-srv.jpeg)

  - Comprobación de usuarios del grupo `proyecto` y permisos del directorio compartido:

    ![Punto 1 - Parte 2: Usuarios y /srv/proyecto](../../Evidencias/sprint-2/punto-1-parte2-usuarios-srv.png)

### Punto 2 — Privilegios `sudo` y permisos de archivos y directorios
- **Qué hicimos:** Validamos el alcance de `sudo` para las cuentas de prueba y probamos operaciones reales de lectura, creación, listado y borrado de archivos dentro de `/srv/proyecto` (`chmod` / `chown` / `setgid` según el caso), confirmando que los permisos de grupo y acceso se comportan exactamente como se diseñó.
- **Comandos clave:** `sudo -l -U <usuario>`, `ls -la /srv/proyecto`, `chmod`, `chown` y `date`.
- **Evidencia:**

  ![Punto 2: sudo y permisos](../../Evidencias/sprint-2/punto-2-sudo-permisos.jpeg)

### Punto 3 — Configuración de firewall y puerto `8080`
- **Qué hicimos:** Auditamos las reglas activas de `firewalld` en AlmaLinux (`g04-consola`), comprobamos el bloqueo del puerto `8080/tcp` antes de habilitarlo, abrimos el puerto de forma permanente (`--add-port=8080/tcp --permanent` + `--reload`) y verificamos conectividad/respuesta desde consola y desde `g04-grafica` (Debian).
- **Comandos clave:** `firewall-cmd --list-all`, `firewall-cmd --add-port=8080/tcp --permanent`, `firewall-cmd --reload`, `curl` / pruebas de red y `date`.
- **Evidencias:**
  - Configuración y validación de `firewalld` y puerto `8080` desde consola en `g04-consola` (AlmaLinux):

    ![Punto 3 - Parte 1: CMD en g04-consola AlmaLinux firewall 8080](../../Evidencias/sprint-2/punto-3-parte1-cmd-g04-consola-almalinux-firewall-8080.jpeg)

  - Prueba y verificación desde `g04-grafica` (Debian) hacia el puerto `8080`:

    ![Punto 3 - Parte 2: PowerShell / terminal en g04-grafica Debian firewall 8080](../../Evidencias/sprint-2/punto-3-parte2-pwshell-g04-grafica-debian-firewall-8080.jpeg)

### Punto 4 — Acceso SSH basado en llaves y actualización del sistema
- **Qué hicimos:** Generamos la llave SSH (`ssh-keygen`), copiamos la llave pública (`ssh-copy-id` / `authorized_keys`) para iniciar sesión sin pedir contraseña entre máquinas y ejecutamos la actualización de paquetes del sistema (`dnf upgrade` / `apt`), asegurando que el acceso remoto quede fluido y seguro.
- **Comandos clave:** `ssh-keygen`, `ssh-copy-id`, `ssh cosyweb@192.168.56.101`, `sudo dnf upgrade` y `date`.
- **Evidencias:**
  - Generación/instalación de la llave SSH y primer ciclo de verificación/actualización:

    ![Punto 4 - Parte 1: Llave SSH y actualización](../../Evidencias/sprint-2/punto-4-parte1-ssh-key-upgrade.jpeg)

  - Confirmación de autenticación sin contraseña y ejecución limpia de la actualización con `date`:

    ![Punto 4 - Parte 2: Llave SSH sin clave y actualización](../../Evidencias/sprint-2/punto-4-parte2-ssh-key-upgrade.jpeg)

### Punto 5 — Script gráfico en Bash con lanzador `.desktop` en XFCE
- **Qué hicimos:** Construimos en `g04-grafica` (Debian con XFCE) un script en Bash estructurado con función, condicional `if`, ciclo y comentarios claros, y lo integramos a un lanzador `.desktop` para ejecutarlo directamente desde el entorno gráfico con registro de fecha (`date`).
- **Comandos clave:** `chmod +x`, `date`, ejecución desde lanzador `.desktop` y verificación de permisos/ruta.
- **Evidencia:**

  ![Punto 5: Script gráfico en XFCE](../../Evidencias/sprint-2/punto-5-script-grafico.png)

### Punto 6 — Script de consola en AlmaLinux con validaciones
- **Qué hicimos:** Desarrollamos en `g04-consola` (AlmaLinux) un script de consola que recibe argumentos, valida condiciones de entrada y rutas, muestra mensajes claros al usuario y devuelve códigos de salida distintos de cero (`echo $?`) ante errores, además de ejecutarse correctamente en el caso válido.
- **Comandos clave:** `./<script>.sh`, `echo $?` y `date`.
- **Evidencia:**

  ![Punto 6: Script de consola en AlmaLinux](../../Evidencias/sprint-2/punto-6-script-consola.jpeg)

### Punto 7 — Gestión, monitoreo y estados de procesos
- **Qué hicimos:** Inspeccionamos procesos activos, consumo de recursos y estados de ejecución en Linux (`R`, `S`, `T`, `Z`), aplicando control de procesos y prioridades (`nice` / `renice` / señales) con verificación en tiempo real y fecha visible.
- **Comandos clave:** `ps`, `top` / `htop`, `nice` / `renice`, `kill` y `date`.
- **Evidencia:**

  ![Punto 7: Gestión y monitoreo de procesos](../../Evidencias/sprint-2/punto-7-procesos.jpeg)

### Punto 8 — Docker Engine activo en `g04-consola` (AlmaLinux)
- **Qué hicimos:** Instalamos y pusimos en marcha Docker Engine (`Server Version: 29.10.1`) en `g04-consola`, agregamos a `cosyweb` al grupo `docker` (`994`), abrimos una sesión SSH nueva para que cargara el grupo sin necesidad de `sudo` y validamos `docker run hello-world`, `Docker Root Dir: /var/lib/docker` y el espacio en `/dev/sda3` (`/var`).
- **Comandos clave:** `date; id; docker run hello-world && docker info | grep -E "Server Version|Docker Root Dir" && df -h /var/lib/docker`.
- **Notas clave de resolución en AlmaLinux 10:**
  - Al arrancar `docker.service` en AlmaLinux 10, `firewalld` arrojaba `INVALID_IPV: 'ipv4' is not a valid backend or is unavailable` al intentar crear reglas NAT/direct.
  - Configuramos `/etc/docker/daemon.json` con `{"iptables": false}`, añadimos `cosyweb` al grupo `docker` (`usermod -aG docker cosyweb`) y abrimos una sesión SSH limpia para validar todo sin `permission denied`.
- **Evidencia:**

  ![Punto 8: Docker Engine en g04-consola](../../Evidencias/sprint-2/punto-8-docker-engine-g04-consola.jpeg)

### Punto 9 — Instantáneas, código del sprint y video de 4 minutos
- **Qué hicimos:** Revisión de instantáneas de respaldo en VirtualBox (`instalacion-limpia` y puntos de control antes de cambios críticos), verificación del archivo `codigo_sprint2.txt` en las VMs con `cat` y `date`, y preparación del video de **4 minutos** en pantalla continua con ambos integrantes visibles.
- **Comandos:** `cat codigo_sprint2.txt` y `date`.
- **Código del Sprint 2 (Grupo 4):** `YN04-T8FJ`, publicado por el docente en el foro «Avisos» del campus el 3 de diciembre de 2026.
- **Evidencia:** `codigo_sprint2.txt` creado en el home de `cosyweb` en las dos VMs y mostrado con `cat` y `date` (`g04-grafica` a las 22:45:37 y `g04-consola` a las 22:46:09 del 11 de diciembre de 2026):

  ### Punto 9 — Instantáneas, código del sprint y video de 4 minutos
- **Qué hicimos:** Revisión de instantáneas de respaldo en VirtualBox (`instalacion-limpia` y puntos de control antes de cambios críticos), verificación del archivo `codigo_sprint2.txt` con el código `YN04-T8FJ` en `g04-grafica` y `g04-consola` mediante `cat` y `date`, y registro del video del sprint.
- **Comandos:** `echo "YN04-T8FJ" > ~/codigo_sprint2.txt`, `cat ~/codigo_sprint2.txt` y `date`.
- **Evidencia:**

  ![Punto 9: codigo_sprint2.txt en g04-grafica y g04-consola](../../Evidencias/sprint-2/punto-9-codigo-sprint2.jpg)

- **Constancia:** [constancia-codigo-sprint2.txt](../../Evidencias/sprint-2/constancia-codigo-sprint2.txt)
- **Enlace de video (4 min):** [Video Sprint 2 — Grupo 04](https://youtu.be/0Y1nuXxtKM4?si=74FAGg80N03afHj8)
