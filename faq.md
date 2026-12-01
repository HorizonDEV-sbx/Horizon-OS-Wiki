---
title: FAQ e problemi
nav_order: 6
---

# FAQ e problemi
{: .no_toc }

1. TOC
{:toc}

## Installazione

### Posso provare Horizon OS senza installarlo?
No, il supporto live avvia solo l'installer: non c'è la modalità "Prova". Per provarlo senza toccare il
PC usa una macchina virtuale (UEFI, almeno 8 GB di RAM e 25 GB di disco).

### L'installer dice che manca la connessione
Internet serve durante l'installazione: browser, Steam e driver NVIDIA vengono scaricati dai
repository ufficiali. Collega un cavo di rete o scegli la Wi-Fi e riprova.

### Il download dei pacchetti fallisce su un PC vecchio
Spesso l'orologio del PC è sbagliato. Dalla 0.2.4 l'installer lo corregge da solo con l'ora della rete:
usa una ISO recente.

### Devo disattivare Secure Boot?
No. Horizon OS usa la catena firmata di Ubuntu, e i driver NVIDIA sono moduli firmati da Canonical.
Vedi [Secure Boot]({% link sviluppo/secure-boot.md %}).

### L'installer propone solo Horizon Workstation
Il PC ha meno di 7 GB di RAM o meno di 4 thread: è sotto i [requisiti]({% link guida/requisiti.md %})
per la versione gaming.

### Dove trovo il registro dell'installazione?
Nel sistema installato, in `/var/log/horizon/installer.log`.

## Uso

### Come installo altre app?
Con l'[App Store]({% link app/app-store.md %}), che cerca su Flathub e nei repository di Ubuntu. Snap
non è disponibile.

### Perché la RAM usata è più di 700 MB?
L'obiettivo iniziale era 700 MiB. In VM Horizon OS usa circa 1,1–1,25 GB a riposo, su hardware reale
circa 1,9 GB. Linux usa la RAM libera come cache e la restituisce quando serve.

### Qualcosa non funziona
Apri [Neo Diagnostics]({% link app/neo-diagnostics.md %}) e avvia la correzione: sistema servizi falliti,
pacchetti interrotti, spazio su disco, driver, rete e zram.

## Aggiornamenti

### Non arriva la notifica dell'aggiornamento
Il controllo online avviene ogni 6 ore (dalla 0.2.5). Apri **Aggiornamenti → Cerca online** per
controllare subito, e verifica che `~/.config/horizon/update-online.conf` non contenga `enabled=false`.

### L'app dice che ho scelto la ISO sbagliata
Hai scelto `horizon-os-…iso`. Per aggiornare serve `horizon-update-…iso`.

### La ISO di aggiornamento viene rifiutata
La firma o un file non corrispondono: il file è danneggiato o non è ufficiale. Scaricalo di nuovo
dalla [pagina delle release]({{ site.repo }}/releases). Il registro è in `/var/log/horizon/update.log`.

## Altro

### Funziona su tablet o Mac con chip Apple?
La ISO per PC è solo per processori x86 a 64 bit. Per il Lenovo Tab M10 FHD Plus c'è
[Horizon OS Tablet]({% link app/tablet.md %}); su un Mac con Apple Silicon puoi solo *compilare*
la ISO ([Compilare la ISO]({% link sviluppo/build.md %})).

### Horizon OS è affiliato a Ubuntu o KDE?
No. Horizon OS è basato su Ubuntu 26.04 LTS e KDE Plasma, ma non è affiliato a Canonical né a KDE.
