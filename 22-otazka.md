# Otázka 22: Souvislosti a rozpory mezi modely IS/ICT

> Studijní poznámky k předmětu 4IT216 – Analýza a návrh informačních systémů.

## Proč existuje více modelů
Každý model zachycuje jiný pohled na tentýž systém: procesní model popisuje průběh práce, datový strukturu informací, funkční model schopnosti, objektový model pojmy a jejich chování a architektonický model komponenty a jejich vazby.

## Vzájemná konzistence
Modely se musí doplňovat. Činnost procesu by měla být podporována odpovídající funkcí; funkce pracuje s daty, která jsou definována v datovém modelu; role v procesu musí odpovídat oprávněním a organizačnímu modelu; architektura musí umožnit požadované interakce.

## Příklady rozporů
- Proces vyžaduje schválení objednávky, ale funkční model neobsahuje schvalovací funkci.
- Funkce potřebuje údaj o dodavateli, který chybí v datovém modelu.
- Procesní model přisuzuje činnost roli, která podle organizačního modelu neexistuje.
- Bezpečnostní model zakazuje přístup, který scénář případu užití předpokládá.

## Jak rozpory řešit
1. Identifikovat a zaznamenat rozpor.
2. Určit vlastníka rozhodnutí a zdroj požadavku.
3. Prověřit, zda jde o chybu, neaktuální model, nebo legitimní rozdílný pohled.
4. Dohodnout změnu a upravit všechny dotčené modely.
5. Ověřit návaznosti a udržovat trasovatelnost požadavků.

Rozpor nemusí být vždy chyba – někdy odráží konflikt zájmů nebo variantní návrh. Musí však být vědomý, zdokumentovaný a vyřešený před implementací.

---

## Rychlé opakování

- Uveď příklady rozporů mezi procesním, funkčním a datovým modelem a jejich řešení.
