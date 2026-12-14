# QR-code-generator (QR Generator Pro)

Et enkelt Windows-program med grafisk brugerflade til at oprette, tilpasse og gemme QR-koder ud fra tekst eller URL'er.

## Funktioner
- **Live preview:** Se QR-koden opdatere i realtid, mens du skriver eller ændrer indstillinger.
- **Farvetilpasning:** Vælg selv QR-farve og baggrundsfarve via farvevælger eller farvekode/navn.
- **Justerbar størrelse:** Tilpas modulstørrelsen (standard: `10`).
- **Logo i midten (valgfrit):** Indsæt et logo (`.png`, `.jpg`, `.jpeg`, `.bmp`). Programmet bruger høj fejlkorrektion (`ERROR_CORRECT_H`) og lægger automatisk en hvid baggrund bag logoet, så koden forbliver let at scanne.
- **Eksport til PNG:** Gem den færdige QR-kode som `.png` og få den åbnet automatisk.

## Brug (Windows – uden installation)
1. Download `qr_generator_V2.exe` fra dette repository (eller under [Releases](https://github.com/Morten1978/QR-code-generator/releases)).
2. Dobbeltklik på filen for at starte programmet – ingen installation eller afhængigheder er nødvendige.

## Kør fra kildekode (valgfrit)
Hvis du vil køre eller ændre i Python-scriptet (`qr_generator_V2.py`):

```bash
pip install qrcode pillow
python qr_generator_V2.py
