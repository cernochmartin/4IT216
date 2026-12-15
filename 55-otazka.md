# Otázka 55: Způsoby zpracování: dávkové, interaktivní, událostmi řízené a reálný čas

> Studijní poznámky k předmětu 4IT216 – Analýza a návrh informačních systémů.

## Dávkové zpracování
Data se shromáždí a zpracují hromadně v určitém okamžiku nebo podle plánu.
- Výhody: efektivní pro velké objemy, menší nároky na okamžitou odezvu, vhodné pro noční uzávěrky.
- Nevýhody: výsledek není okamžitý, chyby mohou být zjištěny později, dávka může být dlouhá.

## Interaktivní zpracování
Uživatel zadá požadavek a systém reaguje v průběhu interakce.
- Výhody: okamžitá zpětná vazba, vhodné pro operativní práci.
- Nevýhody: nutnost dostatečné odezvy a dostupnosti; špičky uživatelských požadavků zatěžují systém.

## Událostmi řízené zpracování
Komponenty reagují na události, například přijetí objednávky nebo změnu stavu.
- Výhody: volnější vazba, asynchronnost, pružná integrace.
- Nevýhody: složitější ladění, pořadí a opakování zpráv, eventual consistency a potřeba idempotence.

## Zpracování v reálném čase
Systém musí reagovat v definovaném časovém limitu; důležitá je předvídatelnost odezvy.
- Výhody: vhodné pro řízení technologií, bezpečnostní systémy a kritické procesy.
- Nevýhody: náročnější návrh, testování a řízení zdrojů.

## Rozlišení
„Interaktivní“ zdůrazňuje komunikaci s uživatelem; „reálný čas“ znamená splnění časových limitů. Ne každý rychlý webový systém je systémem reálného času.

---

## Rychlé opakování

- Kdy se hodí dávkové, interaktivní, událostmi řízené a real-time zpracování?
