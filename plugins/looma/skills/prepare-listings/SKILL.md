---
name: prepare-listings
description: Bereidt samen met de verkoper Looma-listings voor: kiest producten zonder (complete) listing en vult titel, beschrijving, prijs, categorie, maat en de andere velden in. Gebruik bij "maak listings", "vul mijn advertenties in", "wat moet ik nog online zetten", "maak deze klaar voor Vinted".
---

# Looma-listings voorbereiden

Een product in Looma is een item in voorraad (nummer, notities, inkoopprijs). Een listing is de advertentie van dat product voor een marktplaats. Listings bewerken vraagt de Listings add-on; meldt een tool dat de add-on niet actief is, leg dat dan uit en stop.

## Stappen

1. **Kandidaten zoeken:** `list_products` (status `available`, `sort: "oldest"`) en `list_listings`. Kandidaten zijn producten zonder listing of met een draft die nog `issues` heeft. Laat de verkoper kiezen (toon productnummer, notities en dagen op voorraad).
2. **Per gekozen product**, één tegelijk:
   - `get_product` voor de notities en de listing (als die er is). Bestaat er een listing, roep dan `get_listing` aan om te zien wat er al staat en welke `issues` er nog zijn. Foto's bekijk je met `get_listing_photo`.
   - `get_listing_options` met een `category_query` (bijvoorbeeld `"dames jas"`) om de categoriesleutel te vinden, en met `category_key` voor de toegestane maten. Kleuren, materialen, staat en pakketgrootte gebruik je ook als sleutel uit deze lijst.
   - Stel titel, beschrijving, prijs, merk, categorie, maat, staat, kleuren, materialen en pakketgrootte voor, alleen op basis van de notities en foto's. Verzin geen feiten (merk, maat, materiaal, gebreken) die je niet kunt zien of lezen: vraag het. Een prijs stel je voor met uitleg, maar de verkoper beslist.
   - Na akkoord sla je op met `save_listing` (alleen de velden die je meegeeft veranderen) en meld je welke `issues` overblijven.
3. Bied aan om complete listings op `ready` te zetten met `set_listing_status`.
4. Wil de verkoper ze daarna op Vinted, gebruik dan de skill `vinted-drafts`.

## Let op

- Foto's toevoegen kan alleen in de Looma-app. Ontbreken er foto's, zeg dat.
- `fill_listing_with_ai` laat Looma's eigen AI een listing invullen, maar kost een maandelijks AI-tegoed van de verkoper. Vraag het eerst.
- `delete_listing` en `delete_listing_photo` zijn niet terug te draaien: alleen na expliciete bevestiging.
