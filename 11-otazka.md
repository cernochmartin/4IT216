# Otázka 11: Datové modelování

> Studijní poznámky k předmětu 4IT216 – Analýza a návrh informačních systémů.

## Cíle
Datové modelování určuje, jaké informace organizace potřebuje, jaké mají významy, strukturu, vlastnosti a vzájemné vztahy. Výsledkem je srozumitelný a konzistentní popis dat, který slouží jako základ databáze, integrace a správy dat.

## Úrovně modelování
- **Konceptuální model**: pohled na významové objekty a vztahy nezávislý na konkrétní technologii.
- **Logický model**: zpřesňuje strukturu, atributy, identifikátory, kardinality a integritní pravidla; u relačního modelu pracuje s relacemi.
- **Fyzický model**: konkrétní implementace v databázovém systému – tabulky, sloupce, datové typy, indexy, omezení a fyzické parametry.

## Základní pojmy
Entita, atribut, identifikátor/klíč, vztah, kardinalita, doména hodnot, integritní omezení, normalizace a redundance.

## Standardy a notace
ER model (Entity–Relationship), Chenova notace, Crow’s Foot a UML diagram tříd v datovém použití. Relační model je založen na relacích (tabulkách), n-ticích (řádcích) a atributech (sloupcích).

## Postup
Vymezit oblast, identifikovat entity a vztahy, určit atributy a klíče, stanovit kardinality a omezení, ověřit model s uživateli, transformovat do logického a fyzického modelu.

## Kvalitní model
Má odpovídat realitě, být jednoznačný, minimalizovat nežádoucí redundanci, zachovávat integritu a být srozumitelný. Příklad: objednávka má zákazníka a obsahuje položky; položka odkazuje na konkrétní produkt.

---

## Rychlé opakování

- Rozliš konceptuální, logický a fyzický datový model.
