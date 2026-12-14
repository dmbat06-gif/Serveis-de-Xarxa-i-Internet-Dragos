# M0375 · Servicios en Red — Actividad Docker 1

**Manipulando los básicos de Docker por línea de comandos**

**Alumno:** Dragos  
**Ciclo:** CFGS ASIX — Modalidad presencial

---

## Índice

- [Entorno de trabajo](#entorno-de-trabajo)
- [Instalación de Docker](#instalación-de-docker)
- [Parte práctica 1 – Comandos básicos](#parte-práctica-1--comandos-básicos)
- [Parte práctica 2 – Nginx y publicación de puertos](#parte-práctica-2--nginx-y-publicación-de-puertos)
- [Webgrafía](#webgrafía)

---

## Entorno de trabajo

| Elemento | Valor |
|---|---|
| Hipervisor | VirtualBox |
| Sistema operativo de la VM | Debian 13 (trixie), kernel 6.12 |
| Hostname | `dragos-docker` |
| Adaptador 1 (`enp0s3`) | NAT de VirtualBox — `10.0.2.15` (acceso por SSH con reenvío `127.0.0.1:2222 → 22`) |
| Adaptador 2 (`enp0s8`) | Red interna del laboratorio (servidor maestro) — `192.168.6.123/24` |
| Interfaz de Docker (`docker0`) | `172.17.0.1/16` |

> El enunciado pide Ubuntu, pero la práctica se ha hecho sobre **Debian 13**. Docker y todos sus comandos funcionan igual; solo cambia el repositorio usado en la instalación.

---

## Instalación de Docker

Instalación desde el repositorio oficial de Docker para Debian:

```bash
sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Usar Docker sin sudo
sudo usermod -aG docker $USER
newgrp docker

# Comprobación
docker run hello-world
```

> **Nota:** el primer intento se hizo con el repositorio de Ubuntu y `apt` devolvió `404 Not Found` para `ubuntu trixie Release`, porque *trixie* es una versión de Debian. Se solucionó cambiando `linux/ubuntu` por `linux/debian` en la URL del repositorio.

---

## Parte práctica 1 – Comandos básicos

### 1. ¿Qué es Docker y cuál es su principal función en el ámbito de la virtualización de aplicaciones?

Docker es una plataforma de código abierto que permite **empaquetar una aplicación junto con todas sus dependencias** (librerías, binarios, configuración y variables de entorno) en una unidad estándar llamada **contenedor**, que se ejecuta igual en cualquier equipo que tenga Docker.

Su función principal es la **virtualización a nivel de sistema operativo**. A diferencia de un hipervisor (VirtualBox, VMware, Proxmox), Docker no emula hardware ni arranca un sistema operativo invitado: todos los contenedores comparten el **kernel del host** y se aíslan con dos mecanismos del kernel Linux:

- **Namespaces**: cada contenedor tiene su propia vista de procesos (PID), red, puntos de montaje, hostname, usuarios e IPC.
- **cgroups**: limitan y contabilizan los recursos de cada contenedor (CPU, memoria, E/S).

Docker usa una arquitectura **cliente-servidor**: el cliente `docker` envía órdenes por una API REST al demonio **dockerd**, que gestiona imágenes, contenedores, redes y volúmenes. Las imágenes se descargan de un **registro**, normalmente Docker Hub.

### 2. ¿Cuáles son las principales ventajas de utilizar contenedores Docker en comparación con otras formas de virtualización?

- **Ligereza**: no incluyen un sistema operativo completo; una imagen ocupa megas, no gigas.
- **Arranque casi instantáneo**: solo se lanza un proceso, no un SO entero.
- **Mayor densidad**: en el mismo hardware caben muchos más contenedores que VMs.
- **Portabilidad**: lo que funciona en desarrollo funciona igual en producción.
- **Reutilización por capas**: las capas de las imágenes se comparten y se cachean.
- **Infraestructura como código**: `Dockerfile` y `docker-compose.yml` describen el entorno de forma reproducible y versionable.
- **Escalabilidad y orquestación**: Docker Compose, Swarm o Kubernetes; encaja en CI/CD.

Como contrapartida, el **aislamiento es menor** que en una VM (el kernel es compartido) y no se puede ejecutar un contenedor que necesite un kernel distinto al del host.

### 3. ¿Cómo se crea un contenedor en Docker y cuáles son los elementos clave en la definición de su entorno y configuración?

Un contenedor se crea **a partir de una imagen**, normalmente con `docker run`, que equivale a `docker create` + `docker start`. Si la imagen no está en local, Docker la descarga del registro.

```bash
docker run -d --name web -p 8080:80 -e TZ=Europe/Madrid \
  -v /home/dragos/web:/usr/share/nginx/html --restart unless-stopped nginx:latest
```

Elementos clave:

| Elemento | Opción | Función |
|---|---|---|
| Imagen y etiqueta | `nginx:latest` | Sistema de ficheros y software de partida |
| Nombre | `--name` | Identificador legible (si no, Docker genera uno aleatorio) |
| Modo | `-d` / `-it` | Segundo plano o interactivo |
| Puertos | `-p host:contenedor` | Publicar servicios hacia fuera |
| Volúmenes | `-v` | Persistencia y compartición con el host |
| Variables de entorno | `-e` | Configuración sin modificar la imagen |
| Red | `--network` | bridge, host, none o red propia |
| Reinicio y recursos | `--restart`, `--memory`, `--cpus` | Política de reinicio y límites |
| Comando | al final de `docker run` | Sustituye al CMD de la imagen |

De forma declarativa, la imagen se define con un **Dockerfile** y los contenedores con **docker-compose.yml**.

### 4. ¿Cuál es la diferencia entre una imagen y un contenedor en Docker, y cómo se relacionan entre sí?

- Una **imagen** es una plantilla de **solo lectura** formada por capas (SO base, paquetes, aplicación y metadatos). Es el "molde".
- Un **contenedor** es una **instancia en ejecución** de una imagen, con una **capa de escritura** propia encima.

La relación es como **clase y objeto**: de una imagen se pueden crear muchos contenedores. Por eso:

- Al borrar un contenedor se pierde su capa de escritura (salvo volúmenes o `docker commit`).
- No se puede borrar una imagen mientras un contenedor, aunque esté parado, la use.

### 5. Lista las principales funciones de gestión de imágenes y explica brevemente qué hace cada una

| Comando | Qué hace |
|---|---|
| `docker images` / `docker image ls` | Lista las imágenes locales |
| `docker pull` | Descarga una imagen de un registro |
| `docker push` | Sube una imagen a un registro |
| `docker build -t nombre:tag .` | Construye una imagen desde un Dockerfile |
| `docker rmi` / `docker image rm` | Elimina imágenes |
| `docker tag` | Crea una nueva etiqueta para una imagen |
| `docker history` | Muestra las capas de la imagen |
| `docker image inspect` | Muestra los metadatos en JSON |
| `docker search` | Busca imágenes en Docker Hub |
| `docker commit` | Crea una imagen a partir de un contenedor |
| `docker save` / `docker load` | Exporta e importa imágenes en `.tar` |
| `docker image prune` | Elimina imágenes sin uso |

### 6. Lista las principales funciones de gestión de contenedores y explica brevemente qué hace cada una

| Comando | Qué hace |
|---|---|
| `docker run` | Crea y arranca un contenedor nuevo |
| `docker create` | Crea el contenedor sin arrancarlo |
| `docker start` / `stop` / `restart` | Arranca, detiene de forma ordenada o reinicia |
| `docker kill` | Detiene inmediatamente (SIGKILL) |
| `docker pause` / `unpause` | Congela y descongela sus procesos |
| `docker ps` (`-a`) | Lista contenedores (en marcha / todos) |
| `docker rm` | Elimina contenedores |
| `docker exec -it` | Ejecuta un comando dentro de un contenedor en marcha |
| `docker attach` | Se conecta al proceso principal |
| `docker logs` | Muestra la salida estándar y de error |
| `docker inspect` | Configuración de bajo nivel en JSON |
| `docker cp` | Copia ficheros entre host y contenedor |
| `docker rename` | Cambia el nombre |
| `docker stats` / `docker top` | Consumo de recursos / procesos internos |
| `docker container prune` | Elimina los contenedores detenidos |

---

### Ejecución de comandos

#### 1. `docker info`

Muestra información **global del demonio Docker** (no de un contenedor concreto). Está dividida en dos bloques:

**Client** — versión del cliente (**Docker Engine – Community 29.10.2**), contexto (`default`) y los plugins instalados: **buildx v0.39.1** (construcción de imágenes) y **compose v5.8.1** (Docker Compose).

**Server** — estado y configuración del demonio:

| Campo | Valor en mi equipo | Significado |
|---|---|---|
| Containers | 2 (1 running, 0 paused, 1 stopped) | Contenedores existentes y su estado |
| Images | 2 | Imágenes descargadas en local |
| Server Version | 29.10.2 | Versión del demonio dockerd |
| Storage Driver | overlayfs (`io.containerd.snapshotter.v1`) | Cómo se apilan las capas de las imágenes; usa el *snapshotter* de containerd |
| Logging Driver | json-file | Los logs de los contenedores se guardan en ficheros JSON |
| Cgroup Driver / Version | systemd / 2 | Gestión de recursos con cgroups v2 a través de systemd |
| Plugins | Volume: local · Network: bridge, host, ipvlan, macvlan, null, overlay | Drivers de volúmenes, redes y logs disponibles |
| Swarm | inactive | El modo clúster no está activado |
| Runtimes | runc (por defecto) | Programa que crea realmente los contenedores |
| Security Options | apparmor, seccomp, cgroupns | Mecanismos de seguridad aplicados a los contenedores |
| Kernel / SO | 6.12.121+deb13-amd64 / Debian 13 (trixie) | Sistema del host |
| CPUs / Memoria | 1 / 1.928 GiB | Recursos de la VM |
| Docker Root Dir | /var/lib/docker | Donde Docker guarda imágenes, contenedores y volúmenes |
| Firewall Backend | iptables (con `docker-proxy`) | Cómo Docker crea las reglas para publicar puertos |

Es el primer comando para comprobar que el demonio funciona y ver cómo está configurado.

<a id="foto-1"></a>
![Foto 1 - docker info](img/foto1docker2.png)

#### 2. `docker version`

Muestra la versión del **cliente** y del **servidor** por separado. En mi equipo ambos son **Docker Engine – Community 29.10.2**, con **API 1.57** (el servidor acepta clientes desde la API 1.40), compilados con **Go 1.27.5** para `linux/amd64`.

En el bloque del servidor aparecen también los componentes que ejecutan los contenedores por debajo de Docker:

- **containerd 2.4.3**: gestiona el ciclo de vida de los contenedores (descarga de imágenes, almacenamiento, ejecución).
- **runc 1.5.3**: crea el contenedor aplicando namespaces y cgroups del kernel.
- **docker-init 0.19.0**: pequeño proceso init que puede hacer de PID 1 dentro del contenedor y recoger procesos zombi.

Sirve para verificar la instalación y la compatibilidad entre cliente y demonio.

<a id="foto-2"></a>
![Foto 2 - docker version](img/foto2docker2.png)

#### 3. `docker run debian /bin/echo "Hola Mundo"`

1. Busca la imagen `debian:latest` en local; la primera vez no la encuentra (`Unable to find image 'debian:latest' locally`) y la **descarga de Docker Hub**.
2. **Crea un contenedor** a partir de ella, con un nombre aleatorio.
3. Ejecuta `/bin/echo "Hola Mundo"`, que imprime el texto por pantalla.
4. Como el proceso principal termina, **el contenedor se detiene** y queda en estado `Exited (0)`.

Un contenedor solo "vive" mientras su proceso principal está en marcha. Si se repite el comando, no se descarga nada (la imagen ya está en caché), pero se crea **otro contenedor nuevo**.

#### 4. `docker --help`

Muestra la **ayuda general**: la sintaxis (`docker [OPTIONS] COMMAND`), las opciones globales, los comandos más comunes (`run`, `exec`, `ps`, `build`, `pull`…), los **comandos de gestión** agrupados por objeto (`container`, `image`, `network`, `volume`, `system`…) y la indicación de usar `docker COMANDO --help` para la ayuda de un comando concreto.

> En el enunciado aparece `–help` con guion largo tipográfico; en la terminal hay que escribir **dos guiones** (`--help`).

#### 5. `docker history id`

Muestra el **historial de capas de una imagen** (se usa el ID de una imagen, obtenido con `docker images`, no el de un contenedor). Por cada capa: ID, fecha de creación, **instrucción del Dockerfile que la generó** (`CREATED BY`), tamaño y comentario. Permite ver cómo se construyó la imagen y qué capas ocupan más espacio.

#### 6. `docker inspect id`

Devuelve en **JSON toda la información de bajo nivel** de un objeto (contenedor, imagen, red o volumen). Sobre un contenedor muestra: ID completo y fecha de creación; `State` (estado, código de salida, hora de inicio y fin); imagen de origen; `Config` (variables de entorno, comando, entrypoint); `HostConfig` (puertos publicados, política de reinicio); `Mounts`; y `NetworkSettings` (red, IP, gateway, MAC). Se puede filtrar un campo con `--format`, por ejemplo `docker inspect --format '{{.State.Status}}' <ID>`.

#### 7. `docker rmi debian`

Intenta borrar la imagen `debian`. Como existe un contenedor creado a partir de ella (aunque esté detenido), Docker lo impide:

```text
Error response from daemon: conflict: unable to delete debian:latest (must be forced) - container 5c2f3589e35e is using its referenced image 3cda3ca472ce
```

Para borrarla hay que eliminar antes el contenedor (`docker rm 5c2f3589e35e`) o forzarlo con `docker rmi -f debian`. Al borrarse aparecen las líneas `Untagged` (se quita la etiqueta) y `Deleted` (se eliminan las capas).

#### 8. `docker ps (-a -l)`

- `docker ps`: lista solo los contenedores **en ejecución**.
- `docker ps -a`: lista **todos** los contenedores, incluidos los detenidos.
- `docker ps -l`: muestra solo el **último contenedor creado**, esté en marcha o no.

En la captura, `docker ps` muestra el contenedor de Nginx en ejecución: ID `110d41d2beb7`, imagen `nginx`, comando `"/docker-entrypoint.…"`, estado **Up 3 minutes**, puertos `0.0.0.0:83->80/tcp, [::]:83->80/tcp` y nombre aleatorio `eager_wiles`. Los contenedores detenidos (como el de `hello-world`) no aparecen; para verlos hay que usar `-a`.

<a id="foto-3"></a>
![Foto 3 - docker ps](img/foto3docker2.png)

---

## Parte práctica 2 – Nginx y publicación de puertos

```bash
docker run -d -p 83:80 nginx
```

### Acceso desde el PC: túnel SSH

La VM tiene dos adaptadores: `enp0s3` (NAT de VirtualBox, `10.0.2.15`) y `enp0s8` (red interna del laboratorio, `192.168.6.123`). El PC físico no está en ninguna de esas redes; solo llega a la VM por SSH a través del reenvío de puertos de la NAT (`127.0.0.1:2222 → 22`). Por eso, al abrir `http://192.168.6.123:83` en el navegador, la página no cargaba.

La solución es un **túnel SSH local**, que lleva un puerto del PC hasta un puerto de la VM a través de la conexión SSH:

```powershell
ssh -p 2222 -L 8083:localhost:83 -L 9443:localhost:9443 dragos@127.0.0.1
```

Recorrido completo de una petición:

```text
Navegador PC → localhost:8083 ──túnel SSH──▶ VM localhost:83 ──NAT de Docker──▶ contenedor 172.17.0.2:80
```

### 1. ¿Qué es la exposición de puertos?

Los contenedores están en una red interna y aislada de Docker (la red **bridge**, interfaz `docker0`, `172.17.0.0/16`), por lo que sus servicios no son accesibles desde fuera del host. **Publicar un puerto** consiste en **mapear un puerto del host a un puerto del contenedor**, de forma que el tráfico que llega al host por ese puerto se redirige al servicio del contenedor. Docker lo implementa con reglas de NAT (DNAT) en el cortafuegos del host (en mi equipo, *Firewall Backend: iptables*) y con el proceso `docker-proxy` para las conexiones locales.

- `EXPOSE` (en el Dockerfile): solo documenta en qué puerto escucha la aplicación; no publica nada.
- `-p host:contenedor`: publica el puerto de forma explícita.
- `-P`: publica todos los puertos declarados con `EXPOSE` en puertos aleatorios del host.

### 2. ¿Qué puerto corresponde a tu equipo (físico) y cuál al contenedor?

El formato es `-p puerto_host:puerto_contenedor`:

- **83** → puerto del **equipo** que ejecuta Docker (la VM `dragos-docker`).
- **80** → puerto del **contenedor**, donde escucha Nginx.

En mi laboratorio el PC físico no llega directamente a la VM, así que se añade un tercer puerto: el **8083 del PC**, que el túnel SSH lleva al 83 de la VM.

### 3. ¿Qué ejecuta este comando?

- Si `nginx:latest` no está en local, la **descarga** de Docker Hub.
- **Crea y arranca** un contenedor de Nginx.
- `-d` (*detached*): lo ejecuta en segundo plano y devuelve el ID largo del contenedor (`110d41d2beb7…`).
- `-p 83:80`: publica el puerto 80 del contenedor en el 83 del host, en todas las interfaces (`0.0.0.0` y `[::]`).
- Como no se usa `--name`, Docker le asigna un nombre aleatorio: **`eager_wiles`**.

El proceso principal es el servidor Nginx en primer plano, por eso el contenedor se queda en marcha (a diferencia del ejemplo de debian con `echo`, que termina al momento).

### 4. Verifica en el navegador el servidor web del contenedor. ¿Qué puerto utilizas?

Desde el navegador del PC se accede a **http://localhost:8083** (puerto del túnel), que llega al **puerto 83** publicado por Docker en la VM. Aparece la página **"Welcome to nginx!"**. Nunca se usa el 80, porque ese puerto solo existe dentro del contenedor.

En la misma captura, el `ip a` de la VM muestra dos cambios respecto a antes de arrancar el contenedor:

- `docker0` pasa a estado **UP** (antes estaba *DOWN* porque no tenía ningún contenedor conectado).
- Aparece una nueva interfaz **`vethcb7c23d@if2`** con `master docker0`: es el extremo en el host del **par veth** que conecta el contenedor con el puente `docker0`. El otro extremo es la `eth0` del contenedor.

<a id="foto-1-docker2"></a>
![Foto 1 Parte 2 - Welcome to nginx y ip a](img/foto1docker2.png)

### Ejecución de comandos

#### 1. `docker logs id`

Muestra la **salida estándar y de error** del proceso principal. La imagen oficial de Nginx redirige `access.log` a stdout y `error.log` a stderr, así que aparece una línea por cada petición HTTP: IP del cliente, fecha, petición, código de respuesta, tamaño y navegador (`Chrome/158.0.0.0` en Windows).

Dos detalles que se ven en mis logs:

- La IP del cliente es **`172.17.0.1`**, el gateway de `docker0`, y no la del PC: las peticiones entran por el túnel SSH a `localhost` de la VM y Docker las reenvía al contenedor desde el host.
- Hay muchas peticiones a `/hybridaction/zybTrackerStatisticsAction` con respuesta **404**. No las genera Nginx ni Docker, sino una **extensión del navegador** del PC del aula que inyecta un script de seguimiento. Nginx no tiene ese fichero, por eso registra el error `open() … failed (2: No such file or directory)`.

#### 2. `docker inspect id`

Devuelve el JSON completo del contenedor. Filtrando la parte de red:

```bash
docker inspect 110d41d2beb7 | grep -A5 -E '"Ports"|"IPAddress"'
```

| Campo | Valor | Significado |
|---|---|---|
| `Ports` | `"80/tcp"` → `HostIp "0.0.0.0"`, `HostPort "83"` | El 80 del contenedor está publicado en el 83 de todas las interfaces del host |
| `IPAddress` | `172.17.0.2` | IP del contenedor en la red bridge |
| `IPPrefixLen` | `16` | Máscara /16 (red `172.17.0.0/16`) |
| `MacAddress` | `fe:17:69:fc:4d:b5` | MAC de la `eth0` del contenedor |

#### 3. `docker ps`

Muestra el contenedor en marcha: ID `110d41d2beb7`, imagen `nginx`, comando `"/docker-entrypoint.…"`, creado hace 56 minutos, **Up 45 minutes**, puertos `0.0.0.0:83->80/tcp, [::]:83->80/tcp` y nombre `eager_wiles`.

#### 4. `docker stop id`

Detiene el contenedor de forma ordenada: envía la señal de parada al proceso principal (la imagen de Nginx define `STOPSIGNAL SIGQUIT`, que hace un apagado limpio) y, si no terminara en 10 segundos, enviaría `SIGKILL`. El comando devuelve el ID del contenedor.

Al refrescar el navegador aparece **"No se puede acceder a este sitio web – ERR_CONNECTION_RESET"**: el túnel SSH sigue abierto, pero en el puerto 83 de la VM ya no hay nada escuchando, así que la conexión se corta. El contenedor **no se borra**: queda detenido con su configuración y datos.

<a id="foto-2-docker2"></a>
![Foto 2 Parte 2 - logs, inspect, ps, stop y navegador sin respuesta](img/foto2docker2.png)

#### 5. `docker ps -l` (una vez detenido el contenedor). ¿Qué muestra diferente?

`docker ps -l` muestra el **último contenedor creado**, no el último detenido. En mi caso aparece:

```text
CONTAINER ID   IMAGE    COMMAND   CREATED          STATUS                      PORTS   NAMES
b717cb43b5eb   debian   "bash"    43 minutes ago   Exited (0) 43 minutes ago           condescending_kirch
```

Es un contenedor de debian que se creó *después* del de Nginx (hace 43 minutos frente a 56). Lo que muestra diferente respecto a `docker ps`:

- `docker ps` solo lista contenedores **en marcha**; `-l` muestra el último creado **aunque esté parado**.
- El STATUS es **`Exited (0) …`** en lugar de `Up …` (el 0 indica que terminó correctamente).
- La columna **PORTS está vacía**: la publicación de puertos solo existe mientras el contenedor está en ejecución.

Para ver el contenedor de Nginx detenido habría que usar `docker ps -a`, donde aparecería como `Exited (0)` y sin puertos.

#### 6. `docker start id`

Arranca de nuevo **el mismo contenedor** (mismo ID, mismo nombre, misma configuración de puertos y misma capa de escritura). Es la diferencia con `docker run`, que siempre crea un contenedor nuevo. Al refrescar el navegador vuelve a aparecer **"Welcome to nginx!"**.

#### 7. `docker logs id`

Ahora los logs contienen **todo el historial** del contenedor. Después de las peticiones anteriores aparece la secuencia de la parada:

```text
[notice] 1#1: signal 3 (SIGQUIT) received, shutting down
[notice] 22#22: gracefully shutting down
[notice] 22#22: exiting
[notice] 22#22: exit
[notice] 1#1: signal 17 (SIGCHLD) received from 22
[notice] 1#1: worker process 22 exited with code 0
[notice] 1#1: exit
```

- El proceso maestro (PID 1) recibe **SIGQUIT** (señal 3), la que envía `docker stop`.
- El *worker* (PID 22) termina de forma ordenada (*gracefully*) con código 0.
- El maestro recibe **SIGCHLD** (aviso de que su hijo ha terminado) y sale.

Y a continuación, el **nuevo arranque**: el script `/docker-entrypoint.sh` vuelve a ejecutar sus scripts de configuración (`10-listen-on-ipv6-by-default.sh`, `15-local-resolvers.envsh`, `20-envsubst-on-templates.sh`…).

Los logs no se pierden al parar el contenedor porque Docker los guarda en el host (`/var/lib/docker/containers/<ID>/<ID>-json.log`, driver `json-file`). Solo se borran al eliminar el contenedor con `docker rm`.

<a id="foto-3-docker2"></a>
![Foto 3 Parte 2 - start, logs de la parada y el rearranque y ps -l](img/foto3docker2.png)

---

## Webgrafía

1. Docker Docs — Install Docker Engine on Ubuntu: <https://docs.docker.com/engine/install/ubuntu/>
2. Docker Docs — Install Docker Engine on Debian: <https://docs.docker.com/engine/install/debian/>
3. Docker Docs — Docker overview: <https://docs.docker.com/get-started/docker-overview/>
4. Docker Docs — Docker CLI reference: <https://docs.docker.com/reference/cli/docker/>
5. Docker Hub — Imagen oficial de Nginx: <https://hub.docker.com/_/nginx>
6. Docker Docs — Port publishing and mapping: <https://docs.docker.com/engine/network/port-publishing/>
7. Docker Docs — docker container logs: <https://docs.docker.com/reference/cli/docker/container/logs/>
