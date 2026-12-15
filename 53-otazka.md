# Otázka 53: Softwarová architektura: klient-server, vrstvy a tenantství

> Studijní poznámky k předmětu 4IT216 – Analýza a návrh informačních systémů.

## Klient-server
Klient žádá o službu a server ji poskytuje. Klient obvykle zajišťuje uživatelské rozhraní nebo část logiky, server sdílené zpracování, data či služby.

## Monolitická architektura
Aplikace je sestavena a nasazována jako jeden celek. Výhodou je jednoduchost vývoje a nasazení u menších systémů; nevýhodou může být horší škálování a nezávislý rozvoj částí při růstu složitosti.

## Dvouvrstvá architektura
Typicky klientská aplikace komunikuje přímo s databázovým serverem. Je jednoduchá, ale klient může obsahovat příliš mnoho logiky a přímý přístup k databázi komplikuje bezpečnost a změny.

## Třívrstvá architektura
1. Prezentační vrstva – uživatelské rozhraní.
2. Aplikační/logická vrstva – pravidla a zpracování.
3. Datová vrstva – ukládání a přístup k datům.

Umožňuje oddělení odpovědností, nezávislejší změny a škálování.

## Single-tenant versus multi-tenant
- **Single-tenant:** vyhrazená instance prostředí pro jednoho zákazníka. Snazší izolace a individuální konfigurace, ale vyšší náklady na provoz a správu.
- **Multi-tenant:** jedna instance služby obsluhuje více zákazníků (tenantů), jejichž data a konfigurace jsou logicky oddělené. Efektivnější sdílení a aktualizace, ale náročnější izolace, bezpečnost a správa variant.

## Pozor
Multi-tenant neznamená, že zákazníci vidí navzájem svá data. Izolace tenantů je zásadní bezpečnostní požadavek.

---

## Rychlé opakování

- Porovnej monolit, dvouvrstvou a třívrstvou architekturu a single/multi-tenant.
