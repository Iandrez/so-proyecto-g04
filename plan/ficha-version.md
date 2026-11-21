# Ficha de verificación de versión · Grupo 04

Distribuciones del grupo 04: **Debian** (VM gráfica), **AlmaLinux** (VM de consola) y **Rocky Linux** (imagen base del Dockerfile).

Usamos la versión estable más reciente de cada una. Fecha de consulta de todos los enlaces: 21 de noviembre de 2026.

## Ficha de versión · Debian (VM gráfica)

| Pregunta | Respuesta | Enlace donde lo comprobamos |
|---|---|---|
| Versión elegida y fecha de lanzamiento | Debian 13 «trixie». La versión 13.0 salió el 9 de agosto de 2025 y la actualización vigente es la 13.8, del 21 de noviembre de 2026. Descargamos la imagen amd64 de la 13.8. | https://www.debian.org/releases/trixie/ |
| Hasta cuándo recibe actualizaciones de seguridad | Soporte completo de Debian hasta el 9 de agosto de 2028 y soporte de largo plazo (LTS) hasta el 30 de junio de 2030. | https://www.debian.org/releases/trixie/ y https://wiki.debian.org/LTS |
| Requisitos de hardware y si funciona en VirtualBox | Con escritorio: 1 GB de RAM mínimo, 2 GB recomendado y 10 GB de disco. Sí funciona en VirtualBox con la imagen amd64. La VM tendrá 2 CPU, 25 GB de disco y **4 GB de RAM**, porque el escritorio predeterminado de Debian es GNOME, que el proyecto indica con 4 GB. | https://www.debian.org/releases/trixie/amd64/ch03s04.en.html |
| ¿El instalador permite particionado manual? | Sí. El instalador de Debian (debian-installer) ofrece el método de particionado «Manual», donde se crean /, swap y /home. | https://www.debian.org/releases/trixie/amd64/ch06s03.en.html |
| Guía oficial para instalar Docker Engine en esa familia | Sí. Docker tiene una guía propia para Debian y soporta Debian Trixie 13 en amd64. | https://docs.docker.com/engine/install/debian/ |
| Imagen base en Docker Hub para esa versión | Sí. La imagen oficial `debian` tiene las etiquetas `trixie` y `13`. | https://hub.docker.com/_/debian |

## Ficha de versión · AlmaLinux (VM de consola)

| Pregunta | Respuesta | Enlace donde lo comprobamos |
|---|---|---|
| Versión elegida y fecha de lanzamiento | AlmaLinux 10.3 «Mauve Lion», lanzada el 16 de noviembre de 2026. | https://wiki.almalinux.org/release-notes/ |
| Hasta cuándo recibe actualizaciones de seguridad | AlmaLinux 10 tiene soporte activo hasta el 31 de mayo de 2030 y actualizaciones de seguridad hasta el 31 de mayo de 2035. | https://wiki.almalinux.org/release-notes/ |
| Requisitos de hardware y si funciona en VirtualBox | Mínimo 1,5 GB de RAM y 10 GB de disco (20 GB recomendado). El build principal de AlmaLinux 10 exige un procesador x86-64-v3; para equipos que no lo cumplen existe un build x86_64_v2. Funciona en VirtualBox: la VM tendrá 2 CPU, 25 GB de disco y 2 GB de RAM (3 GB en el Sprint 3). | https://wiki.almalinux.org/documentation/installation-guide.html y https://wiki.almalinux.org/release-notes/10.3.html |
| ¿El instalador permite particionado manual? | Sí. En el instalador Anaconda, en «Configuración de almacenamiento», se cambia de «Automática» a «Personalizada» para crear /, swap, /home y /var. | https://wiki.almalinux.org/documentation/installation-guide.html |
| Guía oficial para instalar Docker Engine en esa familia | Docker no tiene una página propia para AlmaLinux. Usamos la guía oficial de la familia RHEL, que soporta RHEL 10, y lo dejamos documentado. | https://docs.docker.com/engine/install/rhel/ |
| Imagen base en Docker Hub para esa versión | Sí. La imagen oficial `almalinux` tiene la etiqueta `10`. | https://hub.docker.com/_/almalinux |

## Ficha de versión · Rocky Linux (imagen base del Dockerfile)

| Pregunta | Respuesta | Enlace donde lo comprobamos |
|---|---|---|
| Versión elegida y fecha de lanzamiento | Rocky Linux 10.3 «Red Quartz», lanzada el 16 de noviembre de 2026. | https://docs.rockylinux.org/10/releases/ |
| Hasta cuándo recibe actualizaciones de seguridad | Rocky Linux 10 tiene soporte general hasta el 31 de mayo de 2030 y soporte de seguridad hasta el 31 de mayo de 2035. | https://docs.rockylinux.org/10/releases/ |
| Requisitos de hardware y si funciona en VirtualBox | Como imagen de contenedor no se instala en una VM propia: corre dentro de Docker en la VM de consola y usa su kernel. Rocky Linux 10 exige un procesador x86-64-v3, así que la VM de consola debe tener ese nivel para ejecutar la imagen. | https://docs.rockylinux.org/guides/minimum_hardware_requirements/ |
| ¿El instalador permite particionado manual? | No aplica a la imagen, porque un contenedor no usa instalador. La imagen ISO de Rocky usa el mismo instalador Anaconda, que sí permite particionado personalizado. | https://docs.rockylinux.org/guides/installation/ |
| Guía oficial para instalar Docker Engine en esa familia | Docker no tiene una página propia para Rocky Linux. Es de la familia RHEL, así que la referencia es la guía oficial de RHEL. | https://docs.docker.com/engine/install/rhel/ |
| Imagen base en Docker Hub para esa versión | Sí, pero no en la imagen corta `rockylinux`: la imagen oficial de la biblioteca de Docker no tiene la versión 10. Usamos `rockylinux/rockylinux:10`, que mantiene el propio proyecto Rocky. Su gestor de paquetes es `dnf` (en la variante `-minimal` es `microdnf`). | https://hub.docker.com/r/rockylinux/rockylinux/tags |

## Verificación pendiente en la VM de consola

AlmaLinux 10 (build principal) y la imagen de Rocky Linux 10 necesitan un procesador x86-64-v3. VirtualBox no siempre le pasa ese nivel a la VM, sobre todo en Windows con Hyper-V activo. Al instalar la VM de consola lo comprobaremos con este comando:

```bash
/lib64/ld-linux-x86-64.so.2 --help | grep supported
```

Si en la lista no aparece `x86-64-v3 (supported, searched)`, usaremos la versión anterior inmediata que sí funcione, como pide el proyecto: AlmaLinux 10 en su build x86_64_v2 para la VM de consola y `rockylinux/rockylinux:9` como imagen base. Lo documentaremos aquí con una captura.
