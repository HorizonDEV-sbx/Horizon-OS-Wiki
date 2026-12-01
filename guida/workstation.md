---
title: Horizon Workstation
parent: Guida utente
nav_order: 5
---

# Horizon Workstation

![Horizon Workstation]({{ site.shots }}/desktop-workstation.jpg)

Horizon Workstation è la variante di Horizon OS per il lavoro. Si sceglie nell'installer, alla pagina
**Tipo di installazione**.

| | Horizon OS | Horizon Workstation |
|---|---|---|
| Colore | viola `#cc4df0` | blu `#68b2f7`, con il suo sfondo |
| Browser | Opera GX | Firefox (repository ufficiale Mozilla) |
| Driver grafici | NVIDIA ufficiali o Mesa | sempre driver open source, anche con GPU NVIDIA |
| Software per il gaming | con Tipica e MAX | nessuno |

![Installer di Workstation]({{ site.shots }}/installer-workstation.jpg)

- Sui PC sotto i requisiti minimi (meno di 7 GB di RAM o di 4 thread) l'installer propone solo Workstation.
- Il nome del sistema diventa "Horizon Workstation" (`VARIANT_ID=workstation` in `/etc/os-release`).
- Gli aggiornamenti sono gli stessi di Horizon OS: la variante viene riapplicata dopo ogni aggiornamento.
