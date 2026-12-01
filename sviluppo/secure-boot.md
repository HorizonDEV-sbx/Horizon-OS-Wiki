---
title: Secure Boot
parent: Sviluppo e build
nav_order: 6
---

# Secure Boot

Horizon OS non ri-firma nessun binario: la ISO usa la stessa catena della ISO ufficiale di Ubuntu.

```
shimx64.efi.signed   firmato Microsoft
  → gcdx64.efi.signed  (GRUB) firmato Canonical
    → kernel            firmato Canonical
```

Per NVIDIA si usano i moduli precompilati e firmati da Canonical
(`nvidia-driver-*-open` + `linux-modules-nvidia-*-open-generic`), quindi non serve registrare chiavi
MOK. Il sistema funziona con Secure Boot attivo, verificato con `make test-sb` e con un'installazione
MAX in VM.
