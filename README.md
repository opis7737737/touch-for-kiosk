# TOUCH for Kiosk

**TOUCHX12 è il motore touch vero padre. TOUCHX11, TOUCHX32, TOUCHX86 e TOUCHX82 sono servizi figli di TOUCHX12.**
**TOUCHX12 is the parent real-touch engine. TOUCHX11, TOUCHX32, TOUCHX86 and TOUCHX82 are child services of TOUCHX12.**

Servizio touch per dispositivi kiosk Linux X11, Windows Kiosk e Android Kiosk.
Touch service for Linux X11, Windows Kiosk and Android Kiosk devices.

> Peso vero / Real size: circa **152 KB** per il pacchetto locale completo (misurato), **non 834 MB**, nessun file riempitivo.
> Questo repository contiene i **sorgenti**. Binari Linux, APK Android e ZIP non sono caricati qui (push solo testo UTF-8): compilali dai sorgenti.
> This repository contains **sources**. Linux binaries, the Android APK and the ZIP are not uploaded here (UTF-8 text push only): build them from source.

## Famiglia / Family

| Variante | Cosa è / What | Stato vero / Real state |
|---|---|---|
| **TOUCHX12** | **PADRE — motore touch vero:** evdev multitouch → uinput touchscreen/mouse virtuale (Wayland/moderno) | Compilato x86_64, test sintetico 2 backend OK; kiosk fisico non testato |
| **TOUCHX11** | Figlio — base X11: Linux `touchx11d` evdev → XTest/XFixes + Windows/Android kiosk | Linux compilato+test sintetico; Android APK compilato+firmato localmente; Windows solo sorgente |
| **TOUCHX32** | Figlio — 32-bit i686/ARM32 | Solo sorgente+flag build |
| **TOUCHX86** | Figlio — x86_64 nativo | Binario ELF 64-bit verificato localmente |
| **TOUCHX82** | Figlio — legacy/compat poca RAM, `-Os` stripped | Compilato localmente, binario più piccolo |

## Linux X11 (TOUCHX11) / TOUCHX12
- Legge touch vero `/dev/input/event*` (ABS_X/Y, ABS_MT_POSITION, BTN_TOUCH)
- TOUCHX11 inietta in X11 con XTest, nasconde cursore con XFixes se presente
- TOUCHX12 (`family/TOUCHX12/touchx12d.c`) crea touchscreen/mouse virtuale uinput
- Tap = click sinistro, pressione lunga = destro, drag = trascina
- Calibrazione in `touchx11.conf`: min/max, inverti X/Y, scambia XY, rotazione 0/90/180/270
- Build: `make` · test: `./touchx11d --list-devices`, `--test`, `--synthetic`
- Installazione kiosk: `./install.sh`, servizi `systemd/touchx11.service`, `systemd/touchx12.service`
- Serve Linux + X11/uinput + permesso lettura evdev (gruppo `input`).

## Windows Kiosk (`windows/`)
Sorgente C# completo: hook touch/mouse, calibrazione, pressione lunga = destro, nascondi cursore, config.
**Exe NON compilato** (niente toolchain Windows/.NET nell'ambiente di build): vedi `windows/BUILD-WINDOWS.md`. Non testato su Windows vero.
Complete C# source; **exe not built**, not tested on real Windows.

## Android Kiosk (`android/`)
App + AccessibilityService: tap/pressione lunga via gesture, calibrazione salvata, schermata test. Min Android 8.
APK compilato e firmato localmente (debug sign), **non incluso in questo repository**: compilalo dai sorgenti.
Serve permesso proprietario/admin; Device Owner/Lock Task solo se l'admin lo configura.

## Limiti onesti / Honest limits
- Nessun kiosk fisico testato (Linux/Windows/Android): prove = compilazione + test sintetici + firma APK locale. Vedi `TEST-LOG.txt`.
- No physical kiosk tested on any platform.
- **Non aggira password, Family Link o lock kiosk** su nessuna piattaforma: installa solo il proprietario/admin.
- **Does not bypass kiosk passwords, Family Link or locks**: owner/admin install only.

## Licenza / License
MIT — Copyright (c) 2026 Owopi and Ultra. Vedi `LICENSE`.
