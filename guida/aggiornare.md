---
title: Aggiornare Horizon OS
parent: Guida utente
nav_order: 4
---

# Aggiornare Horizon OS

Horizon OS si aggiorna con le **ISO di aggiornamento** (`horizon-update-VERSIONE-amd64.iso`), firmate
e verificate prima dell'installazione. Ci sono due modi per riceverle. Installare resta sempre una tua
scelta.

## Via Internet (dalla 0.2.5)

Ogni 6 ore Horizon OS controlla le release pubblicate su GitHub. Se ne trova una nuova, scarica la ISO
di aggiornamento in `~/Aggiornamenti`, ne controlla la firma e mostra la notifica
**"Horizon OS VERSIONE disponibile"**. Per controllare subito: app **Aggiornamenti → Cerca online**.

Per disattivare il controllo online scrivi `enabled=false` in `~/.config/horizon/update-online.conf`.

## Senza Internet

1. Porta la ISO di aggiornamento sul PC in uno di questi modi:
   - con **LocalSend**: finisce in `~/Scaricati`;
   - copiandola in **`~/Aggiornamenti`** (la cartella c'è già nella home);
   - su una **chiavetta USB**, nella cartella principale o in `Aggiornamenti/`.
2. Arriva la notifica. In alternativa apri **Aggiornamenti** dal menu, oppure usa **Scegli un file…**.
3. **Installa** → password di amministratore → avanzamento → **Riavvia ora**.

Durante l'installazione sospensione e spegnimento sono bloccati e la finestra non si chiude.

## Da Horizon OS 0.1.0

La 0.1.0 non ha ancora l'app Aggiornamenti. Usa lo strumento contenuto nella ISO:

```bash
sudo mkdir -p /mnt/upd && sudo mount -o loop,ro ~/Aggiornamenti/horizon-update-VERSIONE-amd64.iso /mnt/upd
sudo /mnt/upd/tools/horizon-update apply ~/Aggiornamenti/horizon-update-VERSIONE-amd64.iso --trust-iso-key
sudo umount /mnt/upd && sudo reboot
```

{: .warning }
`--trust-iso-key` si fida della chiave contenuta nella ISO stessa: usalo solo con ISO scaricate dalle
release ufficiali. Dalla 0.2.0 in poi basta l'app, che usa la chiave installata nel sistema.

Dettagli tecnici nella pagina dell'app [Aggiornamenti]({% link app/aggiornamenti.md %}).
