
# Aplikační programové rozhraní #

API systému slouží zejména k těmto dvěma základním účelům:
  1. Vkládání metadatových záznamů a zároveň rezervování urn:nbn identifikátoru pro publikaci popsanou tímto záznamem.
  2. Zobrazení záznamu digitálního dokumentu nebo přesměrování do konkrétní digitální knihovny na základě hodnotu urn:nbn (_rezolvování_).

Dále rozhraní umožňuje:
  2. Zobrazení záznamů registrátorů, stavu každého urn:nbn, hodnoty registrar-scope identifikátoru vybraného typu.
  2. Rezervaci balíku URN:NBN, zobrazení celkového počtu rezervovaných URN:NBN.
  3. Pro konkrétní digitální dokument vkládání/editaci/odstranění registrar-scope identifikátorů.
  4. Rezolvování na základě trojice
    * kódu registrátora,
    * typu registrar-scope identifikátoru,
    * hodnoty registrar-scope identifikátoru.

Jedná se o **RESTful webové API**. Pro autentizaci je použita metoda _Basic access authentication_. Operace, které jsou autorizované, jsou dostupné jen přes _HTTPS_, čímž je zabráněno zachycení loginu a hesla, které jinak metoda posílá v otevřené formě. Při pokusu o provedení operace přes _HTTP_ bude vrácen kód 301 s přesměrováním na stejné _URL_, ale s prefixem _https://_. Je na administrátorovi, aby zpřístupnil alespoň tyto části aplikace přes _HTTPS_.

# Verze API #

## ~~Verze 1~~ ##
Za první verzi API je považováno API předchozí implementace Resolveru, viz http://code.google.com/p/urnnbnresolver/. API obsahovalo jen rezolvování. Tato verze API není nadále podporována.

## Verze 2 ##
  * uri prefix **/api/v2/**
  * První verze aktuální implementace. Ukázky vstupních a výstupních dat jsou dostupné [zde](https://github.com/NLCR/CZIDLO/wiki/API-v2---p%C5%99%C3%ADklady).
  * Tato verze API je stále funkční, je ale doporučeno přejít na V3 (v2 deprecated).
  * Vstupní data ve formátu API v2 jsou transformována na data ve formátu API v3 a poté volány operace API v3.
  * Odpovědi jsou ve formátu API v2.

Vstupní data musí být validní:
  * podle http://resolver.nkp.cz/api/v2/digDocRegistration.xsd pro registraci digitálního dokumentu
  * podle http://resolver.nkp.cz/api/v2/digInstImport.xsd pro import digitální instance

### Podrobná specifikace API v2 ###
Detailní popis operací a možných chybových stavů je dostupný v následujícím dokumentu na Google Docs: https://docs.google.com/spreadsheet/ccc?key=0Ag5aMq4LaXVcdGxGVUFITE1lVUk5blkyZ2ZIc3RuT1E

## Verze 3 ##
Oproti V2 došlo k následujícím změnám:
  * uri prefix **/api/v3/**
  * sjednocen formát výstupů všech operací. Ty jsou nově všechny validovatelné (_http://resolver.nkp.cz/api/v3/response.xsd_)
  * změna jmeného prostoru nejen výstupních xml, ale i vstupních. Namísto _http://resolver.nkp.cz/v2/_ nově _http://resolver.nkp.cz/v3/_.
  * změna url pro rezolvování podle registrar-scope identifikátoru (řetězec "id" nahrazen řetězcem "registrarScopeIdentifier")
  * změna url pro operace vložení/změnu hodnoty, zobrazení hodnoty, odstranění registrar-scope identifikátoru digitálního dokumentu a zobrazení, odstranění všech registrar-scope identifkátorů digitálního dokumentu (řetězec "identifiers" nahrazen řetězcem "registrarScopeIdentifiers")
  * sjednocení pořadí xml elementů s časovými známkami (created, modified, registered, deactivated) různých typů objektů v odpovědích API.
  * záznam digitální instance vždy obsahuje buď záznam digitální knihovny, nebo alespoň id digitální knihovny. Pro některé případy užití API tak jedna operace nahradí dvě i více operací. Např. zobrazení všech digitálních instancí digitálního dokumentu + zobrazení záznamu digitální instance (pro všechny instance) pro zjištění, jestli pro má digitální dokument instanci ve vybrané digitální knihovně (OAI Adapter).
  * registrace digitálního dokumentu
    * musí být validní podle http://resolver.nkp.cz/api/v3/digDocRegistration.xsd
    * operace se chová defenzivněji a preferuje realizaci operace před zamítnutím kvůli nedostatkům v datech. Konkrétně to znamená, že nevalidní obsahy elementů issn, isbn, ččnb nebudou použity, obsahy elementů přesahující určený limit budou zkráceny. V předchozí verzi by v obou případech došlo k zamítnutí operace z důvodu nevalidního vstupního dokumentu.
    * nově možné vložit urn:nbn předchůdce. Pokud operace proběhne úspěšně, předchůdce (urn:nbn) je deaktivován.
  * rozšířena množina povolených hodnot _registrar-scope identifikátorů_
    * v API v2: **`$ - _ . + ! * ' ( ) , : @`**
    * v API v3 všechny rezervované a nerezervované znaky podle RFC 3986 kromě znaku `/`. Jak typ, tak hodnota identifikátoru musí vždy začínat a končit písmenem nebo číslicí.
      * rezervované:
        * **`: ? # [ ] @ ! $ & ' ( ) * + , ; =`**
        * tyto znaky musí být url-encoded
      * nezervované:
        * číslice
        * písmena anglické abecedy (velké, malé)
        * následující znaky: **`- . _ ~`**
      * celkově nebyl žádný povolený znak zakázán, naopak přibyly tyto nově povolené znaky: **`? [ ] ; & = #`**
  * import digitální instance
    * vstupní data musí být validní podle http://resolver.nkp.cz/api/v3/digInstImport.xsd
  * přidána operace deaktivace urn:nbn (bez předchůdců/následníků)

### Podrobná specifikace API v3 ###
Detailní popis operací a možných chybových stavů je dostupný v následujícím dokumentu na Google Docs: https://docs.google.com/spreadsheet/ccc?key=0Ag5aMq4LaXVcdFZ3MjBOb2s2UlZtb0ZqbV93WWJ4ZGc

## Verze 4 ##
Oproti V3 došlo k následujícím změnám:
  * uri prefix **/api/v4/**
  * nový jmenný prostor pro xml _http://resolver.nkp.cz/v4/_ 
  * nová xsd pro validaci xml vstupů/výstupů:
    * _http://resolver.nkp.cz/api/v4/response.xsd_ 
    * _http://resolver.nkp.cz/api/v4/digDocRegistration.xsd_
    * _http://resolver.nkp.cz/api/v4/digInstImport.xsd_
  * všechny GET operace vrací buď XML nebo JSON. Např.: _https://resolver.nkp.cz/api/v4/registrars/aba001?format=xml_, _https://resolver.nkp.cz/api/v4/registrars/aba001?format=json_. Defaultní formát je xml.
  * změněny názvy některých chybových kódu, případně jejich http stavové kódy.
  * nová operace pro doplnění prázdných polí dd a ie. Vstupem jsou stejná data, jako při registraci dd. Použita jsou jen doposud prázdná datová pole, ignorovány jsou registrar-scope identifikátory, předchůdci urn:nbn apod.
  * změněny parametry rezolvování. Namísto nepřehledných parametrů **action=[show,redirect,decide,NEUVEDENO]** a **format=[html, xml, NEUVEDENO]** existuje nově jedinný parametry **format=[xml, json, NEUVEDENO]**. Např:
    * _https://resolver.nkp.cz/api/v4/resolver/urn:nbn:cz:aba001-0003hq?format=json_ - Vždy zobrazí záznam ve formátu JSON. Tedy metada digitálního dokumentu, případně chybový kód a zprávu.
    * _https://resolver.nkp.cz/api/v4/resolver/urn:nbn:cz:aba001-0003hq?format=xml_ - Vždy zobrazí záznam ve formátu XML. Tedy metada digitálního dokumentu, případně chybový kód a zprávu.
    * _https://resolver.nkp.cz/api/v4/resolver/urn:nbn:cz:aba001-0003hq_ - Vždy někam přesměruje. Buď na URL DI, pokud existuje aktivní DI, nebo do webového rozhraní CZIDLO. A to i v případě, pokud nastala chyba, třeba když urn:nbn nemá korektní podobu. Rezolvování je jediná operace API, která při nepřítomnosti parametru *format* nedoplní defaultní formát XML.

### Podrobná specifikace API v4 ###
Detailní popis operací a možných chybových stavů je dostupný v následujícím dokumentu na Google Docs: https://docs.google.com/spreadsheets/d/1QT1dLjsjZrXzqdv-TqD18UTrCmzpQ24-ilv7-X1RbvY

## Verze 5 ##
Aktuálně preferovaný způsob importu dat představuje API v4.
Oproti V4 došlo k následujícím změnám:
  * uri prefix **/api/v5/**
  * nový jmenný prostor pro xml _http://resolver.nkp.cz/v5/_ 
  * nová xsd pro validaci xml vstupů/výstupů:
    * _http://resolver.nkp.cz/api/v5/response.xsd_ 
    * _http://resolver.nkp.cz/api/v5/digDocRegistration.xsd_
    * _http://resolver.nkp.cz/api/v5/digInstImport.xsd_
  * přidáno reverzní rezolvovaní, např.:https://resolver.nkp.cz/api/v5/digitalInstances?url=http%3A%2F%2Fwww.digitalniknihovna.cz%2Fmzk%2Fuuid%2Fuuid%3A80c04740-6145-11e4-9ab5-5ef3fc9ae867
  * odstraněna chyba _UNKNOWN_URN_NBN_ a nahrazena chybou _UNKNOWN_DIGITAL_DOCUMENT_
  * drobně upraveny texty některých chybových hlášek
  * nová operace pro získávání záznamu digitálního dokumentu podle jeho vnitřního id a nová chyba _INVALID_DIGITAL_DOCUMENT_ID_

### Podrobná specifikace API v5 ###
Detailní popis operací a možných chybových stavů je dostupný v následujícím dokumentu na Google Docs: https://docs.google.com/spreadsheets/d/1JBWhkdek0AOT-uo3QC7GApkI6yP6GrvMLJkjAbVW1LM

## Verze 6 ##

### Podrobná specifikace API v6 ###
Detailní popis operací a možných chybových stavů je dostupný v následujícím dokumentu na Google Docs: https://docs.google.com/spreadsheets/d/1nh6GAAGCaVK7G-jW9LRjb0SaP1X-SRyR7EYjCk1Z6mY

