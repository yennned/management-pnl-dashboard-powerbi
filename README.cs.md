# Manažerská výsledovka — Power BI dashboard

Sedmistránkový interaktivní **manažerský výkaz zisku a ztráty (výsledovka)** postavený v Power BI z účetních deníků — měsíční, kumulativní (YTD) a meziroční (YoY) pohled, strom dekompozice nákladů, vodopád EBITDA a drill-down na jednotlivé položky.

[![Power BI](https://img.shields.io/badge/Made%20with-Power%20BI-F2C811?logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Stáhnout .pbix](https://img.shields.io/badge/⬇%20Stáhnout-.pbix-0B3D5C)](Manager-PnL-Dashboard.pbix)
[![PDF náhled](https://img.shields.io/badge/📄%20PDF-náhled%207%20stran-5B6770)](docs/Vysledovka.pdf)
[![English](https://img.shields.io/badge/🇬🇧-English-1f6feb)](README.md)

![Přehled (KPI)](screenshots/01-overview-kpi.png)

---

## O projektu

Case study: z exportů účetních deníků vytvořit **manažerskou výsledovku** připravenou pro rozhodování. Report převádí účetní zápisy na KPI (tržby, EBITDA, čistý zisk, hrubá marže vs. cíl), měsíční a kumulativní výkaz, meziroční srovnání, strom dekompozice a vodopád EBITDA — vše v jednom modelu s drill-through na zdrojové položky.

- **Oblast:** Finanční reporting / FP&A (výsledovka)
- **Nástroj:** Microsoft Power BI (Desktop)
- **Data:** syntetická / akademická účetní data — sdíleno jako ukázka do portfolia (žádná důvěrná data)

---

## Stránky (7)

1. **Přehled (KPI)** — klíčové ukazatele vs. cíl + EBITDA podle měsíců + žebříček nákladových položek
2. **Měsíčně** — výsledovka po měsících
3. **YTD** — kumulativní výsledovka
4. **Aktuální vs. minulý rok** — meziroční změna (Δ a %) s datovými pruhy
5. **Detail položky** — drill-through na řádkové detaily
6. **Rozpad** — strom dekompozice (decomposition tree)
7. **Vodopád (EBITDA)** — cesta od tržeb k EBITDA po položkách

---

## Kontrolní čísla (YTD 2026)

| Ukazatel | Hodnota |
|---|---:|
| Tržby | 26 266 254 Kč |
| EBITDA | 8 106 582 Kč |
| Čistý výsledek (EAT) | 8 085 590 Kč |
| Hrubá marže % | 50,7 % |

---

## Technologie

Power BI Desktop (formát **PBIR**, vlastní motiv, mobilní rozvržení na všech 7 stranách) · sémantický model **TMDL** (Import) · **DAX** vč. report-level měr s ošetřením dělení · **Power Query / M** nad účetními deníky.

---

## Jak si dashboard prohlédnout

1. **Náhled bez instalace** — obrázky výše nebo [PDF se 7 stranami](docs/Vysledovka.pdf).
2. **Interaktivně** — stáhněte [`Manager-PnL-Dashboard.pbix`](Manager-PnL-Dashboard.pbix) a otevřete v **bezplatném** [Power BI Desktop](https://powerbi.microsoft.com/desktop/). Data jsou vložená (Import) — otevře se offline, bez přihlášení.

Podrobný průvodce: [`docs/Guide_CS.pdf`](docs/Guide_CS.pdf).

---

## Autor

**Oleksandr Yenin** — jediný autor tohoto projektu. Sémantický model, míry v DAX,
transformace v Power Query, návrh reportu, motiv, mobilní rozvržení, dokumentaci
(EN/CZ) i portfoliový web jsem navrhl a vytvořil sám, od začátku do konce.
Projekt nemá žádné spoluautory ani další přispěvatele.

📧 [yenin.oleksandr@gmail.com](mailto:yenin.oleksandr@gmail.com) · 🐙 [github.com/yennned](https://github.com/yennned)

## Licence

[MIT](LICENSE) © 2026 Oleksandr Yenin

---

*Vytvořil Oleksandr Yenin — case study, 2026. Data jsou syntetická; sdíleno jako ukázka do portfolia.*
