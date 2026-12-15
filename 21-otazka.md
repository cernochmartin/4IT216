# Otázka 21: Událost, typy událostí a úrovně popisu procesu

> Studijní poznámky k předmětu 4IT216 – Analýza a návrh informačních systémů.

## Definice
Událost je skutečnost, která nastane v určitém okamžiku a může být významná pro další průběh procesu nebo stav systému. Událost sama obvykle popisuje, co se stalo, nikoli práci, která se má vykonat.

## Typy událostí
V procesním modelování se běžně rozlišují:
- **Časové** – nastane určený čas nebo uplyne lhůta.
- **Externí** – přijde zpráva, požadavek či podnět z okolí.
- **Interní** – vznikne změnou uvnitř organizace nebo systému.
- **Stavové** – je dosažen určitý stav či splněna podmínka.
- V BPMN se dále rozlišují startovací, průběžné a koncové události a jejich spouštěcí typy (např. zpráva, časovač, chyba).

## Vztah události a procesu
Událost může proces zahájit, přerušit, ovlivnit jeho větev nebo jej ukončit. Proces tvoří posloupnost činností a rozhodnutí, které na události reagují. V EPC se události typicky střídají s funkcemi.

## Úrovně podrobnosti
- **Procesní mapa**: přehled hlavních procesů organizace.
- **Hlavní proces**: end-to-end průběh s klíčovými etapami.
- **Podproces**: rozklad části hlavního procesu.
- **Pracovní postup / úloha**: detailní kroky vykonávané rolí nebo systémem.

Detail volíme podle účelu modelu. Příliš hrubý model neumožní analýzu; příliš detailní se obtížně čte a udržuje.

---

## Rychlé opakování

- Jak událost spouští nebo ovlivňuje proces a jaké existují úrovně detailu procesu?
