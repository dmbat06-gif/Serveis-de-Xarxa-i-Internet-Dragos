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
