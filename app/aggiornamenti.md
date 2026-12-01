---
title: Aggiornamenti
parent: App e funzioni
nav_order: 4
---

# Aggiornamenti

![Aggiornamenti]({{ site.shots }}/app-aggiornamenti.jpg)

L'app **Aggiornamenti** installa le nuove versioni di Horizon OS dalle ISO di aggiornamento, scaricate
da Internet o portate a mano. Come usarla: [Aggiornare Horizon OS]({% link guida/aggiornare.md %}).

## Da terminale

```bash
horizon-update scan                    # cerca ISO di aggiornamento
horizon-update info FILE.iso           # versione, novità, da quale versione si aggiorna
sudo horizon-update apply FILE.iso     # installa
horizon-update status                  # versione attuale e cronologia
```

Registro: `/var/log/horizon/update.log`. Cronologia: `/var/lib/horizon/update-history.jsonl`.

## Sicurezza

- Ogni ISO contiene `SHA256SUMS` (l'hash di ogni file) firmato con **Ed25519** (`SHA256SUMS.sig`).
  La chiave pubblica è installata in `/usr/share/horizon/keys/horizon-update.pub`.
- Prima di installare, l'app verifica la firma, l'hash di **ogni** file e che non ci siano file non
  firmati. Una ISO modificata o danneggiata viene rifiutata, anche se arriva da GitHub.
- Come sorgente dei pacchetti si usa **solo** la ISO. L'aggiornamento si ferma se dovesse rimuovere
  pacchetti installati, salvo quelli previsti.

## Cosa contiene una ISO di aggiornamento

| Percorso | Contenuto |
|---|---|
| `horizon-update.json` | versione, versione minima di partenza, novità |
| `repo/` | pacchetti Ubuntu cambiati, pacchetti nuovi, `horizon-os-core` |
| `scripts/post-update` | eseguito alla fine (splash di avvio, menu GRUB) |
| `tools/` | `horizon-update` e la chiave pubblica, per le versioni senza app |
| `SHA256SUMS`, `SHA256SUMS.sig` | hash e firma |

Un aggiornamento è **cumulativo**: contiene tutto ciò che è cambiato dalla versione minima di partenza
(oggi la 0.2.0), quindi si possono saltare versioni.

Tutti i file di Horizon (app, tema, splash, configurazione) stanno nel pacchetto `horizon-os-core`:
un aggiornamento sostituisce quelli cambiati e cancella quelli eliminati.
