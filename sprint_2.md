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

---

## 2. Checklist de Empaquetado y Subida (Sprint 2)

1. **Capturas de pantalla (Puntos 1 al 8):**
   - Sin recortes, con prompt visible y salida del comando `date` en cada evidencia.
   - Guardar la captura del Punto 8 como `punto-8-docker-engine.png` (o `.jpg`) junto al resto de evidencias.
2. **Repositorio GitHub y Scripts:**
   - Verificar que `monitor-g04.sh`, `validar_ruta.sh`, el script gráfico con su `.desktop` y la configuración de referencia de Docker (`/etc/docker/daemon.json`) estén limpios, con permisos de ejecución (`chmod +x`) y subidos al repositorio del grupo.
3. **Verificación final:**
   - Revisar que no haya archivos temporales rotos ni contraseñas expuestas antes de entregar el enlace o paquete solicitado.

---

## 3. Tareas Pendientes y Prioridades Operativas

1. **Cierre del Sprint 2 (Sistemas Operativos):** Organizar capturas 1–8, validar el commit en GitHub y preparar la sustentación/entrega.
2. **Cierre de Entregables de Matemáticas Discretas II:** Asegurar el envío limpio en PDF (sin `.zip` corruptos ni ejecutables) y repasar notaciones, Kruskal/Prim y recurrencias para defensa oral.
3. **Cierre de Entregables de Comprensión y Producción de Textos Académicos:** Verificar ortografía, tildes, puntuación, orden alfabético por apellidos y envío dentro del plazo.
4. **Sobrecarga Progresiva en Inglés y Java POO/Eventos:** Mantener sesiones cortas de práctica diaria (`Test Bravo`) y construcción de interfaces gráficas en Java sin perder el ritmo del gimnasio (meta: 150 kg en press banca).
