---
title: Note di rilascio
nav_order: 5
---

# Note di rilascio

Le versioni pubblicate, con i file da scaricare, sono nella
[pagina delle release]({{ site.repo }}/releases). Qui c'è lo storico delle novità, dalla più recente.
Le note vengono da `releases/VERSIONE.md` della repo.

## 0.2.6

- Horizon Kinect funziona anche con i telefoni e gli altri tablet Android (5.0 o successivi): app HorizonKinect-0.2.1.apk
- Horizon Kinect sul PC: risoluzioni per telefono (2400 × 1080 e 1600 × 720)
- Horizon Kinect sul tablet o telefono: zoom a due dita e schermo del PC sempre in orizzontale

## 0.2.5

- Nuova app Horizon Kinect: lo schermo del tablet diventa il secondo schermo del PC (anche con il touch)
- Aggiornamenti via Internet: Horizon OS controlla ogni 6 ore le nuove versioni pubblicate e le scarica da solo; nell'app Aggiornamenti c'è il pulsante "Cerca online"
- Gli aggiornamenti scaricati da Internet sono verificati con la stessa firma delle ISO di aggiornamento

## 0.2.4

- Installer: se l'orologio del PC è sbagliato (tipico dei PC vecchi) viene corretto con l'ora della rete, così il download dei pacchetti non fallisce
- Ora di sistema sincronizzata da Internet (systemd-timesyncd)
- Installer: messaggio più chiaro se non riesce a scaricare l'elenco dei pacchetti

## 0.2.3

- Chi aggiorna riceve la barra delle applicazioni a pillola: sospesa sopra il bordo dello schermo, arrotondata e traslucida

## 0.2.2

- La nuova barra delle applicazioni arriva anche a chi aggiorna, subito dopo l'aggiornamento e senza riavviare
- Il pulsante Start viene aggiornato anche se il tema o l'icona erano stati cambiati da versioni precedenti

## 0.2.1

- Nuova barra delle applicazioni: sospesa e arrotondata, con il pulsante Start e le icone delle app in cerchi
- Horizon Workstation: installer e pagina finale con i testi e i colori blu di Workstation, nuovo sfondo
- Sui PC sotto i requisiti minimi (7 GB di RAM, 4 thread) l'installer propone solo Horizon Workstation
- Aggiornamenti: messaggio più chiaro se si sceglie la ISO di installazione invece di quella di aggiornamento

## 0.2.0

- Nuova app Aggiornamenti: installa le nuove versioni di Horizon OS da ISO di aggiornamento, anche senza Internet
- Le ISO vanno nella cartella Aggiornamenti della home, in Scaricati (LocalSend) o su una chiavetta USB
- Ogni ISO è firmata e verificata prima dell'installazione; arriva una notifica quando ne trovi una nuova
- I componenti di Horizon sono ora gestiti dal pacchetto horizon-os-core
- Aggiornamenti di sicurezza e correzioni dei pacchetti Ubuntu 26.04

## 0.1.0

Prima versione: installer Calamares con Essential, Tipica e MAX, selettore dei driver grafici,
Specsheet, Neo Diagnostics, App Store, profili Neo, tema viola, avvio con Secure Boot.
