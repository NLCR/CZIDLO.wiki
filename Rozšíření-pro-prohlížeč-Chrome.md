# Rozšíření pro prohlížeč Chrome
Toto Rozšíření prohlížeče umožňuje detekovat identifikátory urn:nbn:cz na jakékoliv webové stránce a zobrazit nad nimi dodatečné informace. 

# Instalace
1. stáhněte si poslední verzi Rozšíření z https://github.com/NLCR/CZIDLO/releases (czidlo-chrome-extension.zip) a rozbalte
2. otevřete Správu Rozšíření
3. instalujete Rozšíření z rozbaleného adresáře

![instalace rozšíření (animace)](https://raw.githubusercontent.com/NLCR/CZIDLO/master/wiki-imgs/chrome_extension_installation.gif)

# Nastavení
V nastavení rozšíření lze přepínat mezi servery, které hostí instalaci CZIDLO a se kterými rozšíření komunikuje. Stejné urn:nbn může mít jiný stav v produkční a v testovací instalaci (a databázi) CZIDLO.

![konfigurace rozšíření (animace)](https://raw.githubusercontent.com/NLCR/CZIDLO/master/wiki-imgs/chrome_extension_configuration.gif)


# Příklady
Dále uvádíme několik příkladů urn:nbn pro vyzkoušení Rozšíření.
 
## Chyby syntaxe URN:NBN
urn:nbn:cz:m-123456

urn:nbn:cz:1234567-123456

urn:nbn:cz:mzk-12345

<inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'>urn:nbn:cz:mzk-123456</inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline>7

urn:nbn:cz:ik-12901

URN-NBN:cz-ik5373

## Syntaxe URN:NBN v pořádku
### prefix
<inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'>urn:nbn:cz:1abc-12abCD</inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline>

<inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'>URN:NBN:CZ:1abc-12abCD</inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline>

### kód registratora
<inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'>urn:nbn:cz:12-12abCD</inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline>

<inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'>urn:nbn:cz:123456-12abCD</inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline>

<inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'>urn:nbn:cz:ab-12abCD</inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline>

<inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'>urn:nbn:cz:abcdef-12abCD</inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline>

<inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'>urn:nbn:cz:AB-12abCD</inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline>

<inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'>urn:nbn:cz:ABCDEF-12abCD</inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline>

<inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'>urn:nbn:cz:abcDEF-12abCD</inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline>

<inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'>urn:nbn:cz:1abc-12abCD</inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline>

### kód dokumentu
<inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'>urn:nbn:cz:nk-123456</inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline>

<inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'>urn:nbn:cz:nk-abcdef</inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline>

<inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'>urn:nbn:cz:nk-ABCDEF</inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline>

<inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'>urn:nbn:cz:nk-ABCdef</inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline>

<inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'>urn:nbn:cz:nk-12abCD</inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline>

### Case sensitivity
<inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'>urn:nbn:cz:nk-000m65</inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline>

<inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'>URN:nbn:cz:nk-000m65</inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline>

<inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'>urn:NBN:cz:nk-000m65</inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline>

<inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'>urn:nbn:CZ:nk-000m65</inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline>

<inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'>urn:nbn:cz:NK-000m65</inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline>

<inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'>urn:nbn:cz:NK-000M65</inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline>

<inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'>URN:NBN:CZ:NK-000M65</inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline>

## Realné příklady (resolver-dev)
Příklady budou fungovat korektně po přepnutí Rozšíření (v nastavení, viz výše) na resolver-dev. Budou samozřejmě fungovat i v resolver-prod, nicméně stejné urn:nbn může být v různých instalacích resolveru v různých stavech - např. volné v resolver-prod a aktivní v resolver-dev.
### Volné
<inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'>urn:nbn:cz:nk-000xxx</inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline>

<inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'>urn:nbn:cz:mzk-000xxx</inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline>

### Rezervováno
<inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'>urn:nbn:cz:nk-0000aa</inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline>

<inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'>urn:nbn:cz:aba001-0005bk</inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline>

<inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'>urn:nbn:cz:mzk-00000g</inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline>

<inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'>urn:nbn:cz:tst03-00000c</inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline>

### Deaktivováno
<inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'>urn:nbn:cz:aba001-00003u</inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline> (s poznámkou)

<inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'>urn:nbn:cz:nk-000178</inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline> (bez poznámky)

### Aktivní
<inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'>urn:nbn:cz:ik-007920</inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline>

<inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'>urn:nbn:cz:ik-000000</inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline>

<inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'>urn:nbn:cz:nk-000m65</inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline>

<inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'>urn:nbn:cz:aba001-0000iz</inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline>

<inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'>urn:nbn:cz:aba001-000207</inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline>

<inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'>urn:nbn:cz:aba001-0005hn</inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline> (s predchudcem)

<inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'>urn:nbn:cz:aba001-0005hq</inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline> (s dvema predchudci)

<inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'>urn:nbn:cz:rych01-000003</inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline> (s registrar-scope id)

<inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'>urn:nbn:cz:mzk-005wo2</inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline> (s jednou DI)

<inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'>urn:nbn:cz:duha-0000s1</inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline> (duha, DI, registrar-scope id)

<inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'>urn:nbn:cz:ik-007920</inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline> (2 aktivni DI ve stejne dig. knihovne)

<inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'>urn:nbn:cz:ik-000000</inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline> (3 aktivni DI ve stejne dig. knihovne)

<inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'>urn:nbn:cz:nk-000m65</inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline> (2 aktivni DI v ruznych dig. knihovnach)

<inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'>urn:nbn:cz:nk-00000h</inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline>

<inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'><inline class='urn-nbn-cz'><inline class='urn-nbn-cz-value'>urn:nbn:cz:nk-00000i</inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline></inline><div class='urn-nbn-cz-info'></div></inline>


