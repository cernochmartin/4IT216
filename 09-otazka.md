# Otázka 9: Procesní modelování

> Studijní poznámky k předmětu 4IT216 – Analýza a návrh informačních systémů.

## Cíle
Zachytit průběh práce, návaznosti, odpovědnosti, rozhodování a výjimky. Model slouží k porozumění, komunikaci, analýze, optimalizaci, automatizaci a dokumentaci procesů.

## Principy
Model má mít jasně vymezený začátek a konec, definované události a činnosti, jednoznačné vazby, srozumitelnou úroveň detailu a odpovídat skutečnému nebo zamýšlenému procesu. Rozlišuje se AS-IS a TO-BE.

## Standardy a notace
- **BPMN 2.0**: standardizovaná notace pro procesní diagramy. Základní prvky: události, aktivity, brány, sekvenční toky, zprávové toky, bazény a dráhy.
- **EPC (Event-driven Process Chain)**: řetězec událostí a funkcí; používá také logické konektory AND, OR a XOR.
- **Diagram toku**: jednodušší zobrazení kroků a rozhodování.

## Komponenty BPMN
- Událost: kruh (start, průběžná, koncová).
- Aktivita: zaoblený obdélník (úloha nebo podproces).
- Brána: kosočtverec (rozdělení/sloučení toku).
- Sekvenční tok: plná šipka v rámci procesu.
- Zprávový tok: přerušovaná šipka mezi účastníky.
- Bazén a dráha: účastníci a odpovědnosti.

## Komponenty EPC
Událost popisuje stav, funkce činnost. Události a funkce se střídají; logické konektory vyjadřují větvení a spojování. Organizační jednotky, role, informační a aplikační objekty mohou doplnit kontext.

## Typické chyby
Příliš detailní nebo naopak vágní model, chybějící výjimky, nejasný začátek/konec, záměna sekvenčního a zprávového toku v BPMN nebo nesprávné větvení.

---

## Rychlé opakování

- Vysvětli rozdíl mezi BPMN a EPC a vyjmenuj jejich základní prvky.
