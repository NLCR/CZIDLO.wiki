# Úvod #

URN:NBN Resolver sestává ze tří webových aplikací a několika dalších sdílených modulů. Vzájemné závislosti jsou definovány pomocí mavenu. Následující diagram zobrazuje vzájemné závislost mezi moduly (externí knihovny nejsou znázorněny).

![Moduly CZIDLO](https://github.com/NLCR/CZIDLO/blob/master/wiki-imgs/architecture.jpg)

# Popis modulů #
  * **core** obsahuje třídy používané všemi ostatními moduly, zejména _DTO_ objekty přenášející data z databáze, přes servisní vrstvu do prezentační vrstvy a zpět.
  * **persistence** zajišťuje perzistenci dat aplikace, tedy načítání dat z databáze do _DTO_ objektů a naopak ukládání stavu _DTO_ objektů zpět do databáze. Nebyl použit žádný _ORM_ framework, ale relativně nízkoúrovňové _JDBC_. Samozřejmostí je použití **poolu připojení** k databázi a konstrukcí **PreparedStatement**. Modul je důkladně otestován - při každé kompilaci musí projít všech 178 jednotkových testů _JUnit_.
  * **services** obsahuje kód servisní vrstvy. Ta překládá nízkoúrovňová volání modulu _persistence_ na vysokoúrovňová volání určená pro webové aplikace. Zajišťuje například překlad výjimek a řeší autorizaci operací.
  * **web-common** obsahuje funkcionalitu sdílenou napříč webovými aplikacemi, jako je autentizace a načítání konfigurace z properties.
  * **xml** má na starosti transformaci _DTO_ objektů do XML, která jsou výstupem aplikací _api_ a _OaiPmhProvider_. Druhou hlavní funkcí je validace a následná transformace XML získaných při importu záznamů v aplikaci _api_ zpět do _DTO_ objektů.
  * **api** zprostředkovává RESTful aplikační rozhraní pro _registraci digitálních dokumentů_, vkládání/odstraňování digitálních instancí a další operace. Zajišťuje také rezolvování.
  * **web** je rozhraní určené pro přístup uživatelů, tedy vyhledávání záznamů, zobrazování metadat a správu uživatelských účtů, registrátorů, digitálních knihoven, katalogů apod.
  * **oaiPmhProvider** realizuje OAI-PMH data provider pro záznamy uložené v databázi Resolveru.


# Použité technologie #
Veškeré moduly jsou napsány v jazyce Java 6. Webové aplikace, distribuované v podobě _war_ archivů, jsou určeny pro běh v servletovém kontejneru splňujícím specifikaci Java Servlet 3.0 - např. Apache Tomcat. Ostatní použité technologie jsou:
  * [Google Web Toolkit](https://developers.google.com/web-toolkit/)
  * [Jersey](http://jersey.java.net/)
  * [Spring security](http://static.springsource.org/spring-security/site/)
  * [PostgreSQL](http://www.postgresql.org/), JDBC
  * [XOM](http://www.xom.nu/), XSLT, XSD, XPath
  * [Joda Time](http://joda-time.sourceforge.net/)


# Build ze zdrojových kódů #
K vybudování jednotlivých aplikací není potřeba instalovat žádné další knihovny do lokálního repozitáře - všechny závislosti by měly být dostupné z Maven Central Repository.
Pro vytvoření war archivu některé z webových aplikací stačí tedy stáhnout zdrojové kódy a v kořenovém adresáři vybrané aplikace spustit _maven install_.
Nicméně dvě potřebné závislosti nejsou dostupné v Maven Central z licenčních důvodů. Je proto nutné stáhnout si jar soubory z webu Oracle a přidat do lokálního Maven repozitáře:
## jta ##
Artefakt _javax.transaction:jta:jar:1.0.1B_ je ke stažení na  http://www.oracle.com/technetwork/java/javaee/jta/index.html. Instalace:
```
mvn install:install-file -DgroupId=javax.transaction -DartifactId=jta -Dversion=1.0.1B -Dpackaging=jar -Dfile=/path/to/jta-1.0.1B.jar
```
## jdbc-stdex ##
Artefakt _javax.sql:jdbc-stdext:jar:2.0_ je ke stažení na http://www.oracle.com/technetwork/java/javasebusiness/downloads/java-archive-downloads-database-419422.html. Instalace:
```
mvn install:install-file -DgroupId=javax.sql -DartifactId=jdbc-stdext -Dversion=2.0 -Dpackaging=jar -Dfile=/path/to/jdbc-stdext-2.0.jar
```




