---
title: Installazione
parent: Guida utente
nav_order: 2
---

# Installazione
{: .no_toc }

1. TOC
{:toc}

{: .warning }
L'installazione può cancellare il disco scelto. Salva prima i tuoi file.

## 1. Scarica la ISO

Dalla [pagina delle release]({{ site.repo }}/releases/latest) scarica:

- `horizon-os-VERSIONE-amd64.iso`, l'immagine di installazione;
- `horizon-os-VERSIONE-amd64.iso.sha256`, per controllare il download.

Non confonderla con `horizon-update-…iso`: quella serve solo per [aggiornare]({% link guida/aggiornare.md %})
un sistema già installato.

## 2. Controlla il download

Metti i due file nella stessa cartella e, da un terminale (macOS o Linux):

```bash
shasum -a 256 -c horizon-os-VERSIONE-amd64.iso.sha256
```

Deve rispondere `OK`. Su Windows: `certutil -hashfile horizon-os-VERSIONE-amd64.iso SHA256` e confronta
il risultato con il contenuto del file `.sha256`.

## 3. Scrivi la chiavetta USB

Usa un programma che scriva l'immagine così com'è, per esempio **balenaEtcher** (Windows, macOS,
Linux) o **Rufus** in modalità "DD" (Windows). In alternativa, con **Ventoy** basta copiare la ISO
sulla chiavetta. Senza Ventoy, copiare la ISO come un normale file non basta: la chiavetta non si avvierebbe.

## 4. Avvia dalla chiavetta

Collega la chiavetta, accendi il PC e apri il menu di avvio (di solito F12, F11, F8 o Esc, dipende dal
produttore). Scegli la voce USB, in modalità UEFI se c'è.

Secure Boot può restare **attivo**: Horizon OS usa la stessa catena firmata di Ubuntu.

![Menu di avvio]({{ site.shots }}/avvio-grub.jpg)

{: .note }
Il supporto live avvia **solo l'installer**: non c'è la modalità "Prova". Chiudere l'installer spegne il PC.

## 5. L'installer

![Benvenuto]({{ site.shots }}/installer-benvenuto.jpg)

I passaggi sono: **Benvenuto → Posizione → Tastiera → Partizioni → Utente → Tipo di installazione →
Driver grafici → Riepilogo → Installazione**.

- **Benvenuto**: controlla spazio su disco, RAM, alimentazione e connessione a Internet.
  ![Controllo dei requisiti]({{ site.shots }}/installer-requisiti.jpg)
- **Partizioni**: "cancella disco" crea la partizione EFI e una partizione di sistema (ext4 di
  predefinito; si può scegliere btrfs o xfs). Non c'è una partizione di swap: Horizon usa **zram**,
  lo swap compresso in RAM.
- **Utente**: l'utente creato è amministratore (gruppo `sudo`).

### Tipo di installazione

![Tipo di installazione]({{ site.shots }}/installer-tipo.jpg)

| Tipo | Contenuto |
|---|---|
| **Essential** | driver grafici e Opera GX (browser predefinito) |
| **Tipica** | Essential + Steam, GameMode, MangoHud, Gamescope, GPU-Viewer, nvtop, Lutris, ProtonUp-Qt |
| **MAX** | Tipica + LACT, CoreCtrl, cpupower-gui, GOverlay, Claude Desktop, Heroic, Bottles |
| **Workstation** | [Horizon Workstation]({% link guida/workstation.md %}): driver open source, Firefox, tema blu, niente gaming |

### Driver grafici

![Driver grafici]({{ site.shots }}/installer-driver.jpg)

L'installer rileva la scheda video. Con una GPU NVIDIA propone i driver **NVIDIA ufficiali**
(versione open, moduli firmati da Canonical: funzionano con Secure Boot senza registrare chiavi);
altrimenti usa **Mesa** (AMD, Intel).

## 6. Fine

Alla fine dell'installazione togli la chiavetta e riavvia. Il registro dell'installazione è in
`/var/log/horizon/installer.log` nel sistema installato. Continua con il
[primo avvio]({% link guida/primo-avvio.md %}).
