# Přehled změn #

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