# OAI Adapter #
[Uživatelský manuál ke stažení v pdf](https://github.com/NLCR/CZIDLO/raw/master/documents/OaiAdapter%20-%20u%C5%BEivatelsk%C3%BD%20manu%C3%A1l.pdf)

OAI Adapter je nástroj pro ulehčení vkládání a aktualizací digitálních instancí, případně registraci digitálních dokumentů. Je určen pro ty digitální knihovny, které disponují OAI-PMH rozhraním. Skládá se z těchto komponent:
  * __OAI Harvester__ - sklízí záznamy z OAI-PMH rozhraní digitální knihovny
  * __Transformer__ - transformuje sklizené záznamy na data pro _CZIDLO API_. Tedy data na vstupu operace _registrace digitálního dokumentu_ a operace _import digitální instance_. Transformace jsou realizovány pomocí technologie XSLT (verze 1.0). Jsou proto potřeba vždy dva XSLT soubory.
  * __CZIDLO Connector__ - modul přistupující k _CZIDLO API_. Provádí operace _registrace DD_, _import DI_ a některé další.

# Průběh #
OAI Adapter je možné chápat jako proces, jehož jedno spuštění probíhá zjednodušeně takto:
  * Během inicializace se načtou XSL transformace ze souborů, ověří se, zda je pro určeného registrátora povolen zvolený mód registrace, apod.
  * Harvester postupně sklízí záznamy z OAI providera digitální knihovny
  * Pro každý záznam pak:
    1. Sklizený záznam se transformuje jednak na vstup operace _registrace DD_, jednak na vstup operace _import DI_
    2. Vstupy obou transformací jsou validovány podle xsd. Je tedy nutné, aby byly vytvořeny oba validní záznamy.
    3. Pokud digitální dokument není v CZIDLO nalezen, je provedena  _registrace digitálního dokumentu_, vstupem je xml dokument odvozený (transformovaný) ze záznamu z OAI.
    4. Import digitální instance, deaktivace neaktuální DI.
      1. Pro kombinaci DD + registrátor + digitální knihovna je nalezena DI. Ta může existovat nejvýše jedna.
      2. Pokud taková DI neexistuje, je importovaná nová DI odvozená z OAI záznamu (_připravená DI_).
      3. Pokud DI existuje a neliší se od _připravené DI_, pokračuje se dalším záznamem.
      4. Pokud se DI liší (změna url, případně dostupnosti), je aktuální DI deaktivována a importována _připravená DI_.


OAI Adapter tedy primárně zajišťuje aktuálnost DI. To je potřeba například v následujících situacích:
  * Změní se url digitální knihovny a proto i url na jednotlivé tituly (url je hlavní částí DI).
  * Změní se viditelnost některých záznamů.
  * Registrátor nemá nástroje pro registraci DD. Pokud má jeho digitální knihovna OAI-PMH provider, může registrátor použít tento nástroj také k registraci DD, nejen k importu DI.

OAI Adapter prochází všechny záznamy a aktualizuje jen ty, které se změnily.

## Digram průběhu pro jeden záznam ##
![Digram běhu OAI Adapteru pro jeden záznam](https://github.com/NLCR/CZIDLO/blob/master/wiki-imgs/oaiAdapter_single_record.jpg)

# Konfigurace #
Konfigurace pro průběh OAI Adapteru se skládá z:
  * konfigurace OAI: base url, metadatový prefix, případně _OAI-PMH set_
  * údaje pro CZIDLO API: API url, login, heslo, kód registrátora, mód registrace
  * určení XSL transformací
    1. záznam z OAI -> vstup pro registraci DD
    1. záznam z OAI -> vstup pro import DI

# Transformace #
XSL transformace se používají k výrobě vstupů pro operace _registrace DD_ a _import DI_ z původních xml dokumentů získaných z OAI repozitáře. Jsou tedy vždy potřeba právě dvě transformace.
## Příklady ##
### Časopis Duha Moravské zemské knihovny ###
  * Záznamy jsou z [OAI Provideru webu Duhy](http://duha.mzk.cz/oai?verb=Identify) ve formátu oai_dc.
  * [Několik záznamů z OAI](http://duha.mzk.cz/oai?verb=ListRecords&metadataPrefix=oai_dc)
  * [Jeden záznam z OAI](https://github.com/NLCR/CZIDLO/tree/master/examples/oaiAdapter_xslt/duha/analytical_oaiDc.xml)
  * Vstup operace _Registrace DD_
    * [XSL transformace](https://github.com/NLCR/CZIDLO/tree/master/examples/oaiAdapter_xslt/duha/analytical_oaiDc_to_czidloDd.xsl)
    * [transformovaný záznam](https://github.com/NLCR/CZIDLO/tree/master/examples/oaiAdapter_xslt/duha/analytical_czidloDd.xml)
  * Vstup operace _Import DI_
    * [XSL transformace](https://github.com/NLCR/CZIDLO/tree/master/examples/oaiAdapter_xslt/duha/analytical_oaiDc_to_czidloDi.xsl)
    * [transformovaný záznam](https://github.com/NLCR/CZIDLO/tree/master/examples/oaiAdapter_xslt/duha/analytical_czidloDi.xml)

### Staré mapy MZK ###
  * Záznamy jsou z [OAI Provideru MZK](http://oai.mzk.cz/MoZaKi/?verb=Identify) ve formátu marc21 (resp. marcxml).
  * [Několik záznamů z OAI](http://oai.mzk.cz/MoZaKi/?verb=ListRecords&metadataPrefix=marc21&set=collection:oldMaps)
  * [Jeden záznam z OAI](https://github.com/NLCR/CZIDLO/tree/master/examples/oaiAdapter_xslt/oldMaps/map_marc21.xml)
  * Vstup operace _Registrace DD_
    * [XSL transformace](https://github.com/NLCR/CZIDLO/tree/master/examples/oaiAdapter_xslt/oldMaps/map_marc21_to_czidloDd.xsl)
    * [transformovaný záznam](https://github.com/NLCR/CZIDLO/tree/master/examples/oaiAdapter_xslt/oldMaps/map_czidloDd.xml)
  * Vstup operace _Import DI_
    * [XSL transformace](https://github.com/NLCR/CZIDLO/tree/master/examples/oaiAdapter_xslt/oldMaps/map_marc21_to_czidloDi.xsl)
    * [transformovaný záznam](https://github.com/NLCR/CZIDLO/tree/master/examples/oaiAdapter_xslt/oldMaps/map_czidloDi.xml)

### Periodika z Krameria MZK ###
  * Záznamy jsou z [OAI Provideru Krameria MZK](http://kramerius.mzk.cz/oaiprovider/?verb=Identify) ve formátu oai_dc.
  * [Několik záznamů z OAI](http://kramerius.mzk.cz/oaiprovider/?verb=ListRecords&metadataPrefix=oai_dc&set=periodical)
  * [Jeden záznam z OAI](https://github.com/NLCR/CZIDLO/tree/master/examples/oaiAdapter_xslt/kramerius/periodical/periodical_oaiDc.xml)
  * Vstup operace _Registrace DD_
    * [XSL transformace](https://github.com/NLCR/CZIDLO/tree/master/examples/oaiAdapter_xslt/kramerius/periodical/periodical_oaiDc_to_czidloDd.xsl)
    * [transformovaný záznam](https://github.com/NLCR/CZIDLO/tree/master/examples/oaiAdapter_xslt/kramerius/periodical/periodical_czidloDd.xml)
  * Vstup operace _Import DI_
    * [XSL transformace](https://github.com/NLCR/CZIDLO/tree/master/examples/oaiAdapter_xslt/kramerius/periodical/periodical_oaiDc_to_czidloDi.xsl)
    * [transformovaný záznam](https://github.com/NLCR/CZIDLO/tree/master/examples/oaiAdapter_xslt/kramerius/periodical/periodical_czidloDi.xml)

### Monografie z Krameria  ###
  * Záznamy jsou z OAI Provideru neveřejného testovacího Krameria ve formátu oai_dc.
  * [Jeden záznam z OAI](https://github.com/NLCR/CZIDLO/tree/master/examples/oaiAdapter_xslt/kramerius/monograph/monograph1_oaiDc.xml)
  * Vstup operace _Registrace DD_
    * [XSL transformace](https://github.com/NLCR/CZIDLO/tree/master/examples/oaiAdapter_xslt/kramerius/monograph/monograph_oaiDc_to_czidloDd.xsl)
    * [transformovaný záznam](https://github.com/NLCR/CZIDLO/tree/master/examples/oaiAdapter_xslt/kramerius/monograph/monograph1_czidloDd.xml)
  * Vstup operace _Import DI_
    * [XSL transformace](https://github.com/NLCR/CZIDLO/tree/master/examples/oaiAdapter_xslt/kramerius/monograph/monograph_oaiDc_to_czidloDi.xsl)
    * [transformovaný záznam](https://github.com/NLCR/CZIDLO/tree/master/examples/oaiAdapter_xslt/kramerius/monograph/monograph1_czidloDi.xml)

# Spuštění #
OAI Adapter je možné spouštět dvěma způsoby:

## na serveru (přes webové rozhraní) ##
OAI Adapter je jedním z procesů, které je možné spustit na serveru.
Spuštění probíhá přes webové rozhraní CZIDLO a je povoleno jen přihlášeným uživatelům.
Dialog pro spouštění procesu vyžaduje zadání parametrů, jako je url OAI-PMH provideru atd. Dále je zde nutné vybrat dvě XSL transformace. Webové rozhraní CZIDLO obsahuje jednoduchou správu XSL transformací. Takže je nutné požadovanou transformaci nejprve na server nahrát a před spuštěním OAI Adapteru následně zvolit transformaci z dříve nahraných.

## lokálně ##
OAI Adapter je dostupný ve formě jar balíku, viz. sekce Download. Pro jeho spuštění je potřeba Java ve verzi alespoň 1.6. Jediným vstupním parametrem je soubor obsahující konfiguraci.
```
java -jar oaiAdapter.jar /path/to/configuration.properties
```
resp.
```
java -jar oaiAdapter.jar C:\path\to\configuration.properties
```
Příklad konfiguračního souboru:
```bash
###################
#  OAI PROVIDER   #
###################
oaiAdapter.oai.baseUrl=http://duha-devel.mzk.cz/oai
oaiAdapter.oai.metadataPrefix=oai_dc
#nepoviné 
#oaiAdapter.oai.setSpec=collection:mollMaps

###################
#    CZIDLO API   #
###################
oaiAdapter.resolver.apiUrl=resolver.nkp.cz/api
oaiAdapter.resolver.login=martin
oaiAdapter.resolver.password=*****
oaiAdapter.resolver.registrarCode=duha

##########################
#  XSL TRANSFORMATIONS   #
##########################
oaiAdapter.digDocRegistrationXsl=/home/martin/NetBeansProjects/oaiAdapter/src/main/resources/cz/nkp/urnnbn/oaiadapter/stylesheets/dc_duha_import.xsl
oaiAdapter.digInstImportXsl=/home/martin/NetBeansProjects/oaiAdapter/src/main/resources/cz/nkp/urnnbn/oaiadapter/stylesheets/dc_duha_digital_instance.xsl

#########################################
#  XSD FOR VALIDATING CZIDLO API INPUTS #
#########################################
oaiAdapter.digDocRegistrationXsdUrl=http://resolver.nkp.cz/api/v3/digDocRegistration.xsd
oaiAdapter.digInstImportXsdUrl=http://resolver.nkp.cz/api/v3/digInstImport.xsd

###################
#   REPORT FILE   #
###################
oaiAdapter.reportFile=/home/martin/tmp/oaiAdapter/report.txt

```
