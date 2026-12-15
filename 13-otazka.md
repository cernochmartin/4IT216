# Otázka 13: Modelování případů užití

> Studijní poznámky k předmětu 4IT216 – Analýza a návrh informačních systémů.

## Cíl a princip
Model případů užití (Use Case) zachycuje, jak externí aktéři používají systém k dosažení konkrétního cíle. Vymezuje hranici systému a jeho funkcionalitu z pohledu uživatele, nikoli vnitřní algoritmus.

## Standard
UML (Unified Modeling Language), zejména diagram případů užití a textový scénář.

## Komponenty diagramu
- **Aktér**: role uživatele nebo externího systému, který komunikuje se systémem.
- **Případ užití**: ucelená funkce vedoucí k hodnotnému výsledku pro aktéra.
- **Hranice systému**: určuje, co do modelovaného systému patří.
- **Asociace**: komunikace aktéra s případem užití.
- **include**: povinné vložení společného chování.
- **extend**: podmíněné rozšíření základního případu užití.
- **Generalizace**: specializace aktérů nebo případů užití.

## Textový scénář
Obvykle obsahuje název a cíl, primárního aktéra, předpoklady, spouštěč, hlavní úspěšný scénář, alternativní a chybové scénáře a následné podmínky.

## Příklad
Aktér „Zákazník“ spustí případ užití „Vytvořit objednávku“. Hlavní scénář zahrne výběr zboží, zadání doručení, potvrzení a vznik objednávky. Alternativou může být nedostupné zboží nebo neúspěšná platba.

## Časté chyby
Případy užití nejsou jednotlivá kliknutí ani obrazovky. Název má vyjadřovat cíl aktéra. Diagram sám obvykle nestačí – důležitý je scénář.

---

## Rychlé opakování

- Co je aktér, případ užití, include a extend?
