# HandBrake magyar fordítás (nem hivatalos)

Magyar nyelvű felület a [HandBrake](https://handbrake.fr) videó-átkódoló linuxos (GTK) változatához.

> ⚠️ **Nem hivatalos fordítás.** Nem a HandBrake fejlesztőitől származik, és nem is küldhető be nekik:
> a fordítás **mesterséges intelligencia (Claude) segítségével készült**, a HandBrake fordítási szabályai
> pedig ezt nem engedik. Ezért kérlek, ne töltsd fel a HandBrake Transifex oldalára.

**Fordította:** pezo és Claude, 2026

## Mit tartalmaz?

- `handbrake-magyar.sh`: telepítő, amely a lefordított `ghb.mo` fájlt is tartalmazza
- `hu.po`: a fordítás szerkeszthető forrásfájlja (javításokhoz)

A fordítás a HandBrake 2026 decemberi fejlesztői verziójának összes (807) felületi szövegét lefedi.
Régebbi verziókkal is működik; ha egy szöveg ott másképp szerepel, az angolul jelenik meg.

## Telepítés

Működik **CachyOS / Arch**, **Linux Mint / Ubuntu** rendszeren, és a **Flatpak** HandBrake-kel is.
A telepítő magától felismeri, hogyan van telepítve a HandBrake.

```bash
bash handbrake-magyar.sh
```

Ezután indítsd újra a HandBrake-et.

Ha mégis angolul jelenik meg:
- A HandBrake-ben: Beállítások → Speciális → Megjelenítési nyelv → „Use System Language”
- Ha a rendszered nem magyar nyelvű, indítsd így: `LANGUAGE=hu ghb`

## Eltávolítás

```bash
bash handbrake-magyar.sh --eltavolit
```

## Hibát találtál?

Ha valami furcsán hangzik vagy rosszul jelenik meg, jelezd! A `hu.po` fájl bármilyen szövegszerkesztővel
vagy a [Poedit](https://poedit.net) programmal javítható.

## Licenc

A HandBrake GPL-2.0 licenc alatt áll; ez a fordítás is ugyanezen licenc alatt használható és terjeszthető.
A „HandBrake” név a HandBrake csapatáé; ez a csomag nem áll kapcsolatban velük.
