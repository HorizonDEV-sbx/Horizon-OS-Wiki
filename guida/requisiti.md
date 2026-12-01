---
title: Requisiti
parent: Guida utente
nav_order: 1
---

# Requisiti

## PC

| | Minimo |
|---|---|
| Processore | 64 bit (amd64): Intel Core i3-5005U / i5-5200U / i7-5500U o successivi, AMD Ryzen 3000 o successivi |
| RAM | 8 GB |
| Disco | 25 GB liberi |
| Avvio | UEFI (anche con Secure Boot attivo) oppure BIOS legacy |
| Internet | **necessaria durante l'installazione** |

- Sotto i 7 GB di RAM o con meno di 4 thread l'installer propone solo
  [Horizon Workstation]({% link guida/workstation.md %}), più leggera.
- I PC Neo certificati ricevono ottimizzazioni in più ([profili Neo]({% link app/neo-diagnostics.md %}#profili-hardware-neo)),
  ma non sono necessari: Horizon OS funziona su qualsiasi PC compatibile.
- Horizon OS per PC **non** funziona su tablet e telefoni con processore ARM. Per il Lenovo Tab M10 FHD
  Plus c'è [Horizon OS Tablet]({% link app/tablet.md %}).

## Perché serve Internet

Opera GX, Firefox, Steam, i driver NVIDIA, LACT e Claude Desktop vengono scaricati dai repository
ufficiali durante l'installazione: la ISO non li ridistribuisce. I Flatpak scelti si installano al
primo avvio con la rete. Se l'orologio del PC è sbagliato (capita sui PC vecchi), dalla 0.2.4
l'installer lo corregge con l'ora della rete.

## Per la chiavetta

Una chiavetta USB da almeno 4 GB (la ISO pesa circa 1,8 GB). Il suo contenuto viene cancellato.
