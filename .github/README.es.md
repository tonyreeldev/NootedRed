# NootedRed en el Ryzen 7 5700U: qué versión usar

[English](README.md) | **Español**

> Fork no oficial que solo agrega esta guía. El código del driver en esta rama es el de v0.8.10, sin cambios.
> Todo el mérito de NootedRed es de [ChefKiss](https://chefkiss.dev/applehax/nootedred). El README original está [aquí](../README.md).
> El proyecto se mudó a <https://git.chefkiss.dev/AppleHax/NootedRed>; su repositorio de GitHub está archivado.

## Respuesta corta

Usa **NootedRed v0.8.10, compilación `RELEASE`**, más los dos ajustes de abajo.

- Descarga: [copia en este fork](https://github.com/tonyreeldev/NootedRed/releases/tag/v0.8.10-5700u) o la [versión oficial v0.8.10](https://git.chefkiss.dev/AppleHax/NootedRed/releases/tag/v0.8.10). Son el mismo archivo.
- Es la última versión estable (15 de mayo de 2026), comprobado el 25 de diciembre de 2026.
- Es la única versión probada en este equipo. **No** se comparó con versiones anteriores: es una recomendación, no una prueba comparativa.
- Evita las compilaciones `DEBUG` y `RESEARCH_RELEASE` para el uso diario: el autor indica que son mucho más lentas.

## Equipo probado

| | |
|---|---|
| CPU / GPU | AMD Ryzen 7 5700U, Radeon integrada, device ID `0x164C` (macOS la muestra como "Radeon RX Renoir Graphics") |
| macOS | Tahoe 26.7.5 (25G450) |
| Kexts | NootedRed 0.8.10, Lilu 1.7.3 |

## El problema

v0.8.10 por sí sola no fue estable en este equipo. La pantalla se pixelaba porque la GPU se colgaba y se reiniciaba: 34 informes `.gpuRestart` entre el 22 y el 25 de diciembre de 2026, y un cuelgue completo.

| Informes | Canal de la GPU | Visto con | Issue original |
|---|---|---|---|
| 20 | Cómputo | Decodificación de video, Memoji, Clima, análisis de fotos | [#235](https://github.com/ChefKissInc/NootedRed/issues/235) |
| 14 | GFX | Chrome, WindowServer | Probablemente [#158](https://github.com/ChefKissInc/NootedRed/issues/158) |

## Instalación

Requiere OpenCore y [Lilu](https://github.com/acidanthera/Lilu/releases). Respalda antes tu EFI y pruébalo desde un USB.

1. Descarga `NootedRed-0.8.10-RELEASE.zip` y compruébalo con `shasum -a 256 NootedRed-0.8.10-RELEASE.zip`. Debe dar:
   `28767001f2bbe12d648313e0e3b0c5adb1ac2c2d1f844e4212ee2f88d486da66`
2. Descomprímelo y copia `NootedRed.kext` a `EFI/OC/Kexts`. La carpeta `.dSYM` solo sirve para depurar.
3. En `config.plist`, agrega `NootedRed.kext` en `Kernel → Add`, después de `Lilu.kext`, y actívalo.
4. No lo uses junto con WhateverGreen.
5. Reinicia y aplica los dos ajustes de abajo.

## Ajuste 1: cuelgues de cómputo (#235)

Arreglo temporal [publicado por el autor de NootedRed](https://github.com/ChefKissInc/NootedRed/issues/235#issuecomment-4567109847). Ejecuta esto y reinicia:

```sh
sudo defaults write /Library/Preferences/com.apple.coremedia allowMetalTransferSession -bool NO
sudo chmod 644 /Library/Preferences/com.apple.coremedia.plist
```

Para revertirlo, ejecuta esto y reinicia:

```sh
sudo defaults delete /Library/Preferences/com.apple.coremedia allowMetalTransferSession
```

### Si el asistente de macOS se congela antes de llegar al escritorio

Arranca en Recuperación, abre **Utilidades → Terminal**, ejecuta esto y reinicia. Cambia `Macintosh HD` por el nombre de tu volumen de macOS:

```sh
defaults write "/Volumes/Macintosh HD/Library/Preferences/com.apple.coremedia" allowMetalTransferSession -bool NO
chmod 644 "/Volumes/Macintosh HD/Library/Preferences/com.apple.coremedia.plist"
```

Esta variante viene del [mismo comentario del autor](https://github.com/ChefKissInc/NootedRed/issues/235#issuecomment-4567109847). No se probó en este equipo.

## Ajuste 2: Chrome (#158)

En Chrome, entra a **Configuración → Sistema**, desactiva la aceleración gráfica (por hardware) y reinicia el navegador. Otras apps basadas en Chromium o Electron podrían necesitar lo mismo.

## Resultado hasta ahora

Sin informes `.gpuRestart` nuevos después de aplicar los dos ajustes y reiniciar, incluida una prueba con Clima y un video. **Fueron solo unos minutos de uso en un único equipo**, así que es prometedor, pero no un arreglo confirmado. Los dos issues siguen abiertos en GitHub, y un usuario indicó allí que el ajuste 1 no evitó sus cuelgues.

Para revisar tu equipo:

```sh
ls -lt /Library/Logs/DiagnosticReports/*.gpuRestart
```

Los informes pueden tardar unos dos minutos en aparecer.

## ¿Y la 0.9.0?

No tiene versión estable. El autor publicó una [compilación de prueba en el #235](https://github.com/ChefKissInc/NootedRed/issues/235) pensada para GPU Raven. El 5700U es de la familia Renoir. No se probó en este equipo.

## Antes de cambiar algo

- Prueba otra versión de NootedRed desde un USB con su propia EFI, no directamente en la EFI que ya funciona.
- ¿Usas AppleALC? Lee el [aviso del autor sobre NootedRed y AppleALC](https://github.com/ChefKissInc/NootedRed/discussions/422).

## Licencia

v0.8.10 usa la [Thou Shalt Not Profit License 1.5](../LICENSE) (no comercial). El proyecto original cambió de licencia el 10 de octubre de 2026 (commit `b904d38`), así que el código posterior, incluida la rama `master` de este fork, tiene otras condiciones.
