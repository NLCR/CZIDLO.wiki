# Rozšíření pro prohlížeč Chrome
Toto Rozšíření prohlížeče umožňuje detekovat identifikátory urn:nbn:cz na jakékoliv webové stránce a zobrazit nad nimi dodatečné informace. 

# Instalace
1. stáhněte si poslední verzi Rozšíření z https://github.com/NLCR/CZIDLO/releases (czidlo-chrome-extension.zip) a rozbalte
2. otevřete Správu Rozšíření:

TODO: gif animace

3. instalujete Rozšíření z rozbaleného adresáře

TODO: gif animace

# Nastavení
V nastavení rozšíření lze přepínat mezi servery, které hostí instalaci CZIDLO a se kterými rozšíření komunikuje. Stejné urn:nbn může mít jiný stav v produkční a v testovací instalaci (a databázi) CZIDLO.

TODO: gif animace

# Příklady
Dále uvádíme několik příkladů urn:nbn pro vyzkoušení Rozšíření.
 
## Chyby syntaxe URN:NBN
urn:nbn:cz:m-123456

urn:nbn:cz:1234567-123456

urn:nbn:cz:mzk-12345

urn:nbn:cz:mzk-1234567

urn:nbn:cz:ik-12901

URN-NBN:cz-ik5373

## Syntaxe URN:NBN v pořádku
### prefix
urn:nbn:cz:1abc-12abCD

URN:NBN:CZ:1abc-12abCD

### kód registratora
urn:nbn:cz:12-12abCD

urn:nbn:cz:123456-12abCD

urn:nbn:cz:ab-12abCD

urn:nbn:cz:abcdef-12abCD

urn:nbn:cz:AB-12abCD

urn:nbn:cz:ABCDEF-12abCD

urn:nbn:cz:abcDEF-12abCD

urn:nbn:cz:1abc-12abCD

### kód dokumentu
urn:nbn:cz:nk-123456

urn:nbn:cz:nk-abcdef

urn:nbn:cz:nk-ABCDEF

urn:nbn:cz:nk-ABCdef

urn:nbn:cz:nk-12abCD

### Case sensitivity
urn:nbn:cz:nk-000m65

URN:nbn:cz:nk-000m65

urn:NBN:cz:nk-000m65

urn:nbn:CZ:nk-000m65

urn:nbn:cz:NK-000m65

urn:nbn:cz:NK-000M65

URN:NBN:CZ:NK-000M65

## Realné příklady (resolver-dev)
### Volné
urn:nbn:cz:nk-000xxx

urn:nbn:cz:mzk-000xxx

### Rezervováno
urn:nbn:cz:nk-0000aa

urn:nbn:cz:aba001-0005bk

urn:nbn:cz:mzk-00000g

urn:nbn:cz:tst03-00000c

### Deaktivováno
urn:nbn:cz:aba001-00003u (s poznámkou)

urn:nbn:cz:nk-000178 (bez poznámky)

### Aktivní
urn:nbn:cz:ik-007920

urn:nbn:cz:ik-000000

urn:nbn:cz:nk-000m65

urn:nbn:cz:aba001-0000iz

urn:nbn:cz:aba001-000207

urn:nbn:cz:aba001-0005hn (s predchudcem)

urn:nbn:cz:aba001-0005hq (s dvema predchudci)

urn:nbn:cz:rych01-000003 (s registrar-scope id)

urn:nbn:cz:mzk-005wo2 (s jednou DI)

urn:nbn:cz:duha-0000s1 (duha, DI, registrar-scope id)

urn:nbn:cz:ik-007920 (2 aktivni DI ve stejne dig. knihovne)

urn:nbn:cz:ik-000000 (3 aktivni DI ve stejne dig. knihovne)

urn:nbn:cz:nk-000m65 (2 aktivni DI v ruznych dig. knihovnach)

urn:nbn:cz:nk-00000h

urn:nbn:cz:nk-00000i


