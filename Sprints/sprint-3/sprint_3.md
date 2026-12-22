# Sprint 3 — Cierre: Dockerfile, Docker Hub y Kubernetes (Grupo 04)

**1er Estudiante:** Rembrandt Ernesto Erazo Almanza (202569906)  
**2do Estudiante:** Edward Andres Rengifo Ramos (202478159)  
**Programa:** Tecnología en Desarrollo de Software (3.er Semestre) – Universidad del Valle (Sede Yumbo)  
**Entorno:** `g04-consola` (AlmaLinux 10.3, `2.6Gi` RAM detectados en `free -h`, 2 CPU; acceso SSH por puerto `2223` en pruebas)  
**Imagen base del Dockerfile:** Rocky Linux 9 (`rockylinux:9`)  
**Código del Sprint 3:** `YN04-LV3N`  
**Comando de sustentación tardía:** `echo "SO-19DIC-M4R8" && hostname && whoami && date`  
**Modalidad:** Entrega tardía (límite: lunes 21 de diciembre de 2026, 11:55 p. m.)

[Volver al inicio](../../index.md)

---

## Resumen de los puntos del Sprint 3

| Punto | Qué se pide | Archivos en el repositorio | Estado |
| :--- | :--- | :--- | :--- |
| **1** | Dockerfile sobre Rocky Linux con `git`, `curl`, editor y compilador, usuario sin permisos de administrador y comentario por instrucción | `docker/Dockerfile` | Completo (evidenciado con `date`) |
| **2** | Contenedor interactivo: `docker run`, `ps`, `exec`, `logs`, `stop`, `rm` e `inspect` | — | Completo (evidenciado con `date`) |
| **3** | Imagen `usuario/nombre:versión` publicada en Docker Hub, `push`, `pull` y README | README en Docker Hub (`cosygamer845/g04-rocky-dev`) | Completo (evidenciado con `date`) |
| **4** | Minikube sin `sudo`, Deployment con 2 réplicas, `exec` en un pod, escalar a 4 y recreación de un pod | `kubernetes/deployment.yaml` | Parcial / Post-mortem CNI (`NotReady`) |
| **5** | Sitio completo: páginas de los tres sprints, cuadro comparativo, conclusiones y declaración de IA | Todo el sitio (`index.md`, `comparativo.md`, `ia.md`, `Sprints/`) | Completo (pendiente enlazar videos finales) |

Cada punto se presenta con **qué hicimos**, **comandos**, **captura** (con el prompt `usuario@g04-consola` y la fecha `date`) y **qué significa**.

---

## Punto 0 — Código del Sprint 3 en las VMs (`YN04-LV3N`)

- **Qué hicimos:** Registramos el código oficial del Grupo 04 (`YN04-LV3N`) en `/home/cosyweb/codigo_sprint3.txt` en la VM de consola y verificamos su lectura, permisos y hora del sistema (`date`), incluyendo el acceso por SSH al puerto `2223` desde el host.
- **Comandos:**

```bash
echo "YN04-LV3N" > ~/codigo_sprint3.txt && ls -la ~/codigo_sprint3.txt && cat ~/codigo_sprint3.txt && date
```

- **Captura:** ![Código YN04-LV3N en consola](../../Evidencias/sprint-3/s3-00-consola-codigo-YN04-LV3N.png)
- **Qué significa:** Comprueba que la evidencia del Sprint 3 se generó sobre la máquina virtual asignada al Grupo 04 con el código vigente publicado por el docente.

---

## Punto 1 — Dockerfile

- **Qué hicimos:** Construimos la imagen `g04-rocky-dev:1.0` partiendo de `rockylinux:9`. Con `dnf` actualizamos el sistema, instalamos `git`, `curl`, `nano` y `gcc`, y limpiamos la caché. Creamos el usuario sin privilegios `appuser` con `WORKDIR /home/appuser` y comentamos cada instrucción del `Dockerfile`. Además verificamos la memoria disponible del host (`free -h`) y el estado inicial de Docker (`docker ps`).
- **Archivo:** `docker/Dockerfile`
- **Comandos:**

```bash
date && free -h && docker ps
cd ~/sprint3 && date && docker build --network=host -t g04-rocky-dev:1.0 . && docker images
```

- **Capturas:**
  - ![RAM disponible y estado inicial de Docker](../../Evidencias/sprint-3/s3-01-consola-ram-docker.jpeg)
  - ![Dockerfile comentado, build y docker images](../../Evidencias/sprint-3/s3-02-dockerfile-build-images.jpeg)
- **Qué significa:** Garantiza una imagen reproducible y segura bajo el principio de menor privilegio (`appuser` en lugar de `root`) con todas las herramientas de desarrollo requeridas. La captura de `free -h` también evidencia `2.6Gi` de RAM total en la VM (por debajo de los 3 GB recomendados para Kubernetes en la guía).

---

## Punto 2 — Contenedor

- **Qué hicimos:** Levantamos el contenedor `cosy-s3` con `sleep infinity`, validamos su ejecución con `ps`, ejecutamos comandos internos con `exec` para verificar el usuario (`appuser`) y la herramienta (`git version 2.52.1`), consultamos sus `logs`, inspeccionamos sus metadatos con `inspect`, lo detuvimos con `stop` y lo eliminamos con `rm`.
- **Comandos:**

```bash
date && docker run -itd --name cosy-s3 g04-rocky-dev:1.0 sleep infinity && docker ps && docker exec cosy-s3 whoami && docker exec cosy-s3 git --version && docker logs cosy-s3 && docker inspect --format='{{.Name}} {{.State.Status}} {{.Config.User}}' cosy-s3 && docker stop cosy-s3 && docker rm cosy-s3
```

- **Captura:** ![Ciclo de vida completo del contenedor cosy-s3](../../Evidencias/sprint-3/s3-03-docker-ciclo-contenedor.jpeg)
- **Qué significa cada comando:**
  - `docker run`: crea e inicia el contenedor a partir de la imagen `g04-rocky-dev:1.0`.
  - `docker ps`: lista los contenedores activos con su estado y comando.
  - `docker exec`: ejecuta procesos dentro del contenedor en ejecución (`whoami` y `git --version`).
  - `docker logs`: muestra la salida estándar/error registrada por el contenedor.
  - `docker inspect`: devuelve metadatos internos de configuración (nombre, estado y usuario).
  - `docker stop`: envía la señal para detener el contenedor ordenadamente.
  - `docker rm`: elimina el contenedor detenido y libera recursos.

---

## Punto 3 — Docker Hub

- **Qué hicimos:** Etiquetamos la imagen local como `cosygamer845/g04-rocky-dev:1.0`, la publicamos en Docker Hub con `docker push`, eliminamos la etiqueta local con `docker rmi`, la descargamos nuevamente con `docker pull` y verificamos su presencia con `docker images`.
- **URL pública de la imagen:** `https://hub.docker.com/r/cosygamer845/g04-rocky-dev`
- **Comandos:**

```bash
USER_DH=cosygamer845 && date && docker tag g04-rocky-dev:1.0 ${USER_DH}/g04-rocky-dev:1.0 && docker push ${USER_DH}/g04-rocky-dev:1.0 && docker rmi ${USER_DH}/g04-rocky-dev:1.0 && docker pull ${USER_DH}/g04-rocky-dev:1.0 && docker images
```

- **Captura:** ![Etiquetado, push, rmi y pull desde Docker Hub](../../Evidencias/sprint-3/s3-04-dockerhub-push-pull.jpeg)
- **README de la imagen (en Docker Hub):**
  - **Grupo:** Grupo 04 (`YN04-LV3N`) — Universidad del Valle (Sede Yumbo).
  - **Distribución base:** `rockylinux:9`.
  - **Herramientas instaladas:** `git`, `curl`, `nano`, `gcc` y usuario no privilegiado `appuser`.
  - **Comando de ejecución:** `docker run --rm -it cosygamer845/g04-rocky-dev:1.0 /bin/bash`
- **Qué significa:** Demuestra que la imagen quedó disponible públicamente en el registro remoto y puede recuperarse íntegra por su digest `sha256` tras borrarla en local.

---

## Punto 4 — Kubernetes con Minikube (y post-mortem técnico)

- **Qué hicimos:** Configuramos Minikube sin `sudo` usando `MINIKUBE_HOME=/var/lib/minikube-cosy` (debido a la restricción de espacio en `/home`), creamos el manifiesto `deployment.yaml` con 2 réplicas de `cosygamer845/g04-rocky-dev:1.0` y `command: ["sleep", "infinity"]`, lo aplicamos (`deployment.apps/g04-rocky-deploy created`) y documentamos el diagnóstico completo de red/CNI que mantuvo el nodo en `NotReady`, bloqueando `kubectl exec`, el escalado a 4 réplicas y la recreación en vivo.
- **Archivo:** `kubernetes/deployment.yaml`
- **Comandos** (con usuario normal, sin `sudo`):

```bash
alias kubectl='minikube kubectl --'
date && minikube kubectl -- get nodes
cat <<'EOF' > ~/sprint3/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: g04-rocky-deploy
spec:
  replicas: 2
  selector:
    matchLabels:
      app: g04-rocky
  template:
    metadata:
      labels:
        app: g04-rocky
    spec:
      containers:
        - name: rocky-app
          image: cosygamer845/g04-rocky-dev:1.0
          command: ["sleep", "infinity"]
EOF
date && minikube kubectl -- apply -f ~/sprint3/deployment.yaml && minikube kubectl -- get pods -o wide
```

- **Capturas:**
  - ![Arranque inicial de Minikube y error INVALID_ZONE](../../Evidencias/sprint-3/s3-05-minikube-start-nodes.jpeg)
  - ![ImagePullBackOff en kindnet por timeout DNS](../../Evidencias/sprint-3/s3-05b-minikube-kindnet-imagepullbackoff.jpeg)
  - ![CNI no inicializado con MINIKUBE_HOME en /var](../../Evidencias/sprint-3/s3-05c-k8s-cni-not-initialized.jpeg)
  - ![Gateway 172.17.0.1 y reinicios de kindnet-89bgm](../../Evidencias/sprint-3/s3-05d-minikube-gateway-kindnet-restarts.png)
  - ![Estado unchanged del Deployment y kube-system](../../Evidencias/sprint-3/s3-06-k8s-deploy-pods.jpeg)
  - ![Manifiesto deployment.yaml aplicado y pods en Pending](../../Evidencias/sprint-3/s3-06-k8s-deploy-pods.png.jpeg)
- **Quién recrea el pod:** En operación normal, el controlador **ReplicaSet** (administrado por `kube-controller-manager`) detecta cuando el número de pods activos cae por debajo de `replicas` y ordena crear un pod de reemplazo. En nuestro entorno, los pods permanecieron en `Pending` porque el nodo no salió de `NotReady`.
- **Qué significa (causa raíz):**
  1. Al crear la red de Minikube sobre Docker apareció `INVALID_ZONE: docker` (`firewalld`).
  2. El pod `kindnet-6vfrh` falló con `ImagePullBackOff` por timeouts DNS UDP hacia `200.21.200.80:53` al consultar `registry-1.docker.io`.
  3. Aunque se inyectó la imagen `kindnetd` manualmente en `containerd` y se verificó el gateway `172.17.0.1`, `kindnet-89bgm` acumuló 4 reinicios y `coredns` / `storage-provisioner` quedaron en `Pending`, manteniendo `NetworkPluginNotReady: cni plugin not initialized`.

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

## Código del sprint y videos

- **Código del Sprint 3:** `codigo_sprint3.txt` en el home del usuario principal de `g04-consola` (`YN04-LV3N`), mostrado con `cat` y `date` en `s3-00-consola-codigo-YN04-LV3N.png`.
- **Video del Sprint 3 (máximo 5 minutos):** _(enlazar URL de YouTube público o no listado)_
- **Video de sustentación tardía (máximo 2 minutos, comando `SO-19DIC-M4R8`):** _(enlazar URL de YouTube público o no listado)_

[Volver al inicio](../../index.md)
