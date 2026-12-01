---
title: App Store
parent: App e funzioni
nav_order: 3
---

# App Store

![App Store]({{ site.shots }}/app-store.jpg)

L'App Store di Horizon OS riunisce in un'unica finestra:

- **In evidenza** e **categorie**, da un catalogo curato di app verificate;
- **ricerca** nel catalogo, su **Flathub** e nei repository **APT** di Ubuntu;
- **Installa** / **Rimuovi** con la barra di avanzamento;
- **aggiornamenti** delle app installate.

Installare o rimuovere chiede la password di amministratore. Il componente privilegiato accetta solo
nomi di pacchetto e ID Flatpak validi.

Il catalogo è il file [`apps/appstore/catalog.json`]({{ site.repo }}/blob/main/apps/appstore/catalog.json)
della repo: per proporre un'app basta modificarlo con una pull request.
