---
title: Contribuire
parent: Sviluppo e build
nav_order: 7
---

# Contribuire

- **Segnalare un problema**: apri una [issue]({{ site.repo }}/issues) con la versione di Horizon OS e,
  se puoi, l'output di `horizon-specsheet --text` e il registro interessato (per esempio
  `/var/log/horizon/installer.log` o `/var/log/horizon/update.log`).
- **Proporre una modifica**: fai un fork, crea un branch e apri una pull request verso `main`.
  Prima prova la build (`make iso`) e i test unitari (`make test-unit`).
- **Migliorare questa wiki**: ogni pagina ha in fondo il link "Modifica questa pagina su GitHub".
  La wiki sta nella repo [Horizon-OS-Wiki](https://github.com/HorizonDEV-sbx/Horizon-OS-Wiki).

Horizon OS è distribuito con licenza [GNU GPL versione 3]({{ site.repo }}/blob/main/LICENSE). I
pacchetti di Ubuntu, KDE e i programmi di terze parti mantengono le licenze dei loro autori.
