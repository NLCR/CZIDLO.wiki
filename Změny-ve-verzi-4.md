# Přehled změn ve verzi 4 #

## Automatizace procesu sestavení aplikace a testů s použitím standardních nástrojů pro Javu (maven) včetně webového frontendu v GWT a jeho dokumentace ##

Tato změna znamená zlepšení procesu sestavení a instalace aplikace pro programátory. Zahrnuje:

 * vytvoření top-level pom.xml pro celý projekt pro sestavení všech subprojektů (persistence, správa procesů, webová aplikace)
 * webová aplikace se sestavuje procesem maven stejně jako ostatní subprojekty včetně podpory pro nástroj GWT - příkaz mvn gwt:run
 * do webové aplikace přidány závislosti na knihovnách do pom.xml

## Rozšíření procesu pro export URN:NBN záznamů podle uživatelem zvolených kritérií ##

Tato změna znamená rozšíření možností exportu URN:NBN záznamů podle jednoho nebo více administrátorem zadaných kritérií. Tato funkcionalita je zásadní z hlediska správy a kontroly URN:NBN záznamů administrátorem.

### Původní stav ###
V původní verzi bylo přes webové rozhraní v záložce „PROCESY“ možno spustit export URN:NBN záznamů pouze podle jediného kritéria, jímž byl jeden zvolený registrátor. Tato funkce je nedostatečná pro správu a kontrolu URN:NBN záznamů administrátorem.

### Nové možnosti správy procesů ###
V kategorii „PLÁNOVÁNÍ PROCESŮ“ v rámci webové aplikace je v záložce „PROCESY“ tlačítko „EXPORT URN:NBN“. Administrátor může při stisknutí tlačítka zaškrtnout jeden nebo více parametrů z daných kategorií, na základě kterých je exportována výsledná množina záznamů z databáze CZIDLO, která splňuje všechny zadané parametry. Některé kategorie (jejich parametry) nemusejí být vybrány.

### Kategorie parametrů a jednotlivé parametry ### 
* __Časové období__ - Tato kategorie umožňuje vybrat časové období, v rámci kterého byly URN:NBN záznamy vygenerovány. Parametry zahrnují tyto položky: rok, měsíc, den, hodina, minuta, sekunda. Tyto položky se uplatňují ve dvou podkategoriích – počáteční okamžik časového období, konečný okamžik časového období. V rámci této kategorie musí být logicky vždy zadány všechny parametry.
* __Registrátor__ - Parametry v této kategorii odpovídají jednotlivým registrátorům, označených kódem registrátora. Administrátor může označit jednoho nebo více registrátorů, ke kterým se URN:NBN záznamy vztahují, a to v okně se seznamem kódů registrátorů řazeným podle abecedy. V rámci této kategorie musí být logicky vždy vybrán alespoň jeden parametr (tj. alespoň jeden registrátor).
* __Mód registrace__ - Parametry v této kategorii odpovídají jednotlivým modům přidělění URN:NBN při registrace digitálního dokumentu, tj. přidělení systémem (nejtypičtější příklad), přidělění registrátorem (výjimečný případ daný historickým vývojem systému ČIDLO), přidělení na základě předchozí rezervace (mód umožňující registrátorovi přidělit si omezený počet URN:NBN do zásoby pro případ krátkodobého výpadku CZIDLO).
* __Druh dokumentu__ - Parametry této kategorie jsou povolené typy dokumentů (klasifikované podle typu intelektuální entity, v primární databázi atribut entityType), kterým lze přidělit identifikátor URN:NBN: *monografie*, *svazek monografie*, *periodikum*, *ročník periodika*, *číslo periodika*, *vysokoškolská závěrečná práce*, *analytikum*, *jiná intelektuální entita* (obecně klasický knihovní dokument, nikoliv audionahrávky apod.). V rámci této kategorie musí být logicky vždy vybrán alespoň jeden parametr (tj. alespoň jeden typ dokumentu).
* __Záznamy postrádající klíčové identifikátory__ - Parametry této kategorie jsou tři klasické identifikátory – Číslo České národní bibliografie (čČNB), ISBN, ISSN. Vybrání parametru znamená požadavek takové množiny výpisů URN:NBN záznamů, která neobsahuje dané identifikátory. Absence těchto identifikátorů může někdy poukazovat na významnou chybu v produkci digitalizovaných dokumentů. Parametry této kategorie mají povahu konjunkce.
* __Počet digitálních instancí__ - Tato kategorie obsahuje jediný parametr, jehož označením bude vygenerován výpis obsahující u každého URN:NBN záznamu počet digitálních instancí k danému záznamu (tj. k danému digitálnímu dokumentu označenému identifikátorem URN:NBN), tedy na kolika internetových adresách URL je daný dokument zpřístupňován uživateli.
* __Platnost URN:NBN__ - Tato kategorie obsahuje tři parametry, jež se vzájemně vylučují: všechny, aktivní, neaktivní. Aktivní URN:NBN je takové, jež označuje funkční dokument (dokument, který je buď uložen v digitálním repozitáři, nebo současně též v digitální knihovně, a který není ve vztahu k jinému dokumentu předchůdcem). Neaktivní URN:NBN je takové, které označuje nefunkční dokument (takový, který je ve vztahu k jinému dokumentu předchůdcem, nebo takový, který zanikl).

## Úprava a rozšíření manuálního vkládání záznamů k URN:NBN ##
Tato změna rozšiřuje manuální vkládání metadatových záznamů k digitálnímu dokumentu (URN:NBN) o následující možnosti:

* kategorizace digitálního dokumentu typu analytikum podle atributu „e-born“ ANO / NE (atribut „NE“ logicky implikuje, že jde o digitalizovaný dokument)
* vyplnění metadatových položek v kategorii digitální instance v pozdější fázi procesu manuálního vkládání (po přidělení/potvrzení URN:NBN)
* editování stávajících metadatových položek v kategorii digitální instance v pozdější fázi procesu manuálního vkládání

Při editaci (aktualizaci) stávajícího obsahu metadatové položky „URL“ (tj. konkrétní URL adresy) v kategorii digitální instance je archivována (deaktivována) digitální instance s původní URL a vytvořena nová digitální instance s aktuální URL. Podobně, jako se chová proces OAI Adapter.

Pozn.: v případě obsahů ostatních metadatových položek v kategorii digitální instance nejsou archivovány původní obsahy těchto polí (důvod: irelevantní).

## Editace webového rozhraní administrátorem ##

Zde se jedná o dvě změny. Tyto funkce slouží administrátoroví pro úpravy webového rozhraní, které je hlavním přístupovým bodem pro čtenáře a zástupce registrátorů.

* __Editace obsahů panelů info a pravidla__: Byl zjednodušen způsob editace obsahů panelů info a pravidla. Editace jejich obsahů je nyní řešena uživatelsky přívětivým způsobem - přes webové rozhraní. Doposud bylo nutné editovat soubory na serveru. Byl využit GWT plugin pro editaci textu s možností volby velikosti písma, zvýraznění, podtržení či barvy textu. Obsah se ukládá do databáze.
* __Možnost měnit pořadí v seznamu registrátorů/archivátorů, nebo záznamy skrýt__: Řazení v seznamu registrátorů a archivátorů umožňuje administrátorovi měnit pořadí v seznamu podle důležitosti daného registrátora nebo archivátora, a to buď metodou „drag and drop“, nebo zadáním pořadí do okénka u daného registrátora nebo archivátora. Skrytí záznamu o registrátorovi nebo archivátorovi umožňuje skrýt pro webové uživatele ty instituce, pro které administrátor z nějakého důvodu nepovažuje za vhodné, aby se zobrazovaly (i přihlášeným uživatelům kromě těch s právy administrátora).