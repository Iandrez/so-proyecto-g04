# Sprint 2 — Sistemas Operativos (Grupo 04)
**Estudiante:** Rembrandt Ernesto Erazo Almanza (202569906)  
**Programa:** Tecnología en Desarrollo de Software (3.er Semestre) — Universidad del Valle (Sede Yumbo)  
**Entorno:** `g04-consola` (AlmaLinux, `192.168.56.101`, SSH puerto `2222`) y `g04-grafica` (Debian con XFCE, `192.168.56.102`, SSH puerto `2223`)  
**Usuario de trabajo:** `cosyweb`

---

## 1. Estado de los 8 Puntos del Sprint 2

| Punto | Descripción Técnica | Entorno | Estado |
| :--- | :--- | :--- | :--- |
| **1** | Gestión de usuarios y grupos (`cosyweb`, `wheel`, permisos) | `g04-consola` / `g04-grafica` | Completado con evidencia |
| **2** | Permisos de archivos y directorios | `g04-consola` / `g04-grafica` | Completado con evidencia |
| **3** | Configuración de firewall y puerto `8080` | `g04-consola` / `g04-grafica` | Completado con evidencia |
| **4** | Acceso SSH basado en llaves (`ssh-keygen` / `authorized_keys`) | `g04-consola` / `g04-grafica` | Completado con evidencia |
| **5** | Script gráfico con lanzador `.desktop` en escritorio XFCE | `g04-grafica` (Debian) | Completado con evidencia |
| **6** | Script de consola con validaciones (`validar_ruta.sh`) | `g04-consola` / `g04-grafica` | Completado con evidencia |
| **7** | Gestión y monitoreo de procesos (`monitor-g04.sh`) | `g04-consola` / `g04-grafica` | Completado con evidencia |
| **8** | Docker Engine activo (`29.10.1`), `cosyweb` en grupo `docker` (`994`) y `docker run hello-world` | `g04-consola` (AlmaLinux) | Completado y verificado |

### Notas Clave del Punto 8 (`g04-consola`)
- Al arrancar `docker.service` en AlmaLinux 10, `firewalld` arrojaba `INVALID_IPV: 'ipv4' is not a valid backend or is unavailable` al intentar crear reglas NAT/direct.
- Se configuró `/etc/docker/daemon.json` con `{"iptables": false}`, se añadió `cosyweb` al grupo `docker` (`usermod -aG docker cosyweb`) y se abrió una sesión SSH nueva para validar `date`, `id`, `docker run hello-world`, `Server Version: 29.10.1`, `Docker Root Dir: /var/lib/docker` y `df -h /var/lib/docker`.
