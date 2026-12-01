---
title: Compilare la ISO
parent: Sviluppo e build
nav_order: 1
---

# Compilare la ISO

## Requisiti

- **Docker**: su Linux x86_64, oppure su macOS con Apple Silicon. Lì il container gira come
  `linux/amd64` emulato, più lento.
- Circa **25 GB** liberi nel volume Docker.
- Per i test: `qemu-system-x86_64` e `python3`.

## Comandi

```bash
git clone https://github.com/HorizonDEV-sbx/Horizon-OS.git
cd Horizon-OS
make iso                     # build incrementale: riusa il chroot nel volume Docker "horizon-os-work"
make iso-clean               # build da zero (riproducibile)
make stage FROM=90 TO=95     # ri-esegue solo alcuni stage (es. squashfs + ISO)
make shell                   # shell nel container di build
```

Risultato:

- `out/horizon-os-VERSIONE-amd64.iso` con il suo `.sha256`;
- `out/updates/horizon-update-VERSIONE-amd64.iso`, la ISO di aggiornamento, firmata con la chiave
  `keys/horizon-update.key`. La chiave si crea una volta con `make update-key` e **non** va in git.

## Gli stage

`build/build.sh` esegue in ordine gli script di `build/stages/`:

| Stage | Cosa fa |
|---|---|
| `10-bootstrap` | debootstrap minbase di Ubuntu 26.04 |
| `20-base` | repository, blocco di snap e telemetria, kernel, identità in os-release |
| `30-desktop` | Plasma 6 ridotto, esclusioni dpkg, servizi disattivati, Flathub, zram |
| `35-apps` | LocalSend (deb ufficiale, verificato con sha256), nomi Horizon nel menu |
| `40-branding` | logo, Plymouth, tema GRUB, colori e aspetto di Plasma, sfondo, SDDM, GTK |
| `50-installer` | Calamares, sessione dell'installer, script di installazione |
| `60-horizon-apps` | le app di Horizon (Specsheet, Neo Diagnostics, App Store…) e i profili Neo |
| `85-core` | pacchetto `horizon-os-core` con tutti i file di Horizon |
| `90-squashfs` | pulizia e `filesystem.squashfs` |
| `95-iso` | ISO ibrida UEFI (Secure Boot) / BIOS con xorriso |
| `97-update-iso` | ISO di aggiornamento firmata |

## Sviluppo rapido delle app

Per provare le app senza ricostruire la ISO, in una VM con Horizon OS:

```bash
python3 tests/dev-push.py
python3 -m http.server 18765 --bind 127.0.0.1 --directory out/devpush
```

e nella VM:

```bash
curl -s -o ~/i.sh http://10.0.2.2:18765/install.sh && sudo bash ~/i.sh
```
