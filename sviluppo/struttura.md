---
title: Struttura del repository
parent: Sviluppo e build
nav_order: 2
---

# Struttura del repository

```
build/            Dockerfile, orchestratore build.sh, lib.sh, stages/NN-*.sh, grub.cfg del live
config/           horizon.conf (nome, versione, colore), liste pacchetti, pin APT, esclusioni dpkg,
                  servizi disattivati, chiave pubblica degli aggiornamenti
rootfs-overlay/   file copiati così come sono nel sistema
branding/         sfondo, logo, icona Start, Plymouth, GRUB, tema Plasma e Aurorae, default KDE/GTK
installer/        Calamares (impostazioni, moduli, branding), script di installazione, profili Tipica/MAX
apps/             common (modulo QML org.horizon.ui), specsheet, neo-diagnostics, appstore, updater, kinect
neo/              profili hardware Neo
tablet/           Horizon OS Tablet: launcher, Kinect per Android, immagine di sistema
tests/            test QEMU automatici e test unitari
releases/         note di rilascio (VERSIONE.md) e manifest dei pacchetti (VERSIONE.manifest)
docs/             sito di presentazione (GitHub Pages) e documenti tecnici
```

## Dove cambiare le cose

| Voglio cambiare… | File |
|---|---|
| nome, versione, colore principale | `config/horizon.conf` |
| pacchetti installati o rimossi | `config/packages/*.list` |
| pacchetti di Tipica e MAX | `installer/profiles/*.apt`, `*.flatpak` |
| pagine dell'installer | `installer/calamares/branding/horizon/` |
| app del catalogo dell'App Store | `apps/appstore/catalog.json` |
| profili Neo | `neo/profiles/*.json` |
| sfondo e logo | `branding/assets/` ([Grafica]({% link sviluppo/branding.md %})) |
