# Otázka 49: MDA – Model Driven Architecture

> Studijní poznámky k předmětu 4IT216 – Analýza a návrh informačních systémů.

## Princip
MDA (Model Driven Architecture) je přístup OMG, v němž se vývoj softwaru opírá o modely a jejich postupné transformace. Modely mají různou míru nezávislosti na platformě a mohou být základem pro generování dalších modelů či kódu.

## Základní modely
- **CIM (Computation Independent Model):** popisuje doménu a požadavky bez zaměření na výpočetní řešení.
- **PIM (Platform Independent Model):** popisuje systém nezávisle na konkrétní technologické platformě.
- **PSM (Platform Specific Model):** doplňuje platformní specifika, například konkrétní aplikační server či databázi.
- Z PSM lze podle nástrojů a transformačních pravidel generovat části implementace.

## Výhody
Oddělení byznysové logiky od platformy, opakované použití modelů, možnost podpory více platforem a lepší dokumentace návrhu.

## Omezení a rizika
Kvalita závisí na přesnosti modelů, transformačních pravidlech a nástrojích. Ne vše lze snadno generovat; modely mohou zastarávat a generovaný kód může být obtížně upravitelný.

## Příklad
CIM popíše proces objednávky, PIM definuje služby a datové entity bez vazby na konkrétní technologii a PSM určí jejich realizaci například v Java/Spring a relační databázi.

---

## Rychlé opakování

- Co znamenají zkratky CIM, PIM a PSM v MDA?
