# Přehled změn #
## 5.0 (ve vývoji) ##
 * upgrade knihoven
   * GWT (2.7.0 -> 2.8.2)
   * Spring Security (4.2.9 -> 5.2.1)
 * přechod na Javu 8, Maven 3.5+
 * odebráno APIv2
 * nové API v6
   * rezolvování URN:NBN kromě kódu CZ i pro vybrané další země
      * Neměcko, např. `urn:nbn:de:101:1-200910131091`
      * Itálie, např. `urn:nbn:it:unimi-6456`
      * Finsko, např. `urn:nbn:fi-fe20042357`
      * Švédsko, např. `urn:nbn:se:su:diva-1278`
      * Norsko, např. `URN:NBN:no-nb_digibok_2010090303019`
      * Maďarsko, např. `urn:nbn:hu-107035`
      * Nizozemsko, např. `URN:NBN:NL:UI:10-1-115852`
      * Slovinsko, např. `URN:NBN:SI:FSD:MAG-1DC22KA`
   * rezolvování podle ISBN
   * rezolvování podle ISSN
 * webové rozhraní
   * zvýšení maximální délky poznámky k deaktivaci digitálního dokumentu na 100 znaků
   * zvýšení maximální délky formulářových polí souvisejících s procesy
   

## 4.6 ##
 * zpřehlednění správy procesů
 * zpřehlednění dialogů pro plánování procesů
 * pro proces Export URN:NBN je nově možné filtovat podle data deaktivace URN:nBN
 * přidána možnost manipulovat s registrar-scope identifikátory přes webové rozhraní
 * aktualizace Spring Security (3.1.0 -> 4.2.9)
 * upraveno UI pro přihlašování, odhlašovaní, přepínání jazyků
 * doplněna možnost změny hesla, buď přihlášeným uživatelem, nebo administrátorem

## 4.5 ##
 * zvýšení maximální délky hodnoty registrar-scope identifikátoru z 60 na 80 znaků, pro přístup přes zastaralé verze API (v2, v3, v4) zůstává omezení na 60 znaků
 * aktualizace XSL transformací pro OAI Adapter
 * drobné opravy
## 4.4.1 ##
 * oprava chyby při spouštění OAI Adapteru z webového rozhraní
## 4.4 ##
### webové rozhraní ###
* abecední řazení registrátorů (podle názvu a/nebo kódu), archivátorů, uživatelů
* odstranění počátečních a koncových mezer/tabulátorů např. v názvech registrátorů a ostatních záznamech (všechna dosavadní data aktualizačním sql skriptem a ošetření nových vstupů) - issue [164](https://github.com/NLCR/CZIDLO/issues/164)
### vyhledávání & indexace ###
* vlastní řešení vyhledávání nahrazeno systémem Apache Solr
* přidán nový proces pro dodatečnou reindexaci dokumentů pro vyhledávání
### OAI Adapter ###
* úprava a zpřehlednění výstupu, reportu
* úprava a pročištění implementace
* registrace digitálních dokumentů: 
  * nahrazení nejasného parametru _registrationMode_ novými paramtery _registerDigitalDocumentsWithUrnNbn_ a _registerDigitalDocumentsWithoutUrnNbn_
* import digitálních instancí: 
  * nový parametr _mergeDigitalInstances_, který umožní slučovat původní a novou digitální instanci kvůli zachování dat, která často nejsou dostupná z OAI záznamu (format, accessibility)
  * nové parametry _ignoreDifferenceInAccessibility_ a _ignoreDifferenceInFormat_, které ovlivnují vyhodnocení toho, zda se původní digitální instance liší od digitální vytvořené transforamcí OAI záznamu
### reverzní rezolvování ###
* operace API - vyhledávání digitálních instancí podle URL
* vyhledávání podle URL digitálních instancí nově součástí webového rozhraní
### různé ###
* zpřehlednění konfigurace webových a cli aplikací
* nová verze API v5 (reverzní rezolování, drobné opravy chyb apod.)

## 4.3 ##
* grafy pro vizualizaci přiřazení a rezolvování URN:NBN
* nový proces pro kontrolu dostupnosti webových stránek na URL digitálních instancí
* rozšíření polí pro vyhledávání
* integrace Google Analytics
* opravy OAI Adapteru, vytvoření a otestování ukázkových XSD
* zpřehlednění administrátorských logů
* testy pro API v3
* API v4
 * všechny GET operace vrací buď XML nebo JSON
 * nová operace pro doplnění prázdných polí záznamů dd a ie
 * testy pro všechny operace
 * sjednocení chybových kódů, doplnění nových chybových kódů
* opravy chyb: [#134](https://github.com/NLCR/CZIDLO/issues/134), [#142](https://github.com/NLCR/CZIDLO/issues/142), [#126](https://github.com/NLCR/CZIDLO/issues/126), [#124](https://github.com/NLCR/CZIDLO/issues/124), [#131](https://github.com/NLCR/CZIDLO/issues/131), [#132](https://github.com/NLCR/CZIDLO/issues/132), [#133](https://github.com/NLCR/CZIDLO/issues/133), [#129](https://github.com/NLCR/CZIDLO/issues/129), [#138](https://github.com/NLCR/CZIDLO/issues/138), [#137](https://github.com/NLCR/CZIDLO/issues/137), [#128](https://github.com/NLCR/CZIDLO/issues/128), [#130](https://github.com/NLCR/CZIDLO/issues/130), [#135](https://github.com/NLCR/CZIDLO/issues/135), [#143](https://github.com/NLCR/CZIDLO/issues/143), [#140](https://github.com/NLCR/CZIDLO/issues/140), [#123](https://github.com/NLCR/CZIDLO/issues/123), [#102](https://github.com/NLCR/CZIDLO/issues/102), [#115](https://github.com/NLCR/CZIDLO/issues/115), [#111](https://github.com/NLCR/CZIDLO/issues/111), [#112](https://github.com/NLCR/CZIDLO/issues/112), [#103](https://github.com/NLCR/CZIDLO/issues/103), [#105](https://github.com/NLCR/CZIDLO/issues/105), [#109](https://github.com/NLCR/CZIDLO/issues/109), [#104](https://github.com/NLCR/CZIDLO/issues/104), [#108](https://github.com/NLCR/CZIDLO/issues/108), [#107](https://github.com/NLCR/CZIDLO/issues/107), [#106](https://github.com/NLCR/CZIDLO/issues/106)

## 4.2.2 ##
* opravy chyb

## 4.2.1 ##
* oprava chyby [#98](https://github.com/NLCR/CZIDLO/issues/98)

## 4.2 ##
* opravy chyb:
  * změna archivátora [#91](https://github.com/NLCR/CZIDLO/issues/91)
  * poznámka u deaktivace urn:nbn [#92](https://github.com/NLCR/CZIDLO/issues/92)
  * kolapsování mezer u výsledků vyhledávání [#84](https://github.com/NLCR/CZIDLO/issues/84)
  * zobrazování registrar-scope identifikátorů ve webovém rozhraní [#15](https://github.com/NLCR/CZIDLO/issues/15)
  * okno s právy k registrátorům - přetéká obrazovka [#25](https://github.com/NLCR/CZIDLO/issues/25)
  * nekorektní chybový kód API při registraci dokumentu (BY_RESERVATION) s nesouhlasícím kódem registrátora [#69](https://github.com/NLCR/CZIDLO/issues/69)
  * chybová hláška při nemožnosti odstranit registrátora [#19](https://github.com/NLCR/CZIDLO/issues/19)
  * odhlášení uživatele při vypršení session [#95](https://github.com/NLCR/CZIDLO/issues/95)
* změna způsobu ukládání hesel - hesla nejsou nadále uloženy v databázi v čisté formě, ale jako hash (s použitím náhodné soli)
* vylepšené vyhledávání ve webovém rozhraní
  * části názvových údajů (doposud nutná přesná shoda)
  * nezávisle na velikosti písmen
  * stránkování výsledků
  * oprava  [#96](https://github.com/NLCR/CZIDLO/issues/96) 
  * oprava  [#97](https://github.com/NLCR/CZIDLO/issues/97)
* logování nevalidních ISBN/ISSN/čČNB při registraci DD přes API
* favicon

## 4.1 ##
* oprava chyby ve vyhledávání zanesené ve verzi 4.0
* proces Export URN:NBN
  * kódy registrátorů v dialogu pro naplánování procesu seřazeny alfabeticky [#87](https://github.com/NLCR/CZIDLO/issues/87)
  * v dialogu pro naplánování procesu defaultně vybrány kódy všech registrátorů
  * v dialogu pro naplánování procesu defaultně vybrány typy intelektuálních entit
  * v dialogu pro naplánování procesu počáteční datum vždy inicializováno na 1. 9. 2012
  * oprava chybného obsahu při missingISBN=true [#90](https://github.com/NLCR/CZIDLO/issues/90)

## 4.0 ##
* možnost ručního řazení registrátorů/archivátorů administrátorem v jejich seznamech ve webovém rozhraní
* možnost skrytí záznamu registrátora/archivátor ve webovém rozhraní
* obsah záložek info a pravidla lze editovat přes webové rozhraní včetně formátování
* aplikaci web je možné provozovat v read-only režimu
* konfigurovatelné URL přihlašovací stránky
* v aplikaci web sjednoceno logování chyb u služeb na serveru
* v aplikaci web sjednoceno zobrazování chyb na klientovi - asynchroní serverové operace při neúschěchu neotvírají dialogová Alert okna, ale vypisují chybové hlášky do konzole. Dialogové okno se zobrazí pouze pokud nastane chyba po akci uživatele.
* pro vývojáře: zjednodušení sestavení všech modulů (mavenizace včetně modulu web)
* během ručního vkládání je možné upravovat/deaktivovat vytvořené digitální instance
* digitální instance lze upravovat i později (ve vyhledávání)
* v hlavičce webového rozhraní se zobrazuje verze aplikace
* více parametrů pro filtrování výsledků procesu Export URN:NBN do CSV - omezení na registrátory, datum registrace dokumentu, druh dokumentu, absence identifikátorů (čČNB, ISBN, ISSN), platnost záznamu (aktivní, deaktivovaný).
Podrobnější popis najdete na https://github.com/NLCR/CZIDLO/wiki/Zm%C4%9Bny-ve-verzi-4.

## 3.0 ##
  * URN:NBN Resolver přejmenován na CZIDLO
  * drobné změny v designu webového rozhraní
    * odstranění obrázků
    * animace průběhu vyhledávání
  * nová správa procesů, implementovány dva procesy:
    * Export seznamu URN:NBN vybraného registrátora
    * OAI Adapter
  * správa XSL transformací pro OAI Adapter
  * log pro administrátora nově přístupný přes webové rozhraní
  * nová záložka _rules_
  * obsahy záložek _info_ a _rules_ je možné editovat (soubory info.html a rules.html)
  * opravy chyb:
    * [issue 50](https://github.com/NLCR/CZIDLO/issues/50)
    * [issue 51](https://github.com/NLCR/CZIDLO/issues/51)
    * [issue 52](https://github.com/NLCR/CZIDLO/issues/52)
    * [issue 56](https://github.com/NLCR/CZIDLO/issues/56)
    * [issue 57](https://github.com/NLCR/CZIDLO/issues/57)
    * [issue 58](https://github.com/NLCR/CZIDLO/issues/58)
    * [issue 62](https://github.com/NLCR/CZIDLO/issues/52)

## 2.4 ##
  * API v3 (API v2 stále dostupné), více [zde](http://code.google.com/p/urnnbn-resolver-v2/wiki/API#verze_3)
  * opravy chyb

## 2.3 ##
 * nové API (v3), staré API (v2) nadále dostupné
 * odpovědi operací API v3 je možné validovat pomocí XML Schema
 * nový jmenný prostor pro vstupní/výstupní data operací API v3
 * operace registrace digitálního dokumentu nově více defenzivní - v případech nevalidních (např. ISBN, ISSN, čČNB) anebo příliš objemných vstupních dat (omezení na délky řetězců jako je název) API v2 operaci zamítne a vrátí chybový kód. Nyní operace projde a nevalidní/velká data jsou ignorována/zkrácena.
 * více povolených znaků pro hodnoty registrar-scope identifikátorů (všechny rezervovan a nerezervované znaky podle RFC 3986)
 * drobné změny v struktuře URL pro API v3
 * odpovědi na některé operace API v3 obsahují víc relevantních dat z důvodu zamezení nutnosti provést další operaci (častý scénář při některých typických případech užití)
 * opravy chyb

## 2.2 ##
 * opravy chyb