# Analyseren

Mijn taak voor sprint 20 bij team vervoerregio bestaat uit het automatiseren van de toegankelijkheidscheck in de website van vervoerregio. Dit betekent dat een gebruiker een website moet kunnen toevoegen en dan met een knop automatisch ingevuld krijgen aan welke WCAG regels ze voldoen en welke niet. Om mee te beginnen heb ik van Joost een repo gekregen waar hij zelf al had rondgespeeld met de IBM accessibility checker. Ik heb de waarschuwing gekregen dat er niet veel documentatie bestond voor deze accessibility checker dus ik begon met het lezen van wat er wel was.

[NPM pagina van IBM accessibility checker](https://www.npmjs.com/package/accessibility-checker)  
[Github van IBM accessibility checker](https://github.com/IBMa/equal-access#readme)  

Buiten de npm en github paginas was er eigenlijk geen documentatie te vinden. De npm pagina heeft een redelijk uitgebreide uitleg over installatie, opzet en gebruik. Wel bleek uit de documentatie dat deze tool eigenlijk op een testing framework hoort te draaien.  
  
![image](https://github.com/MokhtarAkle/vervoerregio-amsterdam/assets/45001009/6a79ddb5-fbc2-41ac-9cca-de053ef48cdc)
  
De repo van Joost bestond uit een Express app dus het leek ook anders te kunnen. Ik heb er toen voor besloten om de logica verder uit te werken in de los gekoppelde repo. Helaas bleek uiteindelijk dat de integratie in het vervoerregio project niet mogelijk zou zijn vanwege de structuur van de npm module. De module maakt namelijk gebruik van code die gebruik maakt van .process.argv, een node proces dat niet beschikbaar is als je dit in een svelte applicatie probeert te draaien. Om dit op te lossen ben ik langs gegaan bij verschillende docenten waar ik het advies heb gekregen om een alternatief te zoeken samen met 2 suggesties. De suggesties bestonden uit de Axe devtools en lighthouse. Om te beginnen heb ik allebei opgezocht en geanalyseerd. De axe hoofdpagina geeft meteen een meer corporate gevoel af met een betaalde service als hoofdproduct.

_[Axe devtools landing page](https://www.deque.com/axe/)_  
![image](https://github.com/MokhtarAkle/vervoerregio-amsterdam/assets/45001009/755bdc54-f232-4589-84fb-6726cc6d3556)

De lighthouse documentatie bevindt zich daarentegen op de npm pagina en in een github repo zoals de IBM accessibility checker. Na beide door te lezen koos ik ervoor om een account aan te maken bij axe en begon ik met het opstellen van de checker. Ik koos hiervoor omdat axe er meer volledig en ondersteund uit zag met meer documentatie en hulp te vinden. Na de initiele stappen te nemen kwam ik er helaas achter dat de axe auditor, de applicatie waarmee je handmatig sites kan testen, een betaalde applicatie is. Er was een mogelijkheid voor een gratis demo maar aangezien één van de voorwaarde voor de checker is dat deze gratis moest zijn, kwam de axe implementatie hier tot een einde.

_Axe opties en verwarring_  
![image](https://github.com/MokhtarAkle/vervoerregio-amsterdam/assets/45001009/8a4db502-8272-4998-bc33-17b67bca5a42)

Dit betekende dat de lighthouse node module als enige optie over bleef. Gelukkig liet de documentatie zien dat de module bruikbaar zou moeten zijn in een svelte project. De documentatie bestaat uit een npm pagina, een github pagina, verschillende voorbeelden en een uitleg over de lightouse architectuur. Dit was een stuk meer dan de originele IBM checker maar een stuk minder dan de axe tool beschikbaar had. Gebaseerd op de informatie uit de github readme ben ik toen begonnen met de applicatie uitbouwen.

[Lighthouse npm pagina](https://www.npmjs.com/package/lighthouse)  
[Lighthouse github readme](https://github.com/GoogleChrome/lighthouse/blob/HEAD/docs/readme.md#using-programmatically)  

_Uitleg lighthouse structuur_   
![image](https://github.com/MokhtarAkle/vervoerregio-amsterdam/assets/45001009/ba47a0c4-d43d-446b-853d-23b4fe3731c8)

# Ontwerpen

# Bouwen

# Integreren

# Testen

