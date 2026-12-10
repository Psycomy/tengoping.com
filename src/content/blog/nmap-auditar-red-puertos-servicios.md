---
title: 'nmap: audita puertos y servicios de tu red'
description: 'Aprende a usar nmap para descubrir hosts, listar puertos abiertos, identificar servicios y detectar cambios en tu red con ndiff y un escaneo programado.'
author: 'antonio'
pubDate: 2026-12-11T12:00:00
category: 'Redes'
tags: ['nmap', 'Redes', 'Seguridad', 'Auditoría', 'Sysadmin']
image: '../../assets/images/redes-nmap.jpg'
draft: false
---

Tu firewall dice que solo el puerto 443 está expuesto, pero ¿quién lo ha comprobado desde fuera? `nmap` responde a esa pregunta: envía sondas a los hosts que le indiques y te cuenta qué puertos responden, qué servicio hay detrás y qué versión. Es la herramienta con la que verificas que tus reglas hacen lo que crees, descubres el servicio olvidado que alguien dejó escuchando y detectas cambios en tu red antes de que los encuentre otra persona.

Este artículo no es un catálogo de flags. Sigue el flujo real de una auditoría de tu propia red: descubrir hosts, escanear puertos, identificar servicios, profundizar con scripts y, sobre todo, comparar el resultado con el de la semana pasada.

> [!WARNING]
> Escanea únicamente redes y equipos que sean tuyos o para los que tengas autorización explícita, preferiblemente por escrito. Un escaneo de puertos no autorizado puede violar las condiciones de tu proveedor, disparar alertas de seguridad ajenas y, según la jurisdicción, tener consecuencias legales. En esta guía todos los ejemplos usan la red doméstica `192.168.1.0/24`: sustitúyela por la tuya.

## Instalación

`nmap` está en los repositorios de todas las distribuciones habituales:

```bash
# Debian/Ubuntu
sudo apt install nmap ndiff -y

# RHEL/Rocky/Oracle Linux
sudo dnf install nmap -y

# Comprobar versión
nmap --version
```

En Debian y Ubuntu `ndiff` (la utilidad que usaremos al final para comparar escaneos) es un paquete aparte. Ten en cuenta que los repositorios de la distribución suelen ir por detrás del proyecto: según su [registro de cambios](https://nmap.org/changelog), la última versión publicada es la 7.99, mientras que Ubuntu 26.04 empaqueta la 7.98. Para lo que verás aquí la diferencia es irrelevante.

## El flujo de una auditoría

Antes de entrar en los comandos, conviene ver el proceso completo. Cada fase reduce el trabajo de la siguiente: no tiene sentido escanear 65.535 puertos en 254 direcciones si solo 12 están encendidas.

```
1. Descubrir hosts          nmap -sn 192.168.1.0/24
   │
   ▼
2. Escanear puertos         nmap -sS -p- --open -iL vivos.txt
   │
   ▼
3. Identificar servicios    nmap -sV -p 22,80,443 192.168.1.10
   │
   ├── ¿servicio esperado?  → documentarlo en la línea base
   └── ¿servicio inesperado? → investigar, cerrar o justificar
   │
   ▼
4. Profundizar con NSE      nmap --script "default and safe" ...
   │
   ▼
5. Guardar en XML (-oX)  →  comparar con el anterior (ndiff)  →  alertar si hay cambios
```

## Fase 1: descubrir qué hosts están vivos

```bash
sudo nmap -sn 192.168.1.0/24
```

`-sn` desactiva el escaneo de puertos y se queda solo con el descubrimiento de hosts (antes se llamaba `-sP`). Lo que envía depende de tus privilegios y de dónde estén los objetivos, según la [documentación oficial](https://nmap.org/book/man-host-discovery.html):

- **Como root y en la misma red Ethernet:** usa peticiones ARP, que son rápidas y difíciles de bloquear para un host.
- **Como root en otra red:** envía un ICMP echo, un SYN al puerto 443, un ACK al puerto 80 y una petición ICMP de marca de tiempo.
- **Sin privilegios:** solo puede intentar conexiones TCP completas a los puertos 80 y 443.

Por eso conviene ejecutar `nmap` con `sudo` en una auditoría: el resultado es más fiable.

Guarda la lista de hosts vivos para la siguiente fase. La salida «grepable» (`-oG`) es cómoda para extraerla con `awk`:

```bash
sudo nmap -sn 192.168.1.0/24 -oG - | awk '/Up$/{print $2}' > vivos.txt
cat vivos.txt
```

Si un host no aparece pero sabes que existe, probablemente bloquea los sondeos de descubrimiento. En ese caso, salta esta fase con `-Pn` («trata todos los hosts como activos») y escanea sus puertos directamente. Será más lento, porque `nmap` ya no descarta las direcciones apagadas.

## Fase 2: escanear puertos

```bash
sudo nmap -sS -p- --open -T4 -iL vivos.txt
```

Cada opción tiene un motivo:

- **`-sS`** es el escaneo SYN: envía un SYN y, si recibe SYN/ACK, anota el puerto como abierto sin completar el handshake. Es el predeterminado cuando eres root. Sin privilegios, `nmap` usa `-sT` (conexión TCP completa), que es más ruidosa y lenta.
- **`-p-`** equivale a `-p1-65535`. Por defecto `nmap` solo mira los 1000 puertos más habituales; en una auditoría quieres los 65.535, porque un servicio en el puerto 8443 o 31337 no lo encontrarías de otro modo.
- **`--open`** oculta los puertos cerrados y filtrados, para que la salida sea legible.
- **`-T4`** acelera el escaneo. La [guía oficial](https://nmap.org/book/performance-timing-templates.html) lo recomienda para redes modernas y fiables con una conexión decente. Los extremos son otra historia: `-T0` y `-T1` están pensados para evadir sistemas de detección y tardan una barbaridad, y `-T5` es tan agresivo que puede perder puertos abiertos.
- **`-iL`** lee los objetivos de un fichero en lugar de la línea de comandos.

### Cómo leer los estados de un puerto

`nmap` no dice «abierto» o «cerrado» sin más. Distingue [seis estados](https://nmap.org/book/man-port-scanning-basics.html), y entenderlos es lo que separa un escaneo útil de uno engañoso:

| Estado             | Significado                                                                      |
| ------------------ | -------------------------------------------------------------------------------- |
| `open`             | Hay una aplicación aceptando conexiones                                          |
| `closed`           | El puerto responde, pero no hay nada escuchando                                  |
| `filtered`         | Algo (un firewall) impide saber si está abierto; las sondas no llegan            |
| `unfiltered`       | Accesible, pero `nmap` no sabe si está abierto o cerrado (solo lo produce `-sA`) |
| `open\|filtered`   | No puede decidir entre abierto y filtrado (UDP, FIN, NULL, Xmas)                 |
| `closed\|filtered` | No puede decidir entre cerrado y filtrado (solo en el escaneo Idle)              |

La diferencia entre `closed` y `filtered` es la clave de una auditoría de firewall. Con una política `DROP`, el paquete se descarta en silencio y `nmap` reporta `filtered`. Con `REJECT`, el host responde que el puerto está cerrado y `nmap` reporta `closed`. Si añades `--reason`, cada puerto muestra por qué se ha clasificado así (`syn-ack`, `reset`, `no-response`…), lo que acelera mucho la depuración.

> [!TIP]
> Un estado describe lo que `nmap` ve desde su posición, no una propiedad del puerto. El mismo puerto puede aparecer `open` desde tu LAN y `filtered` desde internet. Por eso un buen contraste consiste en escanear tu propia IP pública desde un equipo externo (una VPS o un hotspot del móvil) además de hacerlo desde dentro.

## Fase 3: identificar servicios y versiones

Saber que el puerto 8080 está abierto no dice mucho. `-sV` conecta con él y averigua qué hay detrás:

```bash
sudo nmap -sV -p 22,80,443,8080 192.168.1.10
```

```
PORT     STATE SERVICE VERSION
22/tcp   open  ssh     OpenSSH 9.6p1 Ubuntu 3ubuntu13 (Ubuntu Linux; protocol 2.0)
80/tcp   open  http    nginx 1.24.0 (Ubuntu)
443/tcp  open  ssl/http nginx 1.24.0 (Ubuntu)
8080/tcp open  http    Jetty 10.0.20
```

Con esa información puedes cruzar versiones con avisos de seguridad conocidos y localizar lo que nadie recuerda haber instalado (un Jetty en el 8080 que nadie reconoce es precisamente el hallazgo que buscas). Si lo que quieres es una foto más amplia, `-A` activa de golpe detección de sistema operativo (`-O`), de versiones (`-sV`), scripts por defecto (`-sC`) y traceroute, a costa de hacer más ruido.

### No olvides UDP

Todo lo anterior es TCP. Servicios como DNS (53), SNMP (161), NTP (123) o WireGuard (51820) viven en UDP, y un puerto UDP expuesto por error es tan peligroso como uno TCP. El escaneo UDP se pide con `-sU`:

```bash
sudo nmap -sU --top-ports 50 192.168.1.10
```

Es mucho más lento por una razón física: un puerto UDP cerrado se anuncia con un mensaje ICMP «port unreachable», y muchos sistemas limitan ese tipo de mensajes. La [documentación de nmap](https://nmap.org/book/scan-methods-udp-scan.html) lo ilustra con un límite estilo Linux de un paquete por segundo, con el que un escaneo UDP completo de 65.536 puertos superaría las 18 horas. Por eso aquí usamos `--top-ports 50` en lugar de `-p-`. Como los puertos abiertos casi nunca responden, verás muchos `open|filtered`: significa que no hubo respuesta, no que el puerto esté abierto.

Existe `--defeat-icmp-ratelimit` para acelerarlo, pero tiene un precio: los puertos sin respuesta se etiquetan `closed|filtered` en lugar de `open|filtered`, y pierdes información. Úsalo solo si necesitas la velocidad.

## Fase 4: profundizar con NSE

El Nmap Scripting Engine (NSE) amplía `nmap` con scripts escritos en Lua. Se agrupan en [categorías](https://nmap.org/book/man-nse.html), y la que importa en una auditoría es la distinción entre ellas:

- **`safe`:** no están pensados para tumbar servicios, consumir muchos recursos ni explotar fallos.
- **`intrusive`:** no se pueden clasificar como seguros porque el riesgo es mayor.
- **`default`:** los que ejecutan `-sC` y `-A`. La propia documentación avisa de que algunos se consideran intrusivos y no deben lanzarse contra redes ajenas sin permiso.
- **`vuln`:** comprueban vulnerabilidades concretas y solo informan si las encuentran.

Una combinación razonable para empezar es lanzar los scripts por defecto que además sean seguros:

```bash
sudo nmap -sV --script "default and safe" -p 22,80,443 192.168.1.10
```

Para auditar la configuración TLS de tu proxy inverso (por ejemplo el que montaste con [Nginx](/blog/proxy-inverso-nginx-guia-practica/) o [Caddy](/blog/caddy-proxy-inverso-https-automatico/)), `ssl-enum-ciphers` lista los protocolos y las suites que acepta y les asigna una nota:

```bash
sudo nmap --script ssl-enum-ciphers -p 443 192.168.1.10
```

Fíjate en que ese script está en las categorías `discovery` e `intrusive`: abre muchas conexiones y es ruidoso, así que salvo que lo pidas explícitamente no se ejecuta con `-sC`. Si prefieres excluir todo lo intrusivo cuando lanzas un conjunto amplio, usa la expresión `--script "not intrusive"`.

Otros scripts útiles para una auditoría interna son `http-title` (muestra el título de cada web, ideal para identificar paneles olvidados), `ssl-cert` (caducidad y emisor del certificado) y `ssh2-enum-algos` (algoritmos que ofrece tu servidor SSH, buen complemento de la guía para [configurar SSH de forma segura](/blog/configurar-servidor-ssh-seguro-linux/)). Puedes ver qué hace cada uno con `nmap --script-help nombre`.

## Auditar el firewall con el escaneo ACK

Los escaneos SYN te dicen qué puertos están abiertos. Pero a veces la pregunta es otra: ¿qué hace mi firewall con el tráfico? El escaneo ACK (`-sA`) está pensado para mapear conjuntos de reglas. Como envía paquetes ACK sueltos, los puertos nunca se clasifican como abiertos, sino como `unfiltered` (el paquete llegó y el host respondió) o `filtered` (alguien lo descartó):

```bash
sudo nmap -sA -p 1-1024 192.168.1.10
```

Si has configurado reglas con [firewalld, UFW o nftables](/blog/firewalld-nftables-seguridad-red-linux/), compara: los puertos que esperas protegidos deben salir `filtered`. Un puerto `unfiltered` allí donde tu política decía bloquear es justo el tipo de discrepancia que la auditoría debe encontrar. Ten presente que un firewall con estado distingue paquetes ACK que no pertenecen a ninguna conexión; el resultado depende de cómo esté montado, así que interpreta `-sA` como una pista, no como una prueba definitiva.

## Guardar resultados y detectar cambios con ndiff

Un escaneo aislado dice cómo está tu red hoy. El valor real aparece al compararlo con otro. Para eso necesitas guardar la salida en un formato que se pueda procesar. `nmap` ofrece tres:

```bash
sudo nmap -sS -p- --open -T4 -iL vivos.txt -oA auditoria-2026-12-11
```

`-oA` genera los tres a la vez: `.nmap` (legible), `.xml` y `.gnmap` (grepable). Para procesar automáticamente, el [XML es el formato preferido](https://nmap.org/book/man-output.html) y el único que acepta `ndiff`:

```bash
ndiff auditoria-2026-12-04.xml auditoria-2026-12-11.xml
```

`ndiff` informa de cambios de estado de hosts (activo a caído), de puertos (cerrado a abierto), de versiones de servicio y de sistema operativo. Su código de salida es 0 si los escaneos coinciden y 1 si difieren, lo que lo hace ideal para automatizar.

### Un escaneo semanal que avisa solo si algo cambia

Este script compara cada ejecución con la anterior e imprime el diff únicamente cuando hay diferencias. Se ejecuta como root porque necesita el escaneo SYN:

```bash
#!/usr/bin/env bash
# /usr/local/bin/nmap-auditoria.sh
set -euo pipefail

RED="192.168.1.0/24"
DIR="/var/lib/nmap-auditoria"
mkdir -p "$DIR"

NUEVO="$DIR/$(date +%F).xml"
nmap -sS --top-ports 1000 --open -T4 -oX "$NUEVO" "$RED" > /dev/null

# Último escaneo anterior (si existe)
ANTERIOR=$(ls -1 "$DIR"/*.xml | grep -v "$NUEVO" | tail -n1 || true)

if [ -n "$ANTERIOR" ]; then
    if ! ndiff "$ANTERIOR" "$NUEVO"; then
        echo "AVISO: la red ha cambiado desde $(basename "$ANTERIOR")" >&2
    fi
fi
```

Prográmalo con un temporizador de systemd (la comparativa con cron está en [cron vs systemd timers](/blog/tareas-programadas-cron-systemd-timers/)) o con una entrada de cron semanal. Si la salida del script llega por correo o a un webhook, recibirás un aviso cuando alguien abra un puerto nuevo o conecte un equipo desconocido. La primera ejecución solo crea la línea base; el valor llega a partir de la segunda.

> [!NOTE]
> Esto no sustituye a una auditoría del propio equipo. `nmap` te muestra lo que se ve desde la red; herramientas como [Lynis](/blog/auditoria-seguridad-lynis-linux/) revisan configuración y paquetes desde dentro, y [tcpdump](/blog/tcpdump-analiza-trafico-red-terminal/) o [Wireshark](/blog/wireshark-analiza-trafico-red-visualmente/) te ayudan a ver el tráfico que provocan tus escaneos. Combinadas, dan una imagen bastante completa.

## Buenas prácticas

- **Empieza con alcance acotado.** Define la lista de objetivos en un fichero y no dejes que un escaneo se desborde a otras redes.
- **Evita `-T5` y limita los scripts intrusivos en producción.** Un escaneo agresivo puede degradar servicios frágiles, como impresoras, cámaras IP o dispositivos IoT antiguos.
- **Avisa a quien corresponda.** Si compartes red con otros, un escaneo puede disparar un IDS o una alerta de tu proveedor.
- **Conserva los XML.** El historial es la línea base: sin él, no hay forma de saber si ese puerto abierto es nuevo.
- **Escanea desde fuera.** Cuando auditas exposición a internet, haz el escaneo desde una red externa a la tuya, no desde dentro.

## Conclusión

`nmap` es sencillo de lanzar y fácil de malinterpretar. Lo que lo convierte en una herramienta de auditoría, y no en un juguete, es el método: descubrir hosts, escanear todos los puertos relevantes, identificar servicios, interpretar bien los estados `closed`, `filtered` y `open|filtered`, y guardar cada resultado para compararlo con el siguiente. El próximo paso natural es automatizar el script de arriba y tratar cualquier diferencia como una pregunta que alguien debe responder.

> [!NOTE]
> ✍️ Transparencia: Este artículo ha sido creado con el apoyo de herramientas de inteligencia artificial. Toda la información técnica ha sido revisada y validada por el autor antes de su publicación.
