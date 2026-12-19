# Sprint 3 — Cierre: Dockerfile, Docker Hub y Kubernetes (Grupo 04)

**1er Estudiante:** Rembrandt Ernesto Erazo Almanza (202569906)  
**2do Estudiante:** Edward Andres Rengifo Ramos (202478159)  
**Programa:** Tecnología en Desarrollo de Software (3.er Semestre) – Universidad del Valle (Sede Yumbo)  
**Entorno:** `g04-consola` (AlmaLinux 10.3, 3 GB de RAM y 2 CPU para Kubernetes)  
**Imagen base del Dockerfile:** Rocky Linux 10 (`rockylinux/rockylinux:10`)

[Volver al inicio](../../index.md)

---

## Resumen de los puntos del Sprint 3

| Punto | Qué se pide | Archivos en el repositorio | Estado |
| :--- | :--- | :--- | :--- |
| **1** | Dockerfile sobre Rocky Linux con git, curl, un editor y un compilador, un usuario sin permisos de administrador y un comentario por instrucción | `docker/Dockerfile` | Pendiente |
| **2** | Contenedor interactivo: `docker run`, `ps`, `exec`, `logs`, `stop`, `rm` e `inspect` | — | Pendiente |
| **3** | Imagen `usuario/nombre:versión` publicada en Docker Hub, `push`, `pull` y README | — | Pendiente |
| **4** | Minikube sin sudo, Deployment con 2 réplicas, `exec` en un pod, escalar a 4 y recreación de un pod | `kubernetes/deployment.yaml` | Pendiente |
| **5** | Sitio completo: páginas de los tres sprints, cuadro comparativo, conclusiones y declaración de IA | Todo el sitio | En curso |

Cada punto se presenta igual: **qué hicimos**, **comandos**, **captura** (con el prompt `usuario@g04-consola` y la fecha `date`) y **qué significa**.

---

## Punto 1 — Dockerfile

- **Qué hicimos:** _(pendiente)_
- **Archivo:** `docker/Dockerfile`
- **Comandos:**

```bash
date; docker build -t so-g04:1.0 .
date; docker images
```

- **Captura:** _(pendiente: `docker build` y `docker images`)_
- **Qué significa:** _(pendiente)_

---

## Punto 2 — Contenedor

- **Qué hicimos:** _(pendiente)_
- **Comandos:**

```bash
date; docker run -it --name c-g04 so-g04:1.0
date; docker ps -a
date; docker exec -it c-g04 bash
date; docker logs c-g04
date; docker stop c-g04
date; docker inspect c-g04
date; docker rm c-g04
```

- **Capturas:** _(pendiente: una por comando)_
- **Qué significa cada comando:** _(pendiente: una explicación breve por comando)_

---

## Punto 3 — Docker Hub

- **Qué hicimos:** _(pendiente)_
- **URL pública de la imagen:** _(pendiente)_
- **Comandos:**

```bash
date; docker login
date; docker tag so-g04:1.0 USUARIO/so-g04:1.0
date; docker push USUARIO/so-g04:1.0
date; docker rmi USUARIO/so-g04:1.0 so-g04:1.0
date; docker images
date; docker pull USUARIO/so-g04:1.0
```

- **Capturas:** _(pendiente: el push, la página pública en Docker Hub, el pull y el README)_
- **README de la imagen:** nombre del grupo, distribución base, herramientas y el comando `docker run`. _(pendiente)_
- **Qué significa:** _(pendiente)_

---

## Punto 4 — Kubernetes con Minikube

- **Qué hicimos:** _(pendiente)_
- **Archivo:** `kubernetes/deployment.yaml`
- **Comandos** (con el usuario normal, sin `sudo`):

```bash
date; minikube start --driver=docker
date; kubectl get nodes
date; kubectl apply -f deployment.yaml
date; kubectl get pods -o wide
kubectl exec -it NOMBRE-DEL-POD -- bash
  date; git --version; whoami
date; kubectl scale deployment NOMBRE --replicas=4
date; kubectl get pods
date; kubectl delete pod NOMBRE-DE-UN-POD
date; kubectl get pods
```

- **Capturas:** _(pendiente: `get nodes`, `get pods -o wide`, `git --version` y `whoami` dentro del pod, `get pods` antes y después de borrar el pod)_
- **Quién recrea el pod:** _(pendiente)_
- **Qué significa:** _(pendiente)_

---

## Punto 5 — Sitio web completo

| Contenido mínimo | Dónde está |
| :--- | :--- |
| Portada con el objetivo, los integrantes y lo que hizo cada uno | [Inicio](../../index.md) |
| Distribuciones elegidas, con la versión y la ficha de verificación | [Ficha de versión](../../plan/ficha-version.md) |
| Una página por sprint | [Sprint 1](../sprint-1/sprint-1.md) · [Sprint 2](../sprint-2/sprint_2.md) · Sprint 3 (esta página) |
| Cuadro comparativo del instalador (mínimo 6 filas) | [Cuadro comparativo](../../comparativo.md) |
| Conclusiones: un párrafo por integrante | [Inicio · Conclusiones](../../index.md#conclusiones) |
| Declaración de uso de inteligencia artificial y enlace al repositorio | [Declaración de IA](../../ia.md) · [Repositorio](https://github.com/Iandrez/so-proyecto-g04) |

---

## Código del sprint y video

- **Código del Sprint 3:** `codigo_sprint3.txt` en el home del usuario principal de las dos VMs, mostrado con `cat` y `date`. _(pendiente)_
- **Enlace de video (máximo 5 minutos):** _(pendiente)_

[Volver al inicio](../../index.md)
