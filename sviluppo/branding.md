---
title: Grafica e colori
parent: Sviluppo e build
nav_order: 5
---

# Grafica e colori

Tutti gli asset grafici sono in `branding/assets/`. Lo stage 40 ne genera tutte le varianti: icone da
16 a 256 px, logo di Plymouth e GRUB, sfondi di Plasma, SDDM, schermata di blocco e GRUB.

| File | Uso | Formato consigliato |
|---|---|---|
| `wallpaper.jpg` (o `.png`) | sfondo di desktop, login, blocco, GRUB | JPEG baseline 16:9, almeno 2560×1440 |
| `wallpaper-workstation.jpg` | lo stesso, per Horizon Workstation | JPEG 16:9 |
| `logo.svg` | logo di sistema, Plymouth, GRUB, "Info sul sistema" | SVG quadrato (viewBox 0 0 256 256) |
| `start-icon.svg` | icona del pulsante Start | SVG quadrato |

I file con prefisso `PLACEHOLDER-` sono provvisori: aggiungi il file **senza** prefisso (per esempio
`branding/assets/logo.svg`), che ha la precedenza, e ricostruisci:

```bash
make stage FROM=40 TO=97
```

## Il colore

Il viola `#cc4df0` è definito in `config/horizon.conf`, nello schema colori
`branding/plasma/color-schemes/HorizonDark.colors` (`DecorationFocus`, `Selection`) e in
`branding/xdg/kdeglobals` (`AccentColor`).

Horizon Workstation non ha file suoi: `build/variant.py` genera da tutti i file del tema una versione
blu (`#cc4df0` → `#68b2f7`) e la installa in `/usr/share/horizon/variants/workstation`.

## Finestre

La decorazione è il tema **Aurorae "Horizon"** (`branding/aurorae/Horizon`), con i pulsanti rotondi a
sinistra in stile macOS.
