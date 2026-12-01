---
title: Nuova versione e pubblicazione
parent: Sviluppo e build
nav_order: 4
---

# Nuova versione e pubblicazione

## 1. Prepara la versione

1. In `config/horizon.conf` cambia `HORIZON_VERSION`. `UPDATE_BASE` resta la versione più vecchia da
   cui si può aggiornare: il suo `releases/BASE.manifest` deve essere in git.
2. Scrivi le novità in `releases/VERSIONE.md`. Le righe che iniziano con `- ` vengono mostrate
   nell'app Aggiornamenti.
3. Compila e salva in git le note e il manifest generato:

```bash
make iso
git add releases/VERSIONE.md releases/VERSIONE.manifest
```

ISO di prova senza cambiare versione: `make update-test VERSION=0.2.1-test` (in `out/updates-test/`).

## 2. Pubblica la release

I PC con Horizon OS (dalla 0.2.5) e le app di Horizon OS Tablet controllano da soli le
[release GitHub]({{ site.repo }}/releases). Per distribuire una versione:

1. Crea una release con tag `vVERSIONE` e titolo `Horizon OS VERSIONE`. Come descrizione puoi usare
   `releases/VERSIONE.md`.
2. Allega i file:

| File | Da | Chi lo usa |
|---|---|---|
| `horizon-update-VERSIONE-amd64.iso` + `.sha256` | `out/updates/` | i PC con Horizon OS, che lo scaricano da soli |
| `horizon-os-VERSIONE-amd64.iso` + `.sha256` | `out/` | le nuove installazioni |
| `HorizonLauncher-VERSIONE.apk`, `HorizonKinect-VERSIONE.apk` | `tablet/work/out/app/` | tablet e telefoni |

3. **Non** segnarla come pre-release: le pre-release vengono ignorate.

Ogni file deve stare sotto i 2 GB, il limite di GitHub per file.

## Le chiavi di firma

| Chiave | Firma | Dove |
|---|---|---|
| `keys/horizon-update.key` | le ISO di aggiornamento (Ed25519) | solo sul PC di build |
| `keys/horizon-tablet.jks` | gli APK del tablet | solo sul PC di build |

{: .warning }
Le chiavi non vanno mai in git. **Tienine una copia di sicurezza**: senza la stessa chiave i sistemi
già installati rifiutano le ISO di aggiornamento nuove e gli APK non si installano sopra i precedenti.
