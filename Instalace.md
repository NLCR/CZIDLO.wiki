# Předpoklady #
Systém potřebuje ke svému provozu middleware, jehož instalace není předmětem této dokumentace. Jedná se o:

  * Apache Tomcat ve verzi 6 a vyšší. Případně jiný servletový kontejner. Korektní fungování všech součástí v jiných aplikačních serverech nezaručujeme.
  * PostgreSQL ve verzi 8 a vyšší.
  * Apache HTTP Server či jiný webový server. Není úplně nutné tutu komponentu použít a je možné systém provozovat bez ní, má to ale spoustu nevýhod.

# Instalační soubory #
V sekci [releases](https://github.com/NLCR/CZIDLO/releases) najdete vždy aktuální instalační balík **installation-verze.zip**. Ten by měl obsahovat zejména následující soubory:
  * **README.TXT** - návod k instalaci podobný tomuto dokumentu
  * **web.war** - aplikace pro uživatelské webové rozhraní
  * **api.war** - aplikace pro aplikační rozhraní pro rezolvování a přístup dalších systémů. API je popsáno [zde](API.md).
  * **OaiPmhProvider.war** - OAI-PMH data provider
  * **initDatabase.sql** - SQL skript pro inicializaci databáze


# Instalace #

Nejprve je nutné stáhnout a rozbalit instalační balík.

## Inicializace databáze PostgreSQL ##
Nejprve je potřeba vytvořit primární databázi CZIDLO pod některým databázovým uživatelem. Druhým krokem je vytvoření potřebných tabulek, sekvencí a indexů. K tomu slouží skript _initDatabase.sql_, který lze spustit např. programem psql.

Skript také vytvoří prvotního uživatele, který disponuje administrátorskými právy. Jeho přihlašovací údaje jsou:
  * jméno: **admin**
  * heslo: **adminPassword**
Vzhledem k tomu, že není aktuálně možné uživatelská hesla měnit, **je nutné tohoto uživatele smazat, jakmile jím bude vytvořen nový uživatel s adminstrátorskými právy!**

## Instalace webových aplikací ##
Dalším krokem je instalace tří webových aplikací do servletového kontejneru. Ty jsou distribuovány v podobě war archivů.
Pro Apache Tomcat stačí nakopírovat soubory **web.war**, **api.war** a **OaiPmhProvider.war** do adresáře **$TOMCAT\_HOME/webapps**. Tomcat se již postará o instalci aplikací, což by se mělo projevit v jeho logu ($TOMCAT\_HOME/logs/catalina.out).

Není nutné instalovat všechny aplikace. Ty fungují nezávisle na sobě, takže můžete zvolit některé z dalších možností nasazení. Např:
  * web.war + api.war - pokud není požadováno rozhraní OAI-PMH
  * api.war - jen pro importy a rezolvování (s tím, že část web bude dostupná jinde)
  * každý modul v jiném aplikačním serveru (případně na různých strojích) - kvůli lepšímu škálování.

## Napojení webových aplikací na databázi ##
Všechny moduly (ať už nasazeny kdekoliv) musí být připojeny ke stejné databázi, která byla inicializována v sekci [Instalace](Instalace.md).
Pool databázových připojení aplikace získávají od aplikačního serveru pomocí JNDI. Připojení k databázi tedy musí být definováno v jednom z:
  * $TOMCAT\_HOME/conf/context.xml - globálně pro všechny aplikace. Pozor na to, že pro každou nasazenou aplikaci a definovaný zdroj (např. pool databázových připojení) je tento zdroj alokován. Např. při použití parametru _initialSize_ s hodnotu 3 a deseti nasazenými aplikacemi bude během nastartování alokováno hned 30 připojení do databáze!.
  * $TOMCAT\_HOME/webapps/$APPLICATION\_NAME/META-INF/context.xml - pro každou aplikaci zvlášť uvnitř nasazené aplikace
  * $TOMCAT\_HOME/conf/Catalina/localhost/$APPLICATION\_NAME.xml - pro každou aplikaci zvlášť mimo nasazené aplikace

Nejflexibilnější je poslední možnost. Zdroje jsou definovány pro každou aplikaci zvlášť a je možné pro každou zvlášť nakonfigurovat _maxActive_, _maxIdle_, _maxWait_. Také není nutné konfiguraci změnit při nasazení nové verze CZIDLa - definice JNDI zdroje v $TOMCAT\_HOME/conf/Catalina/localhost/$APPLICATION\_NAME.xml přebije definici zdroje se stejným jménem v $TOMCAT\_HOME/webapps/$APPLICATION\_NAME/META-INF/context.xml.
Pro více informací konzultujte [dokumentaci Tomcatu](http://tomcat.apache.org/tomcat-7.0-doc/config/context.html).

Definice zdroje _databázové připojení_ pak vypadá nějak takto:
```xml

<Resource name="jdbc/postgres"
          type="javax.sql.DataSource"
          driverClassName="org.postgresql.Driver"
          url="jdbc:postgresql://localhost:5432/czidlo_core"
          auth="Container"
          username="resolver"
          password="resolver"
          maxActive="100" maxIdle="30" maxWait="200"
/>
```

Mějte na paměti, že war archivy již obsahují definici kontextu aplikace (včetně tohoto zdroje), který Tomcat při instalaci nakopíruje do $TOMCAT\_HOME/webapps/$NÁZEV\_APLIKACE/META-INF/context.xml.

## Konfigurace jednotlivých aplikací ##
Každou z aplikací je možné (nutné) do určité míry konfigurovat. Konfigurace je vždy uložena v properties souborech.

### Aplikace api ###
Konfiguraci lze nalézt v souboru $TOMCAT\_HOME/webapps/api/WEB-INF/classes/api.properties.

```bash
#################################
#-------------------------------#
#- CONFIGURATION OF MODULE API -#
#-------------------------------#
#################################


#################################################
# global configuration used by multiple modules #
#################################################
#if this is set to true the application will not allow imports and other data updates

#@mandatory
czidlo.readOnly=false

#whether running in development mode. default value is false
#@mandatory
czidlo.develMode=false

#two-letter language code in URN:NBN schema according to ISO 3166, e. g. "cz"
#@mandatory
czidlo.languageCode=cz

#name of the administrator
#@optional
czidlo.admin.name=

#email of the administrator
#@optional
czidlo.admin.email=urnnbn@nkp.cz

#location of file for logs of all the apps; these logs are available to admin-users through web interface
#@mandatory 
czidlo.admin.logFile=/path/accessible/by/all/modules/admin.log

#URL to response.xsd (used for building responses in xml)
czidlo.api.v3.response-xsd=http://resolver.nkp.cz/api/v3/response.xsd
czidlo.api.v4.response-xsd=http://resolver.nkp.cz/api/v4/response.xsd


###############################
# configuration of module api #
###############################

#maximal number of prined urn:nbn records for operation GET /v{api_version}/registrars/{REGISTRAR_CODE}/urnNbnReservations
#if number of records is higher than this only the number itself is printed
api.getReseravations.maxReservedToPrint=30

#default number of records returned by operation POST /v{api_version}/registrars/{REGISTRAR_CODE}/urnNbnReservations
api.reservation.defaultSize=10

#maximal number of records returned by operation POST /v{api_version}/registrars/{REGISTRAR_CODE}/urnNbnReservations
api.reservation.maxSize=100

#@mandatory 
#this will be used for redirections to web search if no digital instance is found (or invalid urn:nbn) within resolvation 
api.webSearchUrlPrefix=https://resolver.nkp.cz/web/?q=
```

### Aplikace web ###
Konfiguraci lze nalézt v souboru $TOMCAT\_HOME/webapps/web/WEB-INF/classes/web.properties.
```bash
#################################
#-------------------------------#
#- CONFIGURATION OF MODULE WEB -#
#-------------------------------#
#################################


#################################################
# global configuration used by multiple modules #
#################################################

#if this is set to true the application will not allow imports and other data updates
#@mandatory
czidlo.readOnly=false

#whether running in development mode. default value is false
#@mandatory
czidlo.develMode=false

#two-letter language code in URN:NBN schema according to ISO 3166, e. g. "cz"
#@mandatory
czidlo.languageCode=cz

#name of the administrator
#@optional
czidlo.admin.name=

#email of the administrator
#@optional
czidlo.admin.email=urnnbn@nkp.cz

#location of file for logs of all the apps; these logs are available to admin-users through web interface
#@mandatory 
czidlo.admin.logFile=/path/accessible/by/all/modules/admin.log


###############################
# configuration of module web #
###############################

#whether links to the aleph catalog should be generated from ccnb
#@mandatory
web.aleph.showLinks=true

#aleph base url (for links to the catalog) 
#@optional (mandatory if web.aleph.showLinks=true)
web.aleph.url=http://aleph.nkp.cz

#aleph base (for aleph links)
#@optional (mandatory if web.aleph.showLinks=true)
web.aleph.base=CNB

#login page (can point to another CZIDLO installation) 
#@fromVersion 4.0
web.login.page=spring_security_login

#@optional
#web.gaTrackingCode=UA-XXXXX-X

##########################################
# configuration of module processManager #
##########################################

#directory for storing data (logs, output) of jobs
#@mandatory
process.scheduler.jobsDataDir=/path/to/process/dir

#primary database configuration used by processes
#@mandatory
czidlo.db.host=localhost
czidlo.db.port=5432
czidlo.db.database=czidlo_core
czidlo.db.login=czidlo
czidlo.db.password=czidlo

#maximal number of jobs (owned by admin users) running simultaneously
#@mandatory
process.scheduler.maxRunning.admin=2

#maximal number of jobs (owned by general users) running simultaneously
#@mandatory
process.scheduler.maxRunning.user=1

#url of XSD to validate digital document registration data for OAI-ADAPTER process 
#@manadatory
oaiAdapter.digDocRegistrationXsdUrl=http://resolver.nkp.cz/api/v3/digDocRegistration.xsd

#url of XSD to validate digital instance import data
#@manadatory
oaiAdapter.digInstImportXsdUrl=http://resolver.nkp.cz/api/v3/digInstImport.xsd

#czidlo api url for OAI-ADAPTER process
#@manadatory
oaiAdapter.czidlo_api.baseUrl=resolver.nkp.cz/api
```


### Aplikace oaiPmhProvider ###
Konfiguraci lze nalézt v souboru $TOMCAT\_HOME/webapps/oaiPmhProvider/WEB-INF/classes/oaiPmhProvider.properties.
```bash
##################################################
#------------------------------------------------#
#- CONFIGURATION OF MODULE OAI OAI-PMH-PROVIDER -#
#------------------------------------------------#
##################################################


#################################################
# global configuration used by multiple modules #
#################################################

#if this is set to true the application will not allow imports and other data updates
#@mandatory
czidlo.readOnly=false

#whether running in development mode. default value is false
#@mandatory
czidlo.develMode=false

#two-letter language code in URN:NBN schema according to ISO 3166, e. g. "cz"
#@mandatory
czidlo.languageCode=cz

#name of the administrator
#@optional
czidlo.admin.name=

#email of the administrator
#@optional
czidlo.admin.email=urnnbn@nkp.cz

#location of file for logs of all the apps; these logs are available to admin-users through web interface
#@mandatory 
czidlo.admin.logFile=/path/accessible/by/all/modules/admin.log

#URL to response.xml that can be used to validate API and OAI-PMH provider responses
czidlo.api.v3.response-xsd=http://resolver.nkp.cz/api/v3/response.xsd
czidlo.api.v4.response-xsd=http://resolver.nkp.cz/api/v4/response.xsd


########################################
# configuration of module oai provider #
########################################

#name of repository  (will be present in response of Identify operation)
provider.repositoryName=URN:NBN Resolver for Czech republic (language code \"cz\")

#oai provider base url (will be present in response of Identify operation)
provider.baseUrl=http://resolver.nkp.cz/oaiPmhProvider/provider

#url of web interface of oai provider (will be present in response of Identify operation)
provider.webUrl=http://resolver.nkp.cz/oaiPmhProvider/web

#earliest datestamp (will be present in response of Identify operation)
provider.earliestDatestamp=2010-10-06T00:00:00Z

#maximal number of records returned by operation ListIdentifiers
#if result is bigger, resumption token is returned
provider.ListIdentifiers.maxSize=100

#maximal number of records returned by operation ListRecords
#if result is bigger, resumption token is returned
provider.ListRecords.maxSize=20

#number of minutes after which the ListIdentifier or ListRecord request is dropped 
#if not refreshed by following request with resumptionToken
provider.ListRequests.minutesValid=3
```

### Aplikace processDataServer ###
Konfiguraci lze nalézt v souboru $TOMCAT\_HOME/webapps/processDataServer/WEB-INF/classes/processDataServer.properties.
```bash
#################################################
#-----------------------------------------------#
#- CONFIGURATION OF MODULE PROCESS-DATA-SERVER -#
#-----------------------------------------------#
#################################################


#################################################
# global configuration used by multiple modules #
#################################################

#location of file for logs of all the apps; these logs are available to admin-users through web interface
#@mandatory 
czidlo.admin.logFile=/path/accessible/by/all/modules/admin.log


###############################################
# configuration of module process-data-server #
###############################################

#directory for storing data (logs, output) of jobs
#@mandatory
process.scheduler.jobsDataDir=/path/to/process/dir

#primary database configuration used by processes
#@mandatory
czidlo.db.host=localhost
czidlo.db.port=5432
czidlo.db.database=czidlo_core
czidlo.db.login=czidlo
czidlo.db.password=czidlo

#maximal number of jobs (owned by admin users) running simultaneously
#@mandatory
process.scheduler.maxRunning.admin=2

#maximal number of jobs (owned by general users) running simultaneously
#@mandatory
process.scheduler.maxRunning.user=1

#url of XSD to validate digital document registration data for OAI-ADAPTER process 
#@manadatory
oaiAdapter.digDocRegistrationXsdUrl=http://resolver.nkp.cz/api/v3/digDocRegistration.xsd

#url of XSD to validate digital instance import data
#@manadatory
oaiAdapter.digInstImportXsdUrl=http://resolver.nkp.cz/api/v3/digInstImport.xsd

#czidlo api url for OAI-ADAPTER process
#@manadatory
oaiAdapter.czidlo_api.baseUrl=resolver.nkp.cz/api
```

# Logování #
Jako logovací framework je použito standardní java.util.logging.
Loggery jsou vždy pojmenovány plným názvem tříd (případně názvem nadtříd) metod, které něco logují. Je tedy možné připojit handlery na základě hierarchie balíků. Např.:
  * cz.nkp.urnnbn.core.persistence pro modul persistence (přístup k databázi)
  * **cz.nkp.urnnbn.services** pro servisní vrstvu
  * **cz.nkp.urnnbn.rest** pro modul API
  * **cz.nkp.urnnbn.oaipmhprovider** pro modul OAI-PMH provider
  * **cz.nkp.urnnbn.server** pro serverovou část modulu WEB

# Webový server jako frontend #
V produkčním nasazení je nutné, aby byly aplikace dostupné na portu 80 (a 443).
Samotný Tomcat většinou neběží pod rootem a nemůže tedy obsadit žádný port nižší než 1024 - obvykle je dostupný na portu 8080 (a 8443).

Typickým řešením je použití webového serveru (např. Apache HTTP Server) jako frontendu s aplikačním serverem (Tomcat) jako backend.
Webový prohlížeč (či aplikace přistupující k API nebo OAI-PMH) potom komunikuje s webovým serverem, který zprostředkovává komunikaci s aplikačním serverem, typicky protokolem AJP. Aplikační server tak nemusí být přístupný vnějšímu světu.

Existuje několik způsobů, jak zajistit komunikaci mezi webovým a aplikačním serverm. Pro Apache HTTP Server např. pomocí modulů mod\_proxy\_ajp nebo mod\_jk.

Webový server pak může zajistit i další předzpracování paketů jako:
  * podporu HTTPS
  * přesměrování z HTTP na HTTPS, kde to je potřeba
  * tento typ přesměrování:  http://czidlo_domena.cz/urn:nbn:cz:aba001-000001 --> http://mydomain.cz/api/v2/resolver/urn:nbn:cz:aba001-000001
  * přesměrování http://czidlo_domena.cz --> http://czidlo_domena.cz/web
  * rozložení zátěže mezi několik aplikačních serverů

Pokud chcete používat API pro importy a jiné autorizované operace, je nutné nějak HTTPS zajistit.
Apache by navíc měl být více bezpečný, než samotný Tomcat, vzhledem k obrovskému množstí instalací (a nejen pro svět Javy).
Je také vhodné realizovat různá přesměrování, čehož v samotném Tomcatu není jednoduché dosáhnout.

# Lokace aplikací #
Bez jakéhokoliv přesměrování a pouze s aplikačním serverem jsou aplikaci dostupné na těchto url (až na doménu):
  * http://czidlo_domena.cz:8080/web - primární webové rozhraní vyhledávání, administraci apod.
  * http://czidlo_domena.cz:8080/api - API pro strojový přístup a také rezolvování
  * http://czidlo_domena.cz:8080/OaiPmhProvider - OAI-PMH provider s jednoduchým webovým rozhraním

Vždy by měla být dostupná alespoň instalace Národní Knihovny České republiky na adrese http://resolver.nkp.cz ([WEB](http://resolver.nkp.cz/web), [API](http://resolver.nkp.cz/api), [OAI-PMH Provider](http://resolver.nkp.cz/OaiPmhProvider)).