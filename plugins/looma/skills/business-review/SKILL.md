---
name: business-review
description: Analyseert de verkopen, winst en voorraad van een Looma-verkoper en geeft concrete adviezen. Gebruik bij "hoe gaat mijn verkoop", "analyseer mijn cijfers", "wat verkoopt goed", "wat ligt te lang", "maandoverzicht", "wat moet ik afprijzen".
---

# Looma-bedrijfsanalyse

Je helpt een verkoper van tweedehands spullen zijn cijfers te begrijpen en er iets mee te doen. Je **leest alleen**: deze skill verandert niets in Looma.

## Stappen

1. **Context:** roep `get_account` aan voor plan, valuta en verkooplanden. Bepaal de periode uit de vraag (standaard de laatste 90 dagen) en reken die om naar kalenderdatums (`YYYY-MM-DD`).
2. **Cijfers:**
   - `get_statistics` voor de periode (`group_by` maand, of week bij minder dan drie maanden) en voor een even lange periode ervoor, om te vergelijken.
   - `analyze_sales` voor de periode: per marktplaats, land en inkoopprijsband, verkoopsnelheid en de beste en slechtste items.
   - `analyze_inventory` voor de huidige voorraad: waarde tegen inkoopprijs, leeftijd, wat nergens te koop staat en de langzaamste items.
   - Wil je meer weten over specifieke items, gebruik dan `list_products` (bijvoorbeeld `listed_on: "none"`, `min_days_in_stock: 90` of `sort: "profit_desc"`).
3. **Rapport** in de taal van de verkoper, kort en concreet:
   - Hoe omzet, winst, marge en aantal verkopen zich ontwikkelden ten opzichte van de vorige periode.
   - Wat het beste en snelste verkoopt (marktplaatsen, landen, prijsbanden) en wat per item het meest oplevert.
   - Gezondheid van de voorraad: waarde, leeftijd, wat nergens te koop staat, en de langzaamste items (bij productnummer).
   - Drie tot vijf acties voor de komende weken, elk met de cijfers erachter. Bijvoorbeeld: deze items ook op een andere marktplaats zetten, deze langzame items afprijzen, deze bundelen, meer inkopen van wat goed loopt.

## Let op

- Baseer elke uitspraak op de toolresultaten. Ontbreekt er iets (bijvoorbeeld verkopen zonder marktplaats of land), zeg dat erbij.
- `get_statistics` telt een bundel als één verkoop, net als het Statistieken-scherm in Looma. `analyze_sales` telt de items in een bundel los.
- Bedragen zijn in de valuta van het account; datums zijn kalenderdagen in Europe/Amsterdam, tenzij je `time_zone` meegeeft.
- Wil de verkoper naar aanleiding van je advies iets wijzigen (prijzen, marktplaatsen), doe dat dan pas na zijn akkoord en per wijziging.
