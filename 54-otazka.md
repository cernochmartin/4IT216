# Otázka 54: Softwarová architektura: lineární, hierarchická, vrstvená, síťová a vzory

> Studijní poznámky k předmětu 4IT216 – Analýza a návrh informačních systémů.

## Základní strukturální uspořádání
- **Lineární:** komponenty jsou uspořádány v posloupnosti; výstup jedné je vstupem další. Jednoduché, ale změna může ovlivnit navazující kroky.
- **Hierarchická:** komponenty tvoří strom nadřízených a podřízených částí. Podporuje rozklad složitosti, ale může vytvářet závislost na nadřazených prvcích.
- **Vrstvená:** systém je rozdělen do vrstev s definovanými odpovědnostmi a povolenými směry komunikace.
- **Síťová:** komponenty jsou propojeny obecnější sítí vztahů; flexibilní, ale složitější na pochopení, testování a řízení závislostí.

## Architektonický vzor
Opakovaně použitelný obecný způsob řešení typického problému v kontextu určitého systému. Není to hotový kód ani univerzální recept.

## Příklady vzorů
- **MVC:** odděluje model, pohled a řadič.
- **Layered Architecture:** oddělení prezentační, aplikační a datové vrstvy.
- **Repository:** odděluje doménovou logiku od přístupu k datům.
- **Publish–Subscribe:** producent publikuje událost, odběratelé ji přijímají.
- **Pipe-and-Filter:** data procházejí řadou transformací.
- **Microkernel:** malé jádro a rozšiřující moduly.
- **Broker:** zprostředkování komunikace mezi komponentami.

## Výběr vzoru
Rozhoduje problém, kvalita požadavků, velikost systému, požadavky na změnitelnost, výkon, bezpečnost a kompetence týmu. Kombinace vzorů je běžná, ale nadměrná složitost může být sama o sobě problémem.

---

## Rychlé opakování

- Vysvětli lineární, hierarchickou, vrstvenou a síťovou strukturu a uveď vzory.
