# Proyecto Final · Sistemas Operativos 750001C

Grupo 04 · Universidad del Valle, Sede Yumbo (noche) · Semestre 2026-2 · Docente: Mg. José Alexander Castañeda Muñoz

## Objetivo

Montar dos máquinas virtuales con Linux en VirtualBox, configurarlas, publicar en Docker Hub una imagen propia, desplegarla en Kubernetes y documentar el proceso en este sitio.

## Integrantes y lo que hizo cada uno

| Integrante | Parte del proyecto |
|---|---|
| Edward Andres Rengifo Ramos | Coordinación y repositorio · Scripts y procesos · Sitio web y videos |
| Remblan Ernesto Erazo Almanza | Máquinas virtuales y red · Seguridad y usuarios · Docker y Kubernetes |

El reparto completo, con los archivos de cada uno y las fechas, está en el [plan de trabajo](plan/plan-de-trabajo.md).

## Distribuciones del grupo

| VM gráfica (`g04-grafica`) | VM de consola (`g04-consola`) | Imagen base del Dockerfile |
|---|---|---|
| Debian 13 | AlmaLinux 10.3 | Rocky Linux 10 (`rockylinux/rockylinux:10`) |

La versión elegida de cada distribución y su verificación están en la [ficha de versión](plan/ficha-version.md).

## Páginas del proyecto

| Página | Estado |
|---|---|
| Sprint 0 · Arranque: [plan de trabajo](plan/plan-de-trabajo.md) y [ficha de versión](plan/ficha-version.md) | Entregado |
| [Sprint 1 · Montaje](Sprints/sprint-1/sprint-1.md) | Entregado |
| [Sprint 2 · Servicios](Sprints/sprint-2/sprint_2.md) | Entregado |
| [Sprint 3 · Cierre](Sprints/sprint-3/sprint_3.md) | En curso |
| [Cuadro comparativo del instalador](comparativo.md) | Publicado |
| [Declaración de uso de inteligencia artificial](ia.md) | Publicado |

## Conclusiones

Un párrafo por integrante, con su nombre, de 4 a 6 líneas: qué aprendió, una dificultad con su solución y qué haría distinto. Cada integrante escribe el suyo.

### Edward Andres Rengifo Ramos

Con este proyecto aprendí a gestionar versiones con Git y publicar en GitHub Pages, comprendí la diferencia entre la red NAT y la solo-anfitrión para conectar las VMs por SSH, y aprendí a identificar los estados R, S, T y Z (zombi) de los procesos en Linux. Una dificultad importante fue que la interfaz enp0s8 estaba caída sin dhclient, lo que resolvimos levantándola manualmente y asignándole la IP con ip addr add. Si lo volviera a hacer, planificaría mejor las pruebas de red y revisaría las reglas de entrega desde el inicio para ahorrar tiempo.

### Remblan Ernesto Erazo Almanza

_(pendiente)_

## Repositorio

[github.com/Iandrez/so-proyecto-g04](https://github.com/Iandrez/so-proyecto-g04)
