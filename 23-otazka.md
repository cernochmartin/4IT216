# Otázka 23: Vztah dat, funkcí a událostí v IS

> Studijní poznámky k předmětu 4IT216 – Analýza a návrh informačních systémů.

## Tři základní prvky
- **Data** popisují objekty, skutečnosti a jejich stavy.
- **Funkce** představují schopnosti IS, které data vytvářejí, čtou, mění, ověřují nebo předávají.
- **Události** signalizují, že nastala skutečnost, na kterou má IS či organizace reagovat.

## Vzájemné vazby
Událost může vyvolat funkci. Funkce pracuje s daty a může je změnit. Změna dat může představovat novou událost nebo vyvolat další funkci. Tím vzniká reakční řetězec v IS.

## Příklad
Událost „zákazník odeslal objednávku“ spustí funkci „založit objednávku“. Funkce uloží data objednávky, ověří zákazníka a dostupnost zboží. Událost „objednávka přijata“ následně spustí proces fakturace nebo expedice.

## Proč vztah modelovat
Pomáhá ověřit, že každá důležitá událost má odpovídající reakci, funkce mají potřebná data a změny dat jsou řízené a auditovatelné. Zároveň se tím odhalí chybějící funkcionalita nebo datové položky.

---

## Rychlé opakování

- Popiš cyklus událost → funkce → změna dat → další událost.
