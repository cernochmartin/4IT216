# Otázka 67: Varianty řešení přístupových práv k datům a funkcím aplikace

> Studijní poznámky k předmětu 4IT216 – Analýza a návrh informačních systémů.

## Cíl řízení přístupu
Zajistit, aby uživatelé a systémy mohli přistupovat pouze k datům a funkcím, které potřebují a k nimž mají oprávnění. Přístupová práva chrání důvěrnost, integritu a dostupnost a podporují auditovatelnost.

## Základní pojmy
- **Identifikace:** určení identity subjektu.
- **Autentizace:** ověření, že subjekt je tím, za koho se vydává.
- **Autorizace:** rozhodnutí, co smí autentizovaný subjekt provést.
- **Audit:** zaznamenání a kontrola přístupů a činností.

## Modely řízení přístupu
- **DAC (Discretionary Access Control):** vlastník objektu může rozhodovat o přidělení práv.
- **MAC (Mandatory Access Control):** přístup je řízen centrální politikou a bezpečnostními štítky/úrovněmi; uživatel nemůže pravidla libovolně měnit.
- **RBAC (Role-Based Access Control):** práva se přiřazují rolím a uživatelé získávají práva prostřednictvím členství v rolích.
- **ABAC (Attribute-Based Access Control):** rozhodnutí vychází z atributů uživatele, objektu, akce a kontextu (např. oddělení, citlivost záznamu, čas, zařízení).
- **ACL (Access Control List):** seznam subjektů a jejich oprávnění u konkrétního objektu.

## Přístup k funkcím versus datům
Funkční oprávnění určují, zda uživatel smí například vytvořit, schválit nebo zrušit objednávku. Datová oprávnění určují, ke kterým záznamům a atributům smí přistupovat – například pouze ke svým zákazníkům, ke své pobočce nebo jen ke čtení.

Práva lze omezit na úrovni aplikace, API, databáze, tabulek/řádků/sloupců nebo dokumentů. Kritické je, aby kontrola nebyla pouze skrytím tlačítka v uživatelském rozhraní; server musí oprávnění skutečně ověřovat.

## Principy bezpečného návrhu
- Nejmenší nutná oprávnění (least privilege).
- Oddělení povinností (separation of duties).
- Výchozí zákaz (default deny).
- Pravidelná revize a odebrání nepotřebných práv.
- Silná autentizace, případně MFA.
- Audit citlivých operací.
- Řízení životního cyklu účtu (nástup, změna role, odchod).

## Příklad
V systému objednávek může role „obchodník“ vytvářet a číst objednávky svých zákazníků, „vedoucí“ je může schvalovat v rámci pobočky a „auditor“ má pouze čtecí přístup k vybraným záznamům. RBAC určí základní funkce role, ABAC může doplnit omezení podle pobočky či citlivosti záznamu.

---

## Rychlé opakování

- Porovnej DAC, MAC, RBAC a ABAC a vysvětli least privilege.
