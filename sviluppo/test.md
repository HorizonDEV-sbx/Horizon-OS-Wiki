---
title: Test
parent: Sviluppo e build
nav_order: 3
---

# Test

## Avvio in VM

```bash
make firmware      # estrae OVMF (UEFI, e UEFI Secure Boot con chiavi Microsoft)
make test-uefi     # UEFI senza Secure Boot
make test-sb       # UEFI con Secure Boot attivo
make test-bios     # BIOS legacy
make test-desktop  # UEFI + Plasma: RAM a riposo 120 s dopo l'avvio
```

Il test pilota GRUB dalla seriale, avvia il sistema live e controlla os-release, stato di Secure Boot,
assenza di snap, unità systemd fallite e RAM usata. Log e screenshot in `tests/runs/`.

## Installazione completa automatica

```bash
python3 tests/install-test.py typical    # anche: essential, max, workstation  (--fw sb per Secure Boot)
```

Avvia la ISO in QEMU con un disco vuoto e compila l'installer con clic e tasti reali (credenziali di
prova in `tests/fixtures/autotest.env`). Poi avvia il sistema installato e verifica pacchetti, browser
predefinito, voce EFI, servizi falliti e RAM a riposo. `tests/vm.py` permette di pilotare una VM a mano.

## Test unitari

Girano anche su macOS:

```bash
make test-unit     # Neo Diagnostics, profili Neo, aggiornamenti
```

I test degli aggiornamenti con ISO vere richiedono `xorriso` e `openssl` con Ed25519. Su macOS girano
nel container:

```bash
docker run --rm --platform linux/amd64 --entrypoint python3 -v "$PWD":/src horizon-os-builder /src/tests/test_updater.py
```

Prova completa dell'aggiornamento in VM: `python3 tests/update-test.py bootstrap`, poi `verify`.

## Stato delle verifiche

Il file [`docs/ACCEPTANCE.md`]({{ site.repo }}/blob/main/docs/ACCEPTANCE.md) elenca cosa è verificato
in VM, cosa su hardware reale e cosa resta da provare: driver NVIDIA su RTX, PC Neo reali, Wi-Fi,
audio, sospensione, monitor ad alta frequenza.
