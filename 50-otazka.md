# Otázka 50: SOA – architektura orientovaná na služby

> Studijní poznámky k předmětu 4IT216 – Analýza a návrh informačních systémů.

## Definice
SOA (Service-Oriented Architecture) je architektonický přístup, v němž jsou funkce organizace zpřístupněny jako služby s definovanými rozhraními a kontrakty. Služby lze skládat do větších procesů a využívat napříč aplikacemi.

## Základní principy
- Služba má jasně definovaný kontrakt a rozhraní.
- Odděluje se rozhraní od vnitřní implementace.
- Služby mají být pokud možno volně provázané.
- Služby podporují opakované použití a skládání.
- Komunikace probíhá přes standardizované zprávy/protokoly.
- Důležitá je autonomie, interoperabilita a řízení služeb.

## Typické prvky
Poskytovatel služby, konzument služby, kontrakt/rozhraní, registr či katalog služeb, komunikační infrastruktura a bezpečnostní mechanismy. V některých implementacích se používá ESB (Enterprise Service Bus).

## Výhody a nevýhody
Výhody: integrace různých systémů, opakované využití, flexibilnější změny a oddělení komponent. Nevýhody: složitost governance, verzování rozhraní, latence, distribuované chyby a bezpečnostní nároky.

## SOA versus mikroslužby
Mikroslužby jsou konkrétnější architektonický styl s menšími, samostatně nasazovatelnými službami a často vlastním datovým úložištěm. SOA je širší princip orientace na služby a nemusí znamenat mikroslužby.

---

## Rychlé opakování

- Jaké jsou principy SOA a jak se liší od mikroslužeb?
