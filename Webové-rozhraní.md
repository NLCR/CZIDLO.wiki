# Webové rozhraní #

(Primární) webové rozhraní umožňuje správu uživatelů, registrátorů, digitálních knihoven apod. Dále vyhledávání záznamů a jejich případnou editaci. Přes webové rozhraní je také možné spouštět definované procesy, jako je např. OAI Adapter.

## Vyhledávání ##

Vyhledávání pracuje pouze s obsahy záznamů IE_IDENTIFIER. Jedná se o názvové údaje intelektuálních entit včetně identifikátorů ISBN, ISSN a ČČNB. Výjimkou je identifiátor URN:NBN, podle kterého lze také vyhledávat. U vyhledávání od verze 4.2 nezáleží na vyhledávání a výsledky vyhledávání vypadají následovně:

* začíná-li řetězec na **"urn:nbn:"**, bude vrácen nejvýše jeden záznam, pokud byl řetězec platným urn:nbn.
* začíná-li řetězec na **"isbn"**, **"isbn:"**, nebo **"isbn: "**, jsou vráceny záznamy, které obsahují toto ISBN. Navíc případné mezery a pomlčky jsou odstraněny, protože interní reprezentace ISBN pomlčky ani mezery nezachovává.
* začíná-li řetězec na **"cnb"**, nebo **"čnb"**, prefix je nahrazen standardním "cnb" a jsou jsou vráceny záznamy, které obsahují toto čČNB.
* začíná-li řetězec na **"issn"**, **"issn:"**, nebo **"issn: "**, jsou vráceny záznamy, které obsahují toto ISSN.
* V ostatních případech funguje vyhledávání nad názvovými údaji. Z vyhledávaného řetězce se jsou zakázané znaky (', :, !, &) nahrazeny mezerou. Celý řetězec se pak rozseká na jednotlivá slova podle mezer. Vráceny jsou záznamy, které obsahují všechna tato slova (kromě slov kratších, než tři znaky) ve svých názvových údajích.

Pokud má celý vyhledávaný řetězec délku větší, než 100 znaků, je zkrácen na 100 znaků.