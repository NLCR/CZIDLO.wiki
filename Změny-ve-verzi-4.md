# Přehled změn ve verzi 4 #

## Automatizace procesu sestavení aplikace a testů s použitím standardních nástrojů pro Javu (maven) včetně webového frontendu v GWT a jeho dokumentace ##

Tato změna znamená zlepšení procesu sestavení a instalace aplikace pro programátory. Zahrnuje:

 * vytvoření top-level pom.xml pro celý projekt pro sestavení všech subprojektů (persistence, správa procesů, webová aplikace)
 * webová aplikace se sestavuje procesem maven stejně jako ostatní subprojekty včetně podpory pro nástroj GWT - příkaz mvn gwt:run
 * do webové aplikace přidány závislosti na knihovnách do pom.xml

TODO: zbytek
