# Otázka 52: Aplikační architektura, integrace a technologická infrastruktura

> Studijní poznámky k předmětu 4IT216 – Analýza a návrh informačních systémů.

## Aplikační architektura
Popisuje aplikace, jejich komponenty, odpovědnosti, rozhraní a vzájemné vazby. Řeší, které systémy realizují jednotlivé funkce a jak se mezi nimi předávají data.

## Způsoby integrace aplikací
- **Přímé propojení point-to-point:** jednoduché pro několik systémů, ale s rostoucím počtem vazeb vzniká složitá síť.
- **Sdílená databáze:** systémy sdílejí úložiště; hrozí silná vazba na datovou strukturu a konflikty.
- **Souborová/dávková výměna:** výměna souborů v dávkách; jednoduchá, ale často se zpožděním.
- **API / webové služby:** řízené rozhraní pro synchronní nebo asynchronní komunikaci.
- **Zprávová integrace / message broker:** producent posílá zprávu, konzument ji zpracuje nezávisle; podporuje asynchronnost a volnější vazbu.
- **ESB / integrační platforma:** centralizované zprostředkování a transformace zpráv.
- **iPaaS:** cloudová integrační platforma.

## Architektura technologické infrastruktury
Popisuje servery, sítě, úložiště, virtualizaci, cloud, operační systémy, databázové platformy, bezpečnostní zóny, monitoring a provozní prostředí.

## Kritéria volby
Počet systémů, objem a rychlost dat, požadovaná latence, spolehlivost, bezpečnost, transakční konzistence, provozní složitost a náklady.

---

## Rychlé opakování

- Porovnej integraci point-to-point, API, zprávovou integraci a ESB.
