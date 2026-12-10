---
title: 'Proxmox Backup Server: backups de VMs y LXC'
description: 'Instala Proxmox Backup Server, conéctalo a Proxmox VE y programa backups cifrados con deduplicación, retención y restauración de VMs y LXC paso a paso.'
author: 'antonio'
pubDate: 2026-12-10
category: 'Virtualización'
tags: ['Proxmox', 'Backup', 'Homelab', 'Virtualización']
image: '../../assets/images/virt-pbs.jpg'
draft: true
---

Proxmox Backup Server (PBS) es el software de backup que el propio proyecto Proxmox ofrece para guardar máquinas virtuales, contenedores LXC y ficheros de hosts Linux en un repositorio con deduplicación, verificación de integridad y cifrado en el cliente. Si ya tienes un [hipervisor Proxmox VE](/blog/proxmox-ve-hipervisor-casero/), es la forma más directa de dejar de depender de copias manuales: tras conectarlo, los backups aparecen como un almacenamiento más del propio PVE y se restauran desde la misma interfaz. En esta guía lo instalas, lo conectas, programas la retención y, sobre todo, compruebas que puedes restaurar.

## Qué es PBS y qué lo diferencia de otros backups

PBS no guarda copias completas en ficheros. Divide los datos en trozos (_chunks_), identifica cada uno por su hash SHA-256 y solo almacena una vez los que ya existen. Según la [documentación técnica](https://pbs.proxmox.com/docs/technical-overview.html), las imágenes de disco de las VMs se parten en chunks de tamaño fijo (típicamente 4 MiB), mientras que las copias de ficheros usan chunks de tamaño dinámico calculados con un hash rodante. Cada snapshot referencia todos los chunks que necesita, así que es un backup completo a efectos de restauración, aunque la subida sea incremental.

Esto tiene varias consecuencias prácticas frente a otras opciones:

| Característica             | PBS                                          | `vzdump` a fichero (`.vma.zst`)     | restic / BorgBackup                          | rsync                                 |
| -------------------------- | -------------------------------------------- | ----------------------------------- | -------------------------------------------- | ------------------------------------- |
| Deduplicación              | Sí, por chunk, entre todas las VMs y CTs     | No, cada backup es un archivo nuevo | Sí, por chunk                                | No                                    |
| Incremental real en VMs    | Sí, con _dirty bitmap_ de QEMU               | No, copia completa en cada backup   | No conoce QEMU: lee los ficheros o la imagen | Solo ficheros modificados             |
| Cifrado en el cliente      | Sí (AES-256 GCM)                             | No, depende del almacenamiento      | Sí                                           | No (solo cifrado en tránsito por SSH) |
| Verificación de integridad | Jobs de verify programables                  | No incluida                         | `check` manual o programado                  | Manual                                |
| Integración con Proxmox VE | Nativa: UI, restauración de ficheros sueltos | Nativa                              | Ninguna, requiere scripts                    | Ninguna                               |
| Hosts que no son Proxmox   | Sí, con `proxmox-backup-client`              | No                                  | Sí, es su caso de uso                        | Sí                                    |

Las ventajas concretas de PBS frente a las demás son estas:

1. **Backups incrementales rápidos en VMs.** Según la documentación, las VMs de Proxmox VE pueden usar _dirty bitmaps_ que rastrean qué bloques cambiaron desde el último backup, de modo que no hace falta releer todo el disco para saber qué subir.
2. **Menos espacio.** Diez VMs con el mismo sistema base comparten la mayoría de sus chunks. Con `vzdump` a fichero, cada una ocupa lo suyo en cada copia.
3. **Restauración granular.** Puedes explorar un backup y extraer un fichero suelto desde la interfaz, sin restaurar la VM entera.
4. **Mantenimiento integrado.** Retención (prune), recolección de basura, verificación y sincronización con otro PBS remoto son tareas nativas, no scripts que mantener.
5. **Cifrado antes de salir del cliente.** El servidor PBS guarda datos que no puede leer, algo útil si el repositorio vive en una máquina de otra persona o en un sitio remoto.

La contrapartida existe: PBS solo tiene sentido dentro del ecosistema Proxmox (o con su cliente en hosts Linux), pide una máquina o disco dedicado y es un servicio más que mantener. Si lo que quieres es copiar el `/home` de un portátil o sincronizar con la nube, [rsync](/blog/backup-incremental-rsync-servidores-linux/) o [rclone](/blog/rclone-sincroniza-cifra-nube/) siguen siendo mejores herramientas. Para respaldar un clúster o un hipervisor casero con VMs y LXC, PBS es la opción pensada para ello.

> [!NOTE]
> PBS es software libre (AGPL) y puede usarse sin suscripción. La suscripción da acceso al repositorio enterprise y a soporte; el repositorio _no-subscription_ está pensado, según la documentación, para pruebas y uso no productivo.

## Arquitectura: quién habla con quién

Antes de instalar nada, conviene tener claro el flujo. El PVE (o un host con `proxmox-backup-client`) envía los datos al servidor PBS por HTTPS en el puerto 8007. El servidor los guarda en un _datastore_, que es simplemente un directorio sobre un sistema de ficheros local.

```text
┌─────────────────────┐          HTTPS :8007          ┌──────────────────────────┐
│  Proxmox VE (pve1)  │  ───────────────────────────► │  Proxmox Backup Server   │
│  ├── VM 100 (web)   │   chunks cifrados + manifest  │  (pbs1, máquina aparte)  │
│  ├── VM 101 (db)    │                               │  └── datastore "store1"  │
│  └── CT 200 (dns)   │                               │       ├── .chunks/       │
└─────────────────────┘                               │       ├── vm/100/...     │
                                                      │       └── ct/200/...     │
                                                      └────────────┬─────────────┘
                                                                   │ sync job (opcional)
                                                                   ▼
                                                      ┌──────────────────────────┐
                                                      │  PBS remoto (offsite)    │
                                                      └──────────────────────────┘
```

La documentación indica que instalar PBS directamente sobre el hipervisor [no está recomendado](https://pbs.proxmox.com/docs/installation.html): si el hipervisor falla, pierdes a la vez las VMs y sus copias. Lo ideal es un equipo aparte, aunque sea un mini PC modesto. Si solo tienes un nodo, al menos pon el datastore en un disco físico distinto del que contiene las VMs.

## Requisitos y preparación del almacenamiento

Los mínimos para evaluación según la documentación son una CPU de 64 bits con 2 núcleos, 2 GB de RAM y más de 8 GB de disco. Para uso real recomiendan al menos 4 núcleos, 4 GiB de RAM más 1 GiB adicional por cada TiB de almacenamiento, y 32 GiB o más para el sistema.

Sobre el disco de datos, la documentación recomienda almacenamiento local rápido con buen rendimiento de IOPS aleatorios, idealmente SSD empresariales. Como cada chunk es un fichero individual, la carga es de acceso aleatorio, de ahí esa recomendación. Si usas discos mecánicos, la guía aconseja una caché de metadatos, por ejemplo un _special device_ en espejo con ZFS. Con HDD sin caché, no esperes el mejor rendimiento en las tareas de mantenimiento.

El datastore debe estar en un sistema de ficheros `ext4`, `xfs` o `zfs`, según la [documentación de almacenamiento](https://pbs.proxmox.com/docs/storage.html). Prepara el disco antes de crear el datastore:

> [!WARNING]
> `mkfs` destruye todo lo que haya en el dispositivo. Comprueba con `lsblk` que `/dev/sdb` es realmente el disco vacío que quieres usar y no el del sistema.

```bash
# Identifica el disco destinado a los backups
lsblk -o NAME,SIZE,MODEL,MOUNTPOINT

# Crea el sistema de ficheros y móntalo de forma persistente
sudo mkfs.ext4 -L pbs-data /dev/sdb
sudo mkdir -p /mnt/datastore/store1
echo 'LABEL=pbs-data /mnt/datastore/store1 ext4 defaults 0 2' | sudo tee -a /etc/fstab
sudo mount -a
```

## Instalar PBS

La documentación recomienda el instalador ISO como método principal, así que descarga la imagen desde [proxmox.com](https://www.proxmox.com/en/downloads), arranca el equipo y sigue el asistente (es muy parecido al de Proxmox VE). En el momento de escribir esto, la versión estable es PBS 4.2, publicada en abril de 2026 y basada en Debian 13 «Trixie».

Si prefieres instalarlo sobre un Debian 13 limpio, añade el repositorio _no-subscription_ en formato deb822:

```bash
# Comprueba la sintaxis vigente en https://pbs.proxmox.com/docs/installation.html
sudo tee /etc/apt/sources.list.d/proxmox.sources <<'EOF'
Types: deb
URIs: http://download.proxmox.com/debian/pbs
Suites: trixie
Components: pbs-no-subscription
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
EOF

sudo apt update
sudo apt install proxmox-backup-server
```

El keyring `proxmox-archive-keyring` debe estar presente en tu Debian; la documentación indica cómo obtenerlo. Con el ISO, esto ya viene resuelto. Tras la instalación, la interfaz web está en `https://IP-DEL-SERVIDOR:8007` y el usuario inicial es `root@pam`.

## Crear el datastore

Puedes hacerlo desde la interfaz web (botón _Add Datastore_) o desde la línea de comandos:

```bash
sudo proxmox-backup-manager datastore create store1 /mnt/datastore/store1
```

La configuración queda en `/etc/proxmox-backup/datastore.cfg`.

### Un usuario dedicado para Proxmox VE

No conectes el PVE con `root@pam`. Crea un usuario en el realm propio de PBS y dale únicamente permiso de backup sobre ese datastore:

```bash
sudo proxmox-backup-manager user create pve@pbs --password 'una-contraseña-larga'
sudo proxmox-backup-manager acl update /datastore/store1 DatastoreBackup --auth-id pve@pbs
```

Según la [documentación de gestión de usuarios](https://pbs.proxmox.com/docs/user-management.html), el rol `DatastoreBackup` solo puede crear backups y restaurar los propios; la de almacenamiento precisa que el permiso `Datastore.Backup` permite crear, pero no borrar ni alterar backups existentes. Así, un PVE comprometido no puede borrar tus copias con esas credenciales. La documentación también recomienda usar _API tokens_ separados para cada host o clúster que haga backups, en lugar de la contraseña de un usuario.

Necesitarás además la huella (_fingerprint_) del certificado del servidor para que el PVE confíe en él:

```bash
sudo proxmox-backup-manager cert info | grep -i fingerprint
```

## Conectar PBS a Proxmox VE

En la interfaz web de Proxmox VE:

1. Ve a _Datacenter → Storage → Add → Proxmox Backup Server_.
2. Rellena el ID (por ejemplo `pbs-store`), la IP del servidor, el usuario `pve@pbs`, la contraseña, el nombre del datastore `store1` y la huella del certificado.
3. Si quieres cifrado en el cliente, configúralo en este mismo almacenamiento (lo tratamos justo después).

Desde ese momento `pbs-store` aparece como destino de backup y como origen de restauración.

## Cifrado en el cliente

La documentación del cliente explica que PBS soporta cifrado en el cliente con AES-256 en modo GCM. Los datos se cifran antes de salir del PVE, de modo que el servidor PBS solo ve chunks opacos. La clave se genera una vez y es la que descifra todo.

> [!IMPORTANT]
> Sin la clave, los backups cifrados son irrecuperables. La documentación lo dice claramente: sin ella los ficheros quedan inaccesibles, y recomienda guardarla separada del contenido que protege. Copia la clave a tu gestor de contraseñas o a un soporte offline **antes** de confiar en las copias. Si usas el cliente `proxmox-backup-client`, también puedes crear una _master key_ RSA que guarda una copia cifrada de la clave junto a cada backup.

En Proxmox VE puedes activar el cifrado en la interfaz web o por línea de comandos con `pvesm set pbs-store --encryption-key autogen`, que genera una clave sin contraseña. Según la [documentación de PVE](https://pve.proxmox.com/wiki/Storage:_Proxmox_Backup_Server), la clave se guarda en `/etc/pve/priv/storage/<ID-ALMACÉN>.enc`, accesible solo por root. Copia ese fichero a un lugar seguro ahora.

## Programar los backups

En Proxmox VE, ve a _Datacenter → Backup → Add_ y configura:

- **Storage:** `pbs-store`.
- **Schedule:** por ejemplo `02:00` a diario.
- **Selection mode:** _All_, o selecciona las VMs y CTs concretos.
- **Mode:** `Snapshot`.

Los modos de `vzdump` según la [documentación de PVE](https://pve.proxmox.com/wiki/Backup_and_Restore) son:

- **Snapshot:** copia los bloques con la VM encendida (_live backup_). Es la opción habitual.
- **Suspend:** suspende la VM antes de hacer el snapshot.
- **Stop:** apaga ordenadamente la VM, hace el backup y la arranca de nuevo.

Para que un backup en modo snapshot sea consistente a nivel de sistema de ficheros, instala el agente invitado (`qemu-guest-agent`) en cada VM y actívalo en sus opciones. Así Proxmox puede congelar el sistema de ficheros un instante durante la copia. En contenedores, el modo snapshot exige que todos los volúmenes estén en un almacenamiento que soporte snapshots (por ejemplo LVM-thin o ZFS). Si el tuyo no los soporta, usa el modo suspend, que copia los datos con rsync a una ubicación temporal, o el modo stop.

También puedes lanzar un backup manual desde la terminal del PVE, útil para la primera prueba:

```bash
# Backup de la VM 100 en modo snapshot
vzdump 100 --storage pbs-store --mode snapshot
```

El primer backup sube todo; los siguientes solo suben los chunks nuevos y por eso terminan mucho antes.

## Retención y mantenimiento en el servidor PBS

Aquí está la parte que más sorprende al empezar: **borrar un backup no libera espacio de inmediato**. El mantenimiento de PBS tiene tres tareas separadas, según la [documentación](https://pbs.proxmox.com/docs/maintenance.html), y ninguna sustituye a otra:

```text
  backup ──► prune ──► garbage collection ──► verify
    │          │               │                  │
    │          │               │                  └─ relee chunks y comprueba su hash
    │          │               └─ borra chunks que ningún snapshot referencia
    │          └─ elimina snapshots viejos (solo metadatos)
    └─ crea snapshot nuevo (sube solo chunks nuevos)
```

1. **Prune:** aplica la política de retención y elimina los snapshots que sobran. Solo borra metadatos (manifiesto, índices, logs, notas); los chunks siguen en disco.
2. **Garbage collection (GC):** recorre los índices, marca los chunks referenciados y elimina el resto. Para no borrar chunks que un backup en curso aún necesita, solo elimina los que llevan más de 24 horas y 5 minutos sin marcarse, de modo que el espacio puede tardar un día en liberarse.
3. **Verify:** relee los chunks y comprueba su integridad. La documentación recomienda reverificar todos los backups al menos una vez al mes.

Un ejemplo de retención razonable para un homelab, desde la CLI de PBS:

```bash
# Prune diario: 7 diarios, 4 semanales, 6 mensuales
sudo proxmox-backup-manager prune-job create poda-diaria \
  --store store1 --schedule daily \
  --keep-daily 7 --keep-weekly 4 --keep-monthly 6

# Garbage collection semanal (la documentación sugiere empezar por una frecuencia semanal)
sudo proxmox-backup-manager datastore update store1 --gc-schedule 'sat 03:00'
```

Los jobs de verificación se crean desde la web, en _Datastore → Verify Jobs_. Una combinación habitual es un job diario que verifique solo los backups nuevos y otro mensual que reverifique todos. Programa prune, GC y verify en horas distintas para que no compitan por el disco entre sí ni con la ventana de backups.

> [!TIP]
> Además del prune de PBS, el almacenamiento en Proxmox VE y los trabajos de backup tienen sus propias opciones de retención. La documentación indica que la retención definida en un trabajo de backup sobrescribe la del almacenamiento. Para evitar políticas contradictorias, elige un único sitio; en un PBS dedicado, mi preferencia es gestionarla en el servidor.

## Restaurar y comprobar que funciona

Un backup que nunca has restaurado es una suposición. Haz esta prueba antes de dar el sistema por bueno:

1. Lanza un backup manual de una VM no crítica.
2. En PBS, abre el datastore → _Content_ y confirma que aparece el snapshot con su tamaño y fecha.
3. En PVE, selecciona el almacenamiento `pbs-store` → _Backups_ y restaura el snapshot **con otro ID** (por ejemplo, el 900) para no pisar la VM original.
4. Arranca la copia restaurada y comprueba que el servicio funciona.

Desde la terminal, la restauración equivale a lo siguiente. El ID del backup tiene la forma `almacén:backup/vm/<vmid>/<fecha-UTC>` (formato que confirman mensajes del foro oficial de Proxmox, no la documentación), así que copia el tuyo en lugar de teclearlo:

```bash
# Lista el contenido del almacenamiento (copia de aquí el ID exacto del backup)
pvesm list pbs-store

# Restaura una VM con un nuevo ID
qmrestore pbs-store:backup/vm/100/2026-12-10T02:00:00Z 900 --storage local-lvm

# Restaura un contenedor
pct restore 901 pbs-store:backup/ct/200/2026-12-10T02:00:00Z --storage local-lvm
```

> [!TIP]
> Si solo necesitas recuperar un fichero (un `.conf` que borraste, por ejemplo), no restaures la VM entera: desde la lista de backups del PVE puedes usar la restauración de ficheros y descargar solo lo que necesitas.

## Siguientes pasos para una estrategia 3-2-1

Un único PBS en tu casa es una copia, no una estrategia. PBS incluye _sync jobs_ para replicar un datastore hacia otro servidor PBS (en otra casa, en un VPS o en un familiar), y, si has activado el cifrado en el cliente, el destino guarda chunks que no puede leer. Si montas una [VPN mesh con Tailscale](/blog/tailscale-vpn-mesh-sin-abrir-puertos/) entre ambas ubicaciones, no necesitas abrir puertos para sincronizar.

## Conclusión

Proxmox Backup Server resuelve en una herramienta lo que antes eran scripts de `vzdump`, `rsync` y cron: backups incrementales con deduplicación, cifrado en el cliente, verificación y restauración granular, todo integrado en la interfaz que ya usas para gestionar tus VMs. Los puntos clave: ponlo en una máquina o disco independiente, usa un usuario con permisos mínimos, guarda la clave de cifrado fuera del sistema, programa prune, GC y verify, y restaura de verdad una VM de prueba. Si además tiras de [scripts de la comunidad para desplegar servicios](/blog/proxmox-ve-helper-scripts-guia-buenas-practicas/), cada contenedor nuevo entra automáticamente en la política de backup si seleccionas _All_.

> [!NOTE]
> ✍️ Transparencia: Este artículo ha sido creado con el apoyo de herramientas de inteligencia artificial. Toda la información técnica ha sido revisada y validada por el autor antes de su publicación.
