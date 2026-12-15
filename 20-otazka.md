# Otázka 20: Třída, objekt, událost, stav, činnost, funkce a proces

> Studijní poznámky k předmětu 4IT216 – Analýza a návrh informačních systémů.

## Pojmy
- **Třída**: obecný popis objektů se společnými vlastnostmi a chováním.
- **Objekt**: konkrétní entita s identitou, stavem a chováním.
- **Událost**: něco, co nastalo v určitém okamžiku a může vyvolat reakci.
- **Stav**: situace nebo soubor hodnot, ve kterých se objekt či systém právě nachází.
- **Činnost**: vykonávaná práce nebo krok, který něco mění či vytváří.
- **Funkce**: schopnost systému nebo organizace poskytovat určitý výsledek.
- **Proces**: uspořádaný soubor činností, který reaguje na vstup/spouštěč a vytváří výstup.

## Souvislosti
Objekt je instancí třídy a má stav. Událost může změnit stav objektu nebo spustit činnost. Činnosti se mohou skládat do procesu. Funkce popisuje schopnost, kterou proces nebo IS poskytuje; jeden proces může využívat více funkcí a jedna funkce může podporovat více procesů.

## Příklad objednávky
Třída `Objednávka` popisuje společné vlastnosti. Konkrétní objednávka č. 123 je objekt. Její stav může být „čeká na platbu“. Událost „platba přijata“ vyvolá činnost ověřit platbu a proces pokračuje expedicí. IS poskytuje funkci „správa objednávek“.

## Kontexty modelování
Třídy a objekty patří do objektového modelování; stavy a události do stavového a procesního pohledu; činnosti a procesy do procesního modelování; funkce do funkčního modelu.

---

## Rychlé opakování

- Ukaž vztah třídy, objektu, stavu, události, činnosti, funkce a procesu na příkladu.
