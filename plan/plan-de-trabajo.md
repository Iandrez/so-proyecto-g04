# Plan de trabajo · Grupo 04

Proyecto Final · Sistemas Operativos 750001C · Universidad del Valle, Sede Yumbo (noche) · Semestre 2026-2

## Integrantes y partes

| Integrante | Rol | Qué hace | Archivos o carpetas propios |
|---|---|---|---|
| Edward Andres Rengifo Ramos | Coordinación y repositorio · Scripts y procesos · Sitio web y videos | Crea y administra el repositorio, revisa que los commits cumplan, entrega los enlaces en el campus, escribe los dos scripts en Bash (gráfico y de consola), hace el punto de procesos (incluido el zombi), arma el sitio en GitHub Pages y edita los videos | `README.md`, `plan/`, `scripts/`, `index.md`, `_config.yml`, `sprint-2.md` (secciones de scripts y procesos) |
| Remblan Ernesto Erazo Almanza | Máquinas virtuales y red · Seguridad y usuarios · Docker y Kubernetes | Instala las dos VMs con particionado manual, configura la red, SSH y las instantáneas, crea usuarios, grupos, permisos y firewall, instala Docker Engine, escribe el Dockerfile y el YAML de Kubernetes y publica la imagen en Docker Hub | `sprint-1.md`, `capturas/`, `sprint-2.md` (secciones de usuarios, sudo, firewall, llave SSH y Docker), `docker/`, `kubernetes/`, `sprint-3.md` |

Somos 2 integrantes, así que juntamos los seis roles sugeridos en dos bloques de tres. Si cambiamos de parte durante el proyecto, lo actualizamos aquí con un commit.

## Distribuciones del grupo

| VM gráfica | VM de consola | Imagen base del Dockerfile |
|---|---|---|
| Debian | AlmaLinux | Rocky Linux |

Nombres de las máquinas virtuales: `g04-grafica` y `g04-consola`. La versión elegida de cada distribución y su verificación están en la [ficha de versión](ficha-version.md).

## Fechas de los sprints (Sede Yumbo)

| Sprint | Cierre | Qué entregamos | Responsable principal |
|---|---|---|---|
| 0 · Arranque | viernes 20 de noviembre de 2026, 11:55 p. m. | Repositorio público con la carpeta `plan` | Edward |
| 1 · Montaje | viernes 27 de noviembre de 2026, 11:55 p. m. | Dos VMs, red, SSH e instantáneas; página «Sprint 1» y video de 3 minutos | Remblan |
| 2 · Servicios | viernes 11 de diciembre de 2026, 11:55 p. m. | Usuarios, firewall, scripts, procesos y Docker; página «Sprint 2» y video de 4 minutos | Ambos |
| 3 · Cierre | viernes 18 de diciembre de 2026, 11:55 p. m. | Imagen en Docker Hub, Kubernetes y sitio completo; página «Sprint 3» y video de 5 minutos | Remblan (Docker y Kubernetes) y Edward (sitio) |
| Sustentación | sábado 19 de diciembre de 2026 | Presentación del grupo y prueba individual | Ambos |

## Reglas del grupo

- Cada integrante edita sus propios archivos o carpetas. Si necesita tocar uno del otro, avisa antes por el chat del grupo.
- Cada integrante hace al menos 2 commits por sprint (1, 2 y 3), con un mensaje que diga qué cambió, por ejemplo «agrego la partición /var a sprint-1.md». No usamos mensajes como «update» o «cambios».
- Cada uno aparece en el video de cada sprint, dice su nombre y muestra su parte en los primeros 10 segundos.
- Grabamos los videos el día antes del cierre, con las dos VMs encendidas y el código del sprint guardado en `codigo_sprintN.txt`.
- Si alguien no puede cumplir su parte, lo dice con tiempo y la repartimos. Si alguien deja de participar, lo anotamos aquí con la fecha.
