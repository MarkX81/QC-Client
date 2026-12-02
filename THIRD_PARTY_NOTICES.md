# Hinweise zu Bestandteilen von Dritten

Der QC-Client selbst steht unter der **GNU General Public License v3.0** (siehe [`LICENSE`](LICENSE)).
Die folgenden Bestandteile stehen unter eigenen Lizenzen:

## Schrift „Anton“ (in `qc.html` eingebettet)

Die LCARS-Ansicht nutzt eine **Teilmenge (Subset) der Schrift „Anton“**, die als WOFF-Datei
(Base64) in `qc.html` eingebettet ist und dort unter dem CSS-Namen „QC LCARS“ geladen wird.

- Copyright 2020 The Anton Project Authors (<https://github.com/googlefonts/AntonFont.git>)
- Lizenz: **SIL Open Font License, Version 1.1** – Volltext in [`LICENSES/OFL-Anton.txt`](LICENSES/OFL-Anton.txt),
  weitere Informationen: <https://openfontlicense.org>
- Die Schrift wurde nur auf die benötigten Zeichen reduziert und als WOFF verpackt, sonst nicht verändert.
  Die Schrift unterliegt weiterhin ausschließlich der OFL; der übrige Code von `qc.html` steht unter der GPL-3.0.
- Urheberrechtsvermerk und Lizenzhinweis stehen zusätzlich im Kopfkommentar von `qc.html` und in den
  Metadaten der eingebetteten Schriftdatei.

## Wetterdaten (Open-Meteo)

Die Wettervorhersage stammt von [Open-Meteo](https://open-meteo.com/) (Lizenz CC BY 4.0).
