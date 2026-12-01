---
title: Horizon OS Tablet
parent: App e funzioni
nav_order: 6
---

# Horizon OS Tablet
{: .no_toc }

1. TOC
{:toc}

![Horizon OS Tablet]({{ site.shots }}/tablet-home.jpg)

Horizon OS Tablet porta lo stile di Horizon sul **Lenovo Tab M10 FHD Plus (TB-X606X)**. Sostituisce
Android di Lenovo con **Android 14 (LineageOS 21 GSI)**. Include l'animazione di avvio Horizon,
**Horizon Launcher** (barra a pillola, pulsante Start, app fissate nei cerchi, orologio grande),
i colori viola, Google Play e [Horizon Kinect]({% link app/kinect.md %}).

{: .warning }
Sbloccare il bootloader **cancella tutti i dati** del tablet. La procedura viene dalla comunità e non è
supportata da Lenovo. Horizon OS Tablet non è ancora stato provato su un TB-X606X reale: la prima
installazione è una prova. In fondo alla pagina c'è come tornare ad Android di Lenovo.

Il tablet ha un processore ARM: la ISO di Horizon OS per PC qui non funziona. I driver (Wi-Fi, schermo,
touch, LTE, fotocamera) restano quelli di Lenovo; Horizon OS Tablet sostituisce solo la partizione system.

## File

Dalla [pagina delle release]({{ site.repo }}/releases):

| File | Cosa è |
|---|---|
| `horizon-os-tablet-VERSIONE-arm64_bgN.img.gz` | il sistema (da decomprimere) |
| `vbmeta-disabled.img` | disattiva la verifica dell'immagine di Lenovo |
| `horizon-os-tablet-VERSIONE-arm64_bgN.sha256` | impronte per controllare i file |

## Prima di iniziare

- Batteria sopra il 50% e un cavo USB-C che trasferisce dati.
- Sul computer, `adb` e `fastboot`. Su Mac: `brew install android-platform-tools`. Su Windows:
  "SDK Platform-Tools" dal sito Android Developers, più il driver USB di Lenovo.
- Salva foto e documenti. Il tablet deve avere l'ultimo aggiornamento Lenovo (Android 10).

```bash
shasum -a 256 -c horizon-os-tablet-VERSIONE-arm64_bgN.sha256
gunzip -k horizon-os-tablet-VERSIONE-arm64_bgN.img.gz
```

## 1. Opzioni sviluppatore

**Impostazioni → Info sul tablet** → tocca 7 volte **Numero build**. Poi in
**Impostazioni → Sistema → Opzioni sviluppatore** attiva **Sblocco OEM** e **Debug USB**. Collega il
tablet, accetta "Consentire il debug USB?" e controlla:

```bash
adb devices
```

## 2. Sblocco del bootloader (cancella tutto)

```bash
adb reboot bootloader
fastboot flashing unlock
```

Conferma sul tablet con i tasti del volume e il tasto di accensione, poi `fastboot reboot`. Completa
in fretta la configurazione (senza account) e riattiva **Debug USB**.

## 3. Installazione

```bash
adb reboot bootloader
fastboot --disable-verity --disable-verification flash vbmeta vbmeta-disabled.img
fastboot flash system horizon-os-tablet-VERSIONE-arm64_bgN.img
```

Se `fastboot` risponde che la partizione system non esiste, passa a fastbootd e ripeti:

```bash
fastboot reboot fastboot
fastboot flash system horizon-os-tablet-VERSIONE-arm64_bgN.img
```

Poi azzera i dati (obbligatorio: Android 14 cifra i dati in modo diverso da Lenovo) e riavvia:

```bash
fastboot -w
fastboot reboot
```

Il primo avvio dura qualche minuto.

## 4. Dopo il primo avvio

1. Completa la configurazione (lingua, Wi-Fi, account Google).
2. Sulla Home tocca **"Tocca qui per usare Horizon come schermata Home"** e scegli Horizon.
3. Tocca l'avviso del **tema scuro**.
4. In **Impostazioni → Phh Treble Settings → Misc**: *Bluetooth workarounds* = *Mediatek*, attiva
   *Use alternate way to detect headsets* e *Force headset switch*, poi riavvia.

**Start** apre il menu con tutte le app e la ricerca. **Tieni premuta** un'app per fissarla o
toglierla dalla barra. Tocca l'orologio della barra per le sveglie. Quando esce una versione nuova del
launcher, sulla Home compare "Disponibile Horizon …".

![Menu Start del tablet]({{ site.shots }}/tablet-start.jpg)

## Problemi noti

Segnalati dalla comunità con le GSI Android 13 e 14 su questo tablet:

- in video, fotocamera e GIF i colori possono apparire sbiaditi o verdastri;
- alcune app bancarie possono non funzionare;
- LTE, fotocamera e GPS non sono ancora verificati con Horizon OS Tablet.

## Tornare ad Android di Lenovo

Con **Lenovo Rescue and Smart Assistant** (LMSA, per Windows): *Rescue* → modello **TB-X606X** →
scarica e installa il firmware originale (i dati vengono cancellati). Solo dopo, se vuoi,
`fastboot flashing lock` richiude il bootloader. **Non** farlo con Horizon OS Tablet installato: il
tablet non si avvierebbe più.

Crediti: LineageOS, Andy Yan (GSI), TrebleDroid/phhusson e la comunità XDA del TB-X606.
