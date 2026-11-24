# 🦈 Playbook de Wireshark — Análisis de tráfico malicioso
 
> **Módulo:** 0378 · Seguridad y Alta Disponibilidad — **Actividad:** M0378T1A1
> **Ciclo:** ASIX 2º · **Dedicación:** 4 h · **Tipo:** Individual
> **Base:** serie *Wireshark Tutorials* de Palo Alto Networks · Unit 42
> **Alumno:** Dragos
 
---
 
## 📑 Índice
 
0. [Objetivo y alcance](#0-objetivo-y-alcance)
1. [Preparación del entorno](#1-preparación-del-entorno)
2. [PB-01 · Personalizar la vista de columnas](#pb-01--personalizar-la-vista-de-columnas)
3. [PB-02 · Filtros de visualización](#pb-02--filtros-de-visualización-display-filters)
4. [PB-03 · Identificar hosts y usuarios](#pb-03--identificar-hosts-y-usuarios)
5. [PB-04 · Exportar objetos de un pcap](#pb-04--exportar-objetos-de-un-pcap)
6. [PB-05 · Descifrar tráfico HTTPS](#pb-05--descifrar-tráfico-https)
7. [PB-06 · Detectar una infección de Trickbot](#pb-06--detectar-una-infección-de-trickbot)
8. [Flujo de respuesta completo (triage)](#8-flujo-de-respuesta-completo-triage)
9. [Cheat-sheet de filtros](#9-cheat-sheet-de-filtros)
10. [Lo que he aprendido y aspectos clave](#10-lo-que-he-aprendido-y-aspectos-clave)
11. [Referencias](#11-referencias)
---
 
## 0. Objetivo y alcance
 
| | |
|---|---|
| 🎯 **Objetivo** | Comprender el uso de Wireshark como herramienta de monitorización y análisis forense de red. |
| 📦 **Entregable** | Este documento publicado en GitBook / GitHub / Notion + informe con lo aprendido + capturas propias de Wireshark. |
| 🧪 **Material** | pcaps públicos de Unit 42 con tráfico real de hosts Windows infectados. |
| 👤 **Rol que simula** | Analista SOC / respuesta ante incidentes (IR) que recibe un pcap y debe responder: *¿qué host?, ¿qué usuario?, ¿qué malware?, ¿qué se ha llevado?* |
 
> [!IMPORTANT]
> Cada tutorial se ejecuta en el aula delante del profesor. Sin esa revisión no hay nota (la nota es sobre 10).
 
---
 
## 1. Preparación del entorno
 
### 1.1 Requisitos
 
- **Wireshark ≥ 3.6.2** (los tutoriales usan la 4.0.7). Se comprueba en `Help ▸ About Wireshark`.
- **SO no Windows** (Linux, macOS o BSD) o una VM aislada: los pcaps contienen malware real para Windows.
- Herramientas de apoyo: `file`, `sha256sum` / `shasum -a 256`, `unzip`, un editor de texto.
### 1.2 Obtener los pcaps
 
Los pcaps están en el repositorio de GitHub `PaloAltoNetworks/Unit42-Wireshark-tutorials`, dentro de ZIP protegidos con contraseña (la contraseña la indica cada tutorial; normalmente `infected`).
 
> [!CAUTION]
> **Reglas de seguridad del laboratorio**
> - Nunca ejecutar ni abrir con doble clic ningún fichero exportado.
> - No abrir HTML exportado en un navegador conectado a Internet: puede llamar a dominios maliciosos.
> - Los dominios e IP de este documento van "desactivados" (`ejemplo[.]com`) para que no sean enlaces clicables.
 
---
 
## PB-01 · Personalizar la vista de columnas
 
| Campo | Valor |
|---|---|
| **Cuándo usarlo** | Antes de cualquier análisis. Se hace una sola vez y se reutiliza (perfil exportable). |
| **Resultado** | Perfil `Customized` con hora UTC, puertos visibles y columna *Host* para HTTP + HTTPS. |
| **Tutorial** | [Changing Your Column Display](https://unit42.paloaltonetworks.com/unit42-customizing-wireshark-changing-column-display/) |
 
### Pasos
 
**1. Crear un perfil propio** — `Edit ▸ Configuration Profiles` → copiar `Default` → renombrar a `Customized`. Así nunca se toca el perfil por defecto.
 
**2. Hora en UTC** — `View ▸ Time Display Format ▸ UTC Date and Time of Day` y resolución en *Seconds*. Los informes de incidentes y los logs de otros sistemas se correlacionan siempre en UTC.
 
**3. Limpiar columnas** — clic derecho en la cabecera ▸ *Remove this Column* para `No.`, `Protocol` y `Length`.
 
**4. Añadir columnas de puertos** — clic derecho ▸ *Column Preferences* ▸ `+`:
 
| Título | Tipo |
|---|---|
| `Src port` | Src port (unresolved) |
| `Dst port` | Dest port (unresolved) |
 
**5. Ordenar** — `Time | Src | Src port | Dst | Dst port | Info`; Source y Destination como *unresolved*; puertos alineados a la izquierda; ocultar `View ▸ Packet Bytes`.
 
**6. Columna `Host` (HTTP)** — filtrar `http.request` → desplegar HTTP → clic derecho en `Host:` ▸ *Apply as Column*.
 
**7. Columna `Server Name` (HTTPS)** — filtrar `tls.handshake.type eq 1` → `TLS ▸ Client Hello ▸ Extension: server_name ▸ Server Name Indication` ▸ *Apply as Column*.
 
**8. Fusionar ambas** — en *Column Preferences*, el campo de `Host` pasa a ser:
 
```text
http.host or tls.handshake.extensions_server_name
```
 
y se borra `Server Name`.
 
**9. Exportar el perfil** — `Edit ▸ Configuration Profiles ▸ Export` → ZIP. En otro equipo: *Import*.
 
### ✅ Checklist PB-01
- [ ] Perfil `Customized` creado y activo (abajo a la derecha de la ventana)
- [ ] Hora en UTC
- [ ] Columnas de puerto origen/destino
- [ ] Columna `Host` mostrando HTTP y SNI de TLS
- [ ] Perfil exportado a ZIP
---
 
## PB-02 · Filtros de visualización (*display filters*)
 
| Campo | Valor |
|---|---|
| **Cuándo usarlo** | Siempre: es la forma de reducir miles de paquetes a lo que importa. |
| **Resultado** | Botones de filtro `basic`, `basic+` y `basic+dns` guardados en el perfil. |
| **Tutorial** | [Display Filter Expressions](https://unit42.paloaltonetworks.com/using-wireshark-display-filter-expressions/) |
 
### Cómo funciona la barra de filtro
 
- 🟩 **Verde** → expresión válida · 🟨 **Amarillo** → válida pero ambigua · 🟥 **Rojo** → no se aplica.
| Operador | Símbolo | Alternativa |
|---|---|---|
| Igual | `==` | `eq` |
| Negación | `!` | `not` |
| Y | `&&` | `and` |
| O | `\|\|` | `or` |
 
### Los tres filtros base
 
| Botón | Expresión | Qué muestra |
|---|---|---|
| `basic` | `(http.request or tls.handshake.type eq 1) and !(ssdp)` | URLs HTTP y dominios HTTPS, sin ruido SSDP |
| `basic+` | `(http.request or tls.handshake.type eq 1 or (tcp.flags.syn eq 1 and tcp.flags.ack eq 0)) and !(ssdp)` | + inicios de conexión TCP → tráfico no web y conexiones fallidas |
| `basic+dns` | `(http.request or tls.handshake.type eq 1 or (tcp.flags.syn eq 1 and tcp.flags.ack eq 0) or dns) and !(ssdp)` | + consultas DNS → dominios de C2 no web, posible *DNS tunneling* |
 
**Crear un botón:** clic en el `+` a la derecha de la barra de filtro → etiqueta + expresión → OK.
 
### Casos prácticos del tutorial
 
| pcap | Situación | Filtro clave | Hallazgo |
|---|---|---|---|
| 1 | Loki Bot | `basic` | POST HTTP de exfiltración → *Follow ▸ TCP Stream* |
| 2 | IcedID | `basic` | Dominios asociados a IcedID |
| 3 | Ave Maria RAT | `basic+dns` | C2 por TCP no web, solo visible con SYN + DNS |
| 4 | Exfiltración FTP | `ftp.request.command or (ftp-data and tcp.seq eq 1)` | Credenciales y comandos `STOR` |
| 5 | Spambot | `smtp or dns` · `smtp.req.command` · `smtp.data.fragment` | Servidores de correo contactados y emails sin cifrar |
 
### ✅ Checklist PB-02
- [ ] Botones `basic`, `basic+`, `basic+dns` creados
- [ ] Sé seguir un flujo con *Follow ▸ TCP Stream*
- [ ] He identificado el C2 del pcap 3 y la exfiltración FTP del pcap 4
---
 
## PB-03 · Identificar hosts y usuarios
 
| Campo | Valor |
|---|---|
| **Cuándo usarlo** | Al confirmar un incidente: hay que saber **qué equipo** y **qué persona** están afectados. |
| **Resultado** | Tabla IP ↔ MAC ↔ hostname ↔ usuario ↔ SO/navegador. |
| **Tutorial** | [Identifying Hosts and Users](https://unit42.paloaltonetworks.com/using-wireshark-identifying-hosts-and-users/) |
 
### Matriz de identificación
 
| Dato | Filtro | Dónde mirar |
|---|---|---|
| **MAC** | — | `Ethernet II` en el detalle del paquete |
| **Hostname (DHCP)** | `dhcp` | `Option (12) Host Name`, `Option (50) Requested IP Address` |
| **Hostname (NBNS)** | `nbns` | Columna *Info* / *Additional records* |
| **Hostname por defecto** | `ip contains "DESKTOP-"` | Búsqueda sensible a mayúsculas; o `Edit ▸ Find Packet` (String, `desktop-`) |
| **SO y navegador** | `http.accept_language` → *Follow TCP Stream* | Cabecera `User-Agent` |
| **Modelo Android / versión iOS** | `basic` → *Follow TCP Stream* | `User-Agent` (p. ej. `Android 13; Pixel 4a (5G)`) |
| **Cuenta Windows** | `kerberos.CNameString` | Aplicar `CNameString` como columna |
| **Nombre completo** | `ldap contains "CN=Users"` | Columna *Info* |
 
### DHCP → IP + MAC + hostname
 
### User-Agent → plataforma y navegador
 
### Kerberos → cuenta de usuario
 
> [!WARNING]
> - La **MAC** puede estar anonimizada o falsificada: no identificar un host solo por MAC.
> - El **User-Agent** se puede falsificar y los navegadores ya "congelan" el SO (`Windows NT 10.0` = Windows 10 **u** 11).
> - Con HTTPS las cabeceras van cifradas: el método User-Agent solo sirve con HTTP en claro.
> - En `CNameString` aparecen también cuentas de equipo (acaban en `$`): no confundirlas con usuarios.
 
### ✅ Checklist PB-03
- [ ] IP ↔ MAC ↔ hostname correlacionados (DHCP o NBNS)
- [ ] Usuario obtenido por Kerberos
- [ ] SO/navegador obtenido por User-Agent (cuando hay HTTP)
---
 
## PB-04 · Exportar objetos de un pcap
 
| Campo | Valor |
|---|---|
| **Cuándo usarlo** | Para extraer el malware, documentos, emails o webs de phishing que viajaron por la red. |
| **Resultado** | Ficheros extraídos + tipo real + hash SHA256 para buscar en VirusTotal. |
| **Tutorial** | [Exporting Objects from a Pcap](https://unit42.paloaltonetworks.com/using-wireshark-exporting-objects-from-a-pcap/) |
 
### Matriz por protocolo
 
| Protocolo | Filtro previo | Menú | Notas |
|---|---|---|---|
| **HTTP** | `http.request` | `File ▸ Export Objects ▸ HTTP…` | El *Content Type* lo declara el servidor y puede mentir |
| **SMB** | — | `File ▸ Export Objects ▸ SMB…` | Exportar solo lo que esté al **100 %** |
| **SMTP** | `smtp.data.fragment` | `File ▸ Export Objects ▸ IMF…` | Salen `.eml`: abrir con editor o Thunderbird |
| **FTP (HTML)** | `ftp.request.command or (ftp-data and tcp.seq eq 1)` | `File ▸ Export Objects ▸ FTP-DATA…` | Wireshark ≥ 4.0.0 |
| **FTP (.exe)** | `ftp-data.command contains ".exe" and tcp.seq eq 1` | *Follow TCP Stream* ▸ *Show data as: Raw* ▸ *Save as…* | Se escribe el nombre a mano |
 
### HTTP
 
### Verificación del fichero
 
```bash
file nombre_fichero           # tipo real (no fiarse de la extensión)
sha256sum nombre_fichero      # Linux
shasum -a 256 nombre_fichero  # macOS
```
 
### SMB y SMTP
 
### FTP en modo Raw
 
### ✅ Checklist PB-04
- [ ] Objetos HTTP, SMB, IMF y FTP exportados
- [ ] Tipo real comprobado con `file`
- [ ] SHA256 calculado y buscado en VirusTotal
- [ ] Todo hecho en entorno aislado / no Windows
---
 
## PB-05 · Descifrar tráfico HTTPS
 
| Campo | Valor |
|---|---|
| **Cuándo usarlo** | Cuando el tráfico interesante va por TLS **y** se dispone del *key log file* grabado en el momento de la captura. |
| **Resultado** | Peticiones HTTP visibles dentro del tráfico HTTPS y posibilidad de exportar objetos. |
| **Tutorial** | [Decrypting HTTPS Traffic](https://unit42.paloaltonetworks.com/wireshark-tutorial-decrypting-https-traffic/) |
 
### Antes: solo metadatos
 
Con el filtro `basic` sobre HTTPS solo se ven IP, puertos y dominio (SNI). El contenido es ilegible.
 
### Pasos
 
1. `Edit ▸ Preferences ▸ Protocols ▸ TLS` (en Wireshark 2.x: `SSL`).
2. En **(Pre)-Master-Secret log filename** → *Browse* → seleccionar el *key log file* (en el tutorial, `Wireshark-tutorial-KeysLogFile.txt`).
3. **OK** y volver a aplicar el filtro `basic`.
### Después: HTTP visible
 
Una vez descifrado se aplica **PB-04** (Export Objects ▸ HTTP) para sacar el binario y su hash. En el tutorial, el tráfico pertenece a Dridex y también se ven sus POST de C2.
 
> [!NOTE]
> Sin *key log file* **no se puede descifrar**: tiene que generarse en el momento de la captura (en laboratorio, normalmente con la variable de entorno `SSLKEYLOGFILE` en el navegador). En un incidente real casi nunca se tiene, así que lo normal es trabajar solo con metadatos (SNI, certificados, IP, puertos, tiempos).
 
### ✅ Checklist PB-05
- [ ] Key log cargado en TLS ▸ (Pre)-Master-Secret log filename
- [ ] Peticiones HTTP visibles dentro de HTTPS
- [ ] Binario exportado y hasheado
---
 
## PB-06 · Detectar una infección de Trickbot
 
| Campo | Valor |
|---|---|
| **Amenaza** | Trickbot: *infostealer* y troyano bancario activo desde 2016. Llega por malspam o lo instalan Emotet, IcedID o Ursnif. |
| **Resultado** | Confirmar la infección, identificar C2, exfiltración y propagación lateral. |
| **Tutorial** | [Examining Trickbot Infections](https://unit42.paloaltonetworks.com/wireshark-tutorial-examining-trickbot-infections/) |
 
### Cadena de infección
 
### Indicadores de compromiso (IoC) en red
 
| # | Indicador | Filtro / cómo verlo |
|---|---|---|
| 1 | Descarga de ZIP y luego de EXE/DLL | `basic` + *Follow HTTP Stream* (cabecera `MZ`) |
| 2 | Muchos intentos TCP/443 y luego conexión en **447 / 449** | `basic+` |
| 3 | Certificados autofirmados con valores por defecto (`Some-State`, `Internet Widgits Pty Ltd`) | `tls.handshake.type == 11` |
| 4 | Comprobación de IP pública (ipinfo[.]io, icanhazip[.]com…) | `basic` justo después del tráfico al 449 |
| 5 | Exfiltración por HTTP en **TCP 8082** | `http.request and tcp.port eq 8082` |
| 6 | EXE descargados con URL que acaba en `.png` | `http.request and ip contains .png` |
| 7 | Movimiento lateral hacia el DC por **SMB 445** (tipo EternalBlue) | `basic+` / `smb or smb2` |
 
### C2 por puertos no estándar
 
### Certificado sospechoso
 
### Exfiltración por 8082
 
El final de la URI indica qué se roba: **`/81`** contraseñas guardadas · **`/83`** datos de formularios · **`/90`** información del sistema (procesos, etc.).
 
### Propagación al controlador de dominio
 
### ✅ Checklist PB-06
- [ ] Descarga inicial (ZIP / EXE) localizada y exportada
- [ ] C2 en 447/449 con certificado sospechoso
- [ ] Exfiltración por 8082 y tipo de dato robado (81/83/90)
- [ ] Revisado si hay movimiento lateral hacia el DC
---
 
## 8. Flujo de respuesta completo (triage)
 
```mermaid
flowchart TD
    A[📥 Recibir pcap] --> B[Perfil Customized<br/>hora UTC · PB-01]
    B --> C[Filtro basic / basic+ / basic+dns<br/>PB-02]
    C --> D{¿Tráfico sospechoso?}
    D -- No --> Z[Cerrar · documentar]
    D -- Sí --> E[Identificar host y usuario<br/>DHCP · NBNS · Kerberos · PB-03]
    E --> F{¿Va cifrado?}
    F -- Sí, con key log --> G[Descifrar TLS · PB-05]
    F -- Sí, sin key log --> H[Metadatos: SNI, certificados,<br/>puertos, tiempos]
    F -- No --> I[Export Objects · PB-04]
    G --> I
    H --> J
    I --> J[file + SHA256 → VirusTotal]
    J --> K[Comparar con IoC conocidos<br/>p. ej. Trickbot · PB-06]
    K --> L[📝 Informe: host, usuario,<br/>malware, C2, datos robados, IoC]
```
 
---
 
## 9. Cheat-sheet de filtros
 
| Objetivo | Filtro |
|---|---|
| Tráfico web | `(http.request or tls.handshake.type eq 1) and !(ssdp)` |
| Web + inicios TCP | `(http.request or tls.handshake.type eq 1 or (tcp.flags.syn eq 1 and tcp.flags.ack eq 0)) and !(ssdp)` |
| Web + TCP + DNS | `(http.request or tls.handshake.type eq 1 or (tcp.flags.syn eq 1 and tcp.flags.ack eq 0) or dns) and !(ssdp)` |
| Peticiones HTTP | `http.request` |
| Client Hello TLS (SNI) | `tls.handshake.type eq 1` |
| Certificados TLS | `tls.handshake.type == 11` |
| Hostname por DHCP | `dhcp` |
| Hostname por NBNS | `nbns` |
| Hostname Windows por defecto | `ip contains "DESKTOP-"` |
| Usuario Windows | `kerberos.CNameString` |
| Nombre completo (AD) | `ldap contains "CN=Users"` |
| Navegadores en HTTP | `http.accept_language` |
| SMTP | `smtp or dns` · `smtp.req.command` · `smtp.data.fragment` |
| FTP | `ftp.request.command or (ftp-data and tcp.seq eq 1)` |
| EXE por FTP | `ftp-data.command contains ".exe" and tcp.seq eq 1` |
| Trickbot exfiltración | `http.request and tcp.port eq 8082` |
| EXE disfrazado de PNG | `http.request and ip contains .png` |
| Tráfico de una IP | `ip.addr == x.x.x.x` |
 
---
 
## 10. Lo que he aprendido y aspectos clave
 
### Lo que he aprendido
 
- **Preparar la herramienta es parte del análisis.** Un perfil con hora UTC, puertos y columna Host convierte una lista ilegible en una línea de tiempo útil.
- **Los filtros son la habilidad principal.** Con tres filtros base (`basic`, `basic+`, `basic+dns`) se cubre la mayoría del tráfico malicioso de un host Windows: web, conexiones no web y DNS.
- **La atribución se hace cruzando protocolos.** DHCP/NBNS dan el equipo, Kerberos/LDAP la persona, el User-Agent el SO. Ningún dato aislado es fiable.
- **Wireshark también sirve para extraer evidencias**, no solo para mirar: ficheros, emails y binarios se recuperan del pcap y se verifican por hash.
- **El cifrado cambia el análisis.** Sin key log solo hay metadatos; aun así, SNI, certificados y puertos no estándar bastan para detectar C2 como el de Trickbot.
- **El malware deja patrones reconocibles:** puertos raros (447/449/8082), certificados por defecto, EXE disfrazados de imagen, consultas de IP pública.
### Aspectos más importantes a considerar
 
| # | Aspecto | Por qué |
|---|---|---|
| 1 | **Seguridad del analista** | Se manipula malware real: VM aislada, SO no Windows, nunca ejecutar nada. |
| 2 | **Tiempo en UTC** | Para correlacionar con logs de firewall, EDR, proxy o SIEM. |
| 3 | **No fiarse de un solo indicador** | MAC, User-Agent, extensión o Content-Type se falsifican fácilmente. |
| 4 | **Verificar siempre** | `file` + SHA256 + VirusTotal antes de concluir nada. |
| 5 | **Cadena de custodia** | Guardar el pcap original intacto y documentar hashes y pasos. |
| 6 | **Privacidad** | Un pcap contiene credenciales y datos personales: tratarlo como información sensible. |
| 7 | **Desactivar IoC en informes** | Escribir `dominio[.]com` / `1.2.3[.]4` para evitar clics accidentales. |
 
### 📸 Evidencias propias
 
> Insertar aquí las capturas propias de la ejecución de cada tutorial (requisito de la entrega).
 
| Playbook | Captura propia |
|---|---|
| PB-01 | `![PB-01](img/pb01-perfil.png)` |
| PB-02 | `![PB-02](img/pb02-filtros.png)` |
| PB-03 | `![PB-03](img/pb03-usuario.png)` |
| PB-04 | `![PB-04](img/pb04-export.png)` |
| PB-05 | `![PB-05](img/pb05-https.png)` |
| PB-06 | `![PB-06](img/pb06-trickbot.png)` |
 
---
 
## 11. Referencias
 
1. Unit 42 — [Wireshark Tutorial: Changing Your Column Display](https://unit42.paloaltonetworks.com/unit42-customizing-wireshark-changing-column-display/)
2. Unit 42 — [Wireshark Tutorial: Display Filter Expressions](https://unit42.paloaltonetworks.com/using-wireshark-display-filter-expressions/)
3. Unit 42 — [Wireshark Tutorial: Identifying Hosts and Users](https://unit42.paloaltonetworks.com/using-wireshark-identifying-hosts-and-users/)
4. Unit 42 — [Wireshark Tutorial: Exporting Objects From a Pcap](https://unit42.paloaltonetworks.com/using-wireshark-exporting-objects-from-a-pcap/)
5. Unit 42 — [Wireshark Tutorial: Decrypting HTTPS Traffic](https://unit42.paloaltonetworks.com/wireshark-tutorial-decrypting-https-traffic/)
6. Unit 42 — [Wireshark Tutorial: Examining Trickbot Infections](https://unit42.paloaltonetworks.com/wireshark-tutorial-examining-trickbot-infections/)
7. Wireshark — [User's Guide: Building Display Filter Expressions](https://www.wireshark.org/docs/wsug_html_chunked/ChWorkBuildDisplayFilterSection.html)
 
 
