# Plan Editorial — Diciembre 2026

> Generado el 2026-12-10. 1 artículo planificado.

## Análisis de gaps

Categorías con menos posts: Opinión (3), Software (3), Hardware (4). Hueco de contenido: backups con deduplicación/cifrado y almacenamiento (ZFS/Btrfs). Search Console (90 días) muestra que Proxmox es la temática con mejor posicionamiento (Helper-Scripts, posición 5-6), así que un post de Proxmox Backup Server enlaza con tráfico existente.

## Artículos planificados

### 1. Proxmox Backup Server: backups de VMs y LXC

- **Categoría:** Virtualización
- **Tags:** Proxmox, Backup, Homelab, Virtualización
- **Autor:** antonio
- **Posts relacionados:** proxmox-ve-hipervisor-casero, proxmox-ve-helper-scripts-guia-buenas-practicas, backup-incremental-rsync-servidores-linux
- **Fecha objetivo:** 2026-12-10
- **Tipo:** searchable
- **Brief:** Instalar PBS, crear datastore, conectarlo a Proxmox VE, programar backups con retención, verificación y restauración, y cifrado del lado del cliente. Incluye sección con las ventajas de PBS frente a otro software de backup (rsync, restic/Borg, vzdump a fichero): deduplicación a nivel de chunk, backups incrementales rápidos con dirty bitmap, verificación de integridad, integración nativa con Proxmox VE.
- **Estado:** completado
