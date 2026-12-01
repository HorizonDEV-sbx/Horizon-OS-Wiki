---
title: Neo Diagnostics
parent: App e funzioni
nav_order: 2
---

# Neo Diagnostics
{: .no_toc }

1. TOC
{:toc}

![Neo Diagnostics]({{ site.shots }}/app-neo-diagnostics.jpg)

Neo Diagnostics controlla il sistema, corregge da solo i problemi comuni e tiene la **cronologia** di
cosa ha corretto. Per correggere chiede la password di amministratore.

## Cosa controlla

| Controllo | Correzione automatica |
|---|---|
| Servizi di sistema falliti | li azzera e li riavvia, poi verifica |
| Pacchetti danneggiati o installazioni interrotte | `dpkg --configure -a`, `apt-get -f install` |
| Spazio su disco (meno di 5 GB o del 10%) | pulisce cache APT, kernel vecchi, log oltre 200 MB, runtime Flatpak inutilizzati |
| Driver grafici | GPU NVIDIA senza driver → li installa; segnala problemi con Secure Boot |
| Rete (interfacce "unmanaged") | corregge NetworkManager e lo riavvia |
| zram | riattiva lo swap compresso |
| Flathub e Flatpak scelti nell'installazione | aggiunge Flathub, completa le installazioni in sospeso |
| Profilo hardware Neo | lo riapplica |
| Errori dall'ultimo avvio | solo informativo |

Da terminale:

```bash
horizon-neo-diagnostics          # solo analisi
sudo horizon-neo-diagnostics --fix
```

Sui PC Neo gira da solo 10 minuti dopo l'avvio e poi ogni giorno. Registri:
`/var/log/horizon/neo-diagnostics.log` (leggibile) e `/var/log/horizon/neo-diagnostics.jsonl`
(la cronologia mostrata nell'app).

## Profili hardware Neo

I profili Neo sono **ottimizzazioni aggiuntive** per i PC Neo certificati, non requisiti.

| Profilo | CPU | RAM | Disco | GPU | Ottimizzazioni |
|---|---|---|---|---|---|
| Neo Starter | Intel i3 14ª gen | 16 GB DDR4 | SSD SATA 512 GB | integrata | EPP `balance_performance`, mq-deadline, sysctl |
| Neo Basic | Intel i5 14ª gen | 16 GB DDR4 | NVMe 512 GB | integrata | EPP `balance_performance`, NVMe senza scheduler, sysctl |
| Neo Pro | Intel i7 14ª gen | 16 GB DDR4 | NVMe 1 TB | RTX 5070 | EPP `performance`, memoria video preservata in sospensione, `nvidia-drm.modeset=1`, cache shader 10 GB |

Per **tutti** i PC: scheduler I/O adatto al tipo di disco, zram e impostazioni del kernel per il gaming.

Il profilo si rileva a ogni avvio: prima dal nome del modello nel firmware (DMI), poi, se non c'è,
confrontando CPU, RAM, disco e GPU. Altrimenti vale "PC generico".

```bash
/usr/lib/horizon/neo-profile detect   # cosa verrebbe rilevato
/usr/lib/horizon/neo-profile status
```

Il risultato compare anche in [Specsheet]({% link app/specsheet.md %}).
