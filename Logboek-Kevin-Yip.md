# Eigen ontwikkeling

## Orienteren & Begrijpen
Ik heb aan deze competentie kunnen werken en verder ontwikkelen door zelfstandig technische analyses uitvoeren. Ik heb gekeken naar welke licenties wij als team kunnen gebruiken voor het project en goed vergeleken met andere mogelijkheden. Voor de API was ik zeer diep ingegaan met wat wij kunnen gebruiken. Hier had ik verschillende API's gevonden en ook echt geexperimenteerd welke daadwerkelijk werkten. Het was een proces van "trial & error" maar ik ben blij dat ik het zelfstandig kon uitvoeren, al was het een heel belangrijk en groot onderdeel sinds het bepalend is wat wij kunnen maken ermee. Bij het ontwerp keek ik ook kritisch naar wat gebruikers van onze applicatie kunnen verwachten, dit en ook vergelijken met andere (mogelijke) concurrenties die bijna dezelfde service bieden. Hier had ik de Job Stories uitgewerkt en het vertaald in concrete User requirements gerangschikt op prioriteit (MSCW).

## Verbeelden & Conceptualiseren
Met deze competentie had ik met meer plezier mezelf in ontwikkeld. Ik was vooral meer bezig met doen dan denken. Ik werkte gezamenlijk met de team aan de opzet/opmaak/layout van de homepage en stijlblad. Zo heb ik bijvoorbeeld samen met Eliza een Moodboard gemaakt om wat inspiraties te zoeken die de look en feel reflecteert van onze applicatie.

<img width="882" height="auto" alt="image" src="https://github.com/user-attachments/assets/1891765a-74fa-495d-852c-aa2dfceb635d" />

Ik wilde voor dit project een ontwerp hebben die niet zo zeer snel overeenkomt met andere concurrenties maar iets wat net anders is, dit heb ik toegepast bij het meebedenken van mogelijke kleur combinaties. Bij het ontwerp van de homepage paste ik creatieve design principes toe doormiddel van het gebruik van moderne layout stijlen en elementen die ik vaker voorbij zag komen op soortgelijke websites zoals de assymetrische window stijl voor populaire films:

<img width="1240" height="auto" alt="image" src="https://github.com/user-attachments/assets/c56f11e3-4191-4941-af79-3ecf5a904db8" />

Ook keek ik meer naar de marketing kant van onze applicatie zodat het met meer detail en een "echte" gevoel tot leven kan worden gebracht zoals de social proof en gebruikers reviews. Ik zorgde voor details die meestal over het hoofd wordt gezien maar wel vaak een ontwerp "maakt" of "breekt".

## Prototype en Uitwerken
Voordat wij aan de slag gingen aan het project, hield ik mij vooral zelfstandig bezig met de basis aanleggen voor iedereen. Ik deed dit door het uitwerken van alle mogelijke routes die wij als team kunnen gebruiken (teamverband of individueel) en het maken van de partial templates die iedereen in zijn feature nodig hebben zoals de head, header en footer. Verder deed ik mijn best om correct te werken volgens onze github standaarden en afspraken zoals alle veranderingen/aanpassingen onmiddelijk pushen naar mijn eigen branch voordat de dag eindigd, andere teamleden (zonodig) herinneren om het te doen, en ervoor zorgen dat mijn code altijd netjes en goed genest zijn.

## Evalueren


# Bijdrage aan het project

## Technische Analyse (License)
Voor de License keek ik welke wij kunnen gebruiken voor ons project en wat ook relevant is. Non-software licensies sluit ik meteen buiten.

<img width="2840" height="auto" alt="image" src="https://github.com/user-attachments/assets/2b3b7a10-b5d4-4b9a-95b4-e5f9a3e313a1" />
<img width="2842" height="auto" alt="image" src="https://github.com/user-attachments/assets/5fc7c4a1-6900-4118-af33-3a7f0f368d35" />
<img width="2839" height="auto" alt="image" src="https://github.com/user-attachments/assets/315e475d-af37-4f56-8790-0f4382ca65fa" />

Ons project staat openbaar maar natuurlijk willen we ook ervoor zorgen dat ons werk niet 1 op 1 wordt overgenomen. De proprietary licensie komt eigenlijk het meest overeen met onze richtlijnen, het is een project waar alleen wij en de docenten bij kunnen. Dus het delen hiervan is gelimiteerd. Aan de andere kant is de MIT licensie de meest gebruikte licensie voor studenten maar zoals het erbij staat, het is voor "widespread" use. Voor de andere licensies:

* Apache 2.0 wordt alleen gebruikt voor grootschalige projecten, wat wij dus niet gebruiken
* GPL kunnen we niet gebruiken sinds we plagiaat willen voorkomen met ons project
* LGPL gaan we niet gebruiken sinds we met meer dan libraries werken
* BSD is meer voor academische projecten die licht zijn, maar sinds we met een API werken kan het zijn dat het niet zo licht is dan verwacht
* Mozilla Public License gaan we niet egbruiken sinds Chrome de beste browser is en iedereen gebruikt chrome
* Unlicense gebruiken we niet sinds we geen copyright hebben

Maar sinds Github niet de Proprietary licensie heeft heb ik besloten de MIT licensie te gaan kiezen. Op lange termijn is het natuurlijk niet zo gebruikelijk maar voor dit project zal het niet veel uitmaken.


## Technische Analyse (API)
Voor de API moest ik eerst kijken welke API het meest geschikt is. Eerst moet ik vaststellen wat we nodig hebben voor onze matchingwebsite:

* Filmtitels
* Serietitels
* Afbeeldingen
* Beschrijving
* Jaartal
* Duur van de film
* Rating
* Metascore
* Populariteit

IMDB heeft zelf geen gratis API die gebruikt kan worden mits alleen voor downloads. Wel zijn er andere API's die erg op IMDB lijkt, hier is een lijstje aan API's die het meest gebruikt worden:

* OMDB API
* IMDB API via Apify
* IMDbOT 
* TMDDB API

OMD API is de beste gratis IMD gebaseerde API die gebruikt wordt. Het gebruikt gratis API keys, gebruikt IMDB ID's, en is heel populair voor film applicaties. het heeft een gratis tier die je kunt gebruiken en het kan 1000 requests max per dag handelen. voor dit project zal dit meer dan genoeg zijn. Het heeft wel een API key nodig die je kunt aanvragen met een formulier.

<img width="2841" height="auto" alt="image" src="https://github.com/user-attachments/assets/c473447c-143c-4d9b-91ee-08f0e00e9e41" />


Met IMDN API via Apify kan je bij de IMDB terecht doormiddel van een API service, je krijgt dan wel alleen maandelijkse kosten van $5 aan credits.

<img width="2868" height="auto" alt="image" src="https://github.com/user-attachments/assets/ccdee932-db8b-4f94-b621-af307b2ad88e" />

IMDbOT is een lichte onofficiele API die compleet gratis en simpel is en keert informatie terug in de vorm van JSON.

<img width="2847" height="auto" alt="image" src="https://github.com/user-attachments/assets/5fec7927-a469-4620-b9d8-a1ea27074962" />

TMDB API is een alternatief die niet hetzelfde is als IMDB maar soms wel beter is als het alleen om film/serie data gaat.

<img width="2864" height="auto" alt="image" src="https://github.com/user-attachments/assets/2c019658-6824-4c54-8163-6f9673bef1c3" />

Sinds wij alleen maar ongeveer 4 weken hebben om onze applicatie te bouwen is het voor ons van belang om dit zo simpel mogelijk te houden. De keuze voor de API is tussen 2 van de lijst: OMDb API en IMDbOT. Het grote verschil is dat we een free plan moeten gebruiken voor de OMDb API maar het is wel de meest gebruikte API voor zulke projecten. Maar dit zou niet zo'n grote taak zijn.

Om de API te gebruiken heb ik een gratis key nodig, die vraag ik aan met behulp van een formulier. Als het wordt goedgekeurd zal ik een key terugkrijgen.

<img width="2837" height="auto" alt="image" src="https://github.com/user-attachments/assets/296bff8e-0b09-4b98-96f5-4d60348c9945" />

<img width="2846" height="auto" alt="image" src="https://github.com/user-attachments/assets/8280aa34-1a7e-4f4f-a617-cd5aa921d9bd" />

<img width="2845" height="auto" alt="image" src="https://github.com/user-attachments/assets/6ad98fde-c7bd-479a-bc1f-8bf936a5c7dd" />

<img width="2874" height="auto" alt="image" src="https://github.com/user-attachments/assets/97856976-f326-48dc-bf4a-d117f404a256" />

Zo te zien werkt de API key activatie niet, ik heb het ook al geprobeert met een andere emailadres. 

<img width="2867" height="auto" alt="image" src="https://github.com/user-attachments/assets/58cf6a03-8a98-41d6-a9b2-c750f8dd9d96" />

En met de IMDbOT API heb je geen key nodig en kan je gewoon de API link gebruiken, maar dat werkt dus ook niet.

Mijn laatste hoop voor nu is de TMDB API, ik maak een account op de website aan en vraag een key aan.

<img width="2879" height="auto" alt="image" src="https://github.com/user-attachments/assets/ba478bee-4127-49cb-91a1-ded5dd2b5b45" />

<img width="2865" height="auto" alt="image" src="https://github.com/user-attachments/assets/269c540f-900a-41a6-88cb-e3bb22cf074f" />

<img width="2868" height="auto" alt="image" src="https://github.com/user-attachments/assets/702dd5b3-9950-4cac-a6ac-f8fd015872e1" />

<img width="2878" height="auto" alt="image" src="https://github.com/user-attachments/assets/1a7bda6b-18cf-4eec-84b7-b7a108cd6741" />

<img width="2877" height="auto" alt="image" src="https://github.com/user-attachments/assets/533aca36-84f0-4661-b899-a35ba213b1e3" />

<img width="2871" height="auto" alt="image" src="https://github.com/user-attachments/assets/51a20828-4386-4231-87ac-bd04a56af43e" />

Deze API werkt gelukkig en er is niks mis met het activeren van de API Key. Na het aanpassen van de .env bestand met de huidige API key, heb ik in de browser gecheckt of het wel werkt.

<img width="2878" height="auto" alt="image" src="https://github.com/user-attachments/assets/24f6ef3a-7717-4a68-9f37-4c9fa90e6310" />

<img width="2876" height="auto" alt="image" src="https://github.com/user-attachments/assets/bf9bf7d6-ef90-4f4c-82de-5acf72897d38" />

Het werkt? Alleen moet ik met de endpoints experimenteren om te kijken wat ik kan opvragen.

<img width="1793" height="auto" alt="image" src="https://github.com/user-attachments/assets/e64c39f6-f840-46db-ac37-9055ac31198f" />

Ik heb de key in de .env bestaand opgeslagen in een variabel. Die ga ik dan weer met de URL samenzetten. De base urkl (begin van de url) ga ik ook in een variabel opslaan en gebruiken.

Met behulp van de async function heb ik een fetchData functie aangemaakt en een error message gemaakt mocht het fetchen niet werken. Onderaan heb ik mogelijke endpoints geschreven die achter de link geplakt kan worden. Ten slotte console.log ik de url van de API om te checeken of het werkt.

<img width="1848" height="auto" alt="image" src="https://github.com/user-attachments/assets/8e29e89a-af7f-4243-8979-75bbecd8ef27" />

Na de console.log zie ik een hele lijst aan populaire movies met daarin alle data die meeegegeven wordt bij elke film. De API werkt!

<img width="1924" height="auto" alt="image" src="https://github.com/user-attachments/assets/2dec1c9b-b48d-4c19-b6dc-43ee0970a66e" />

## Coding standards, Linters
Na het configureren van de eslint bestand zie ik dat er een heleboel dingen missen zoals de "rules".

<img width="1506" height="auto" alt="image" src="https://github.com/user-attachments/assets/e648bde5-9039-4877-9341-213a4ef45eef" />

Ik wil het bestand weer herconfigureren dus ik bekijk een filmpje hoe ik het kan doen.

<img width="2001" height="auto" alt="image" src="https://github.com/user-attachments/assets/0b25f7be-5edb-457a-abd3-e40554dd791b" />

Ik herinstalleer eslint en begin weer met het configureren. 

<img width="1826" height="auto" alt="image" src="https://github.com/user-attachments/assets/ce28d5b7-054b-4b30-9dcc-85ff02b9def2" />

Sinds we eigenlijk met javascript werken ga ik de optie "Javascript" kiezen.

<img width="1852" height="auto" alt="image" src="https://github.com/user-attachments/assets/8074ad0e-5997-4865-bfca-43dfe36dee35" />

En om eventuele problemen op te kunnen sporen kies ik voor de tweede optie, zo maak ik volledig gebruik van eslint.

<img width="1852" height="auto" alt="image" src="https://github.com/user-attachments/assets/5de9e7b2-23c4-4b41-9741-f263e5992737" />

Sinds wij modules gebruiken die wij continu "requiren" ga ik voor "CommonJS" kiezen.

<img width="1844" height="auto" alt="image" src="https://github.com/user-attachments/assets/c811f12a-7025-46d8-8088-048e8512e099" />

Wij gebruiken node dus geen van deze opties.

<img width="1836" height="auto" alt="image" src="https://github.com/user-attachments/assets/2a65295e-f263-461b-8f9c-de80ba151a5c" />

En we gebruiken natuurlijk geen typescript.

<img width="1838" height="auto" alt="image" src="https://github.com/user-attachments/assets/8b3cc6cc-efd2-4b5b-b9a8-62e9c86d7616" />

De code die wij gaan runnen ziet er in de eerste instantie uit als in de browser sinds wij altijd in de browser "localhost://3000" typen maar eigenlijk runt het via onze node server. Ik kies dus "node". 

<img width="1845" height="auto" alt="image" src="https://github.com/user-attachments/assets/c04ae7ce-ff60-4ffa-a530-300e3770551c" />

Ik installeer nu alle eslint en globals.

<img width="1860" height="auto" alt="image" src="https://github.com/user-attachments/assets/111225b4-7ff2-4495-b488-a856fd1473ca" />

De package manager die wij gebruiken om alle benodigde modules te installeren is natuurlijk de "Node Package manager" of terwel NPM. 

<img width="1871" height="auto" alt="image" src="https://github.com/user-attachments/assets/eab4389b-660d-4f01-beff-87840fd5d33c" />

Het begint nu alles te installeren.

<img width="2164" height="auto" alt="image" src="https://github.com/user-attachments/assets/77a35c6d-e2f5-4a13-a533-26e5c1b4580a" />

Zo te zien zijn er een heleboel vulnerabilities. Als ik npm audit fix force ga runnen, kan het zijn dat er brekende updates wordt uitgevoerd op de dependencies die de applicatie kan breken. Met npm audit fix worden alleen non-breaking updates uitgevoerd om de code te fixen, alhoewel het zijn er maar een paar die gefixt wordt van de 40. Voor dit project zal het niet veel uitmaken, maar voor iets wat in productie en live gaat is het wel een groot probleem. Ik kies er nu voor om nmp audit fix te runnen.

<img width="1455" height="auto" alt="image" src="https://github.com/user-attachments/assets/6c2e4d95-1591-4143-b211-df6210c33789" />

In de package.json file zie ik dat de laatste versies van eslint en de globals daarvan zijn geinstalleerd.

<img width="1081" height="auto" alt="image" src="https://github.com/user-attachments/assets/ad1eda63-4c34-459a-a250-9c58cf10c800" />

In de scripts zet ik ook custom script erbij voor het linten genaamd "eslint".

<img width="674" height="auto" alt="image" src="https://github.com/user-attachments/assets/f1f2db4a-9d17-4739-8630-1ea5333c900e" />

Ik voer als test de script uit door in de terminal npm run lint uit te voeren.

<img width="1337" height="auto" alt="image" src="https://github.com/user-attachments/assets/074a893b-7453-4a7f-8065-baceca0790d5" />

Zo te zien zijn er al ongeveer 12 errors in de code gevonden. Helaas zijn het errors die betrokken zijn met de feature(s) van Nathan. Ik kan dus dit niet zelf proberen op te lossen zonder dat ik zijn feature(s) kapot maak. 

<img width="1455" height="auto" alt="image" src="https://github.com/user-attachments/assets/2fde5eab-c95e-42c1-8eef-859b1f8db7bf" />

Maar natuurlijk dit zijn eigenlijk maar ongebruikte variabelen of ongedeclareerde variabelen dus geen echte errors. Eslint heeft de standaard configuratie om dit wel als error te zien dus dit gaan we wijzigen. Ik zoek op de documentatie naar de mogelijke rules die toegepast kan worden en ik zoek specifiek voor nu de "no-unused-vars" rule.

<img width="2813" height="auto" alt="image" src="https://github.com/user-attachments/assets/892b7594-5533-49c1-adc2-72fee6cfb974" />

Ik maak een nieuwe object genaamd "rules" aan en ik herconfigureer de "no-used-vars" regel. Volgens de documentatie zijn er 3 opties om een regel toe te passen: Off, warn of error. Maar het kan ook op een simpelere manier gedaan worden met 0:off, 1:warn en 2:error. Om verwarring te voorkomen en het duidelijk te kunnen weergeven kies ik ervoor om gewoon 'warn' te schrijven.

<img width="1495" height="auto" alt="image" src="https://github.com/user-attachments/assets/8df4b6ea-52ae-4a6f-a29f-8754c4d9bc12" />

Ik run nu weer de script om de code te linten en zo te zien zijn het nu warnings geworden in plaats van errors.

<img width="1641" height="auto" alt="image" src="https://github.com/user-attachments/assets/a67b8a0f-1061-446c-aa3d-16d6ee041b15" />

Natuurlijk hadden wij ook coding standards opgesteld met betrekking tot het gebruik van semi colons en quotes. Dit ga ik ook in de rules toepassen.

<img width="1512" height="auto" alt="image" src="https://github.com/user-attachments/assets/3eef4c30-93af-449d-be0d-ff90ba6e05ae" />

Hahahahaha, nou zo te zien hebben wij onze zogenaamde "regels" echt niet goed toegepast. Er zijn al meer dan 300 instanties gevonden waar de regels niet toegepast zijn. 

<img width="1542" height="auto" alt="image" src="https://github.com/user-attachments/assets/9fe34285-b71d-490f-87fe-141021c2a1c3" />

Ik fix alle warnings door npx eslint --fix te runnen. Het gebruik van npx is hetzelfde als ik npm run lint uitvoer sinds npx gebruikt wordt voor executables. Zo te zien zijn alle warnings nu "resolved" en blijven alleen de no-unused-vars over. Die moeten helaas allemaal handmatig gefixt worden.

<img width="1428" height="auto" alt="image" src="https://github.com/user-attachments/assets/32e98596-c963-4c85-89dd-dafe12c8c46e" />

## Afspraken samenwerking opgesteld
Voor de afspraken van de samenwerking had ik globale maar ook fundamentele afspraken opgesteld voor een goede en vlotte samenwerking zoals communicatie binnen de team, werkhouding en openheid.

## Opzet voor takenverdeling gemaakt
Sinds het maken van de stijlblad had ik al een algemene idee welke functionaliteiten of schermen naar voren komen. Dit heb ik voor nu allemaal op een rijtje gezet in een aparte wikipage "Takenverdeling". Per taak/component wordt het toegewezen aan een teamlid of zelfs meer indien nodig maar dat laat ik voor nu even leeg sinds we het nog met zijn allen moeten bespreken.

## Stijlblad
Voordat we aan de slag gingen vonden wij het belangrijk om een stijlblad te maken. Styling is natuurlijk voor dit project niet de prioriteit maar het zorgt wel voor een houvast en richting over hoe onze applicatie eruit gaat zien. Sinds we allemaal met branches werken en consistent willen blijven is het noodzakelijk om ons aan een vaste stijl te houden zoals kleurenpalette, typografie, iconen, knoppen, lettergroottes etc. Hiermee kunnen we ook variabelen opstellen zodat we later die kunnen aanroepen.

## Homepagina ontwerp
Samen met Eliza en Ronald hadden wij wat eerste iteraties gemaakt voor de homepagina met betrekking tot visuals, kleurgebruik, buttons, lettertype etc.

<img width="1256" height="auto" alt="image" src="https://github.com/user-attachments/assets/0bbe422e-31bc-413c-9fae-c4a5dda8ffb6" />

Na de laatste iteratie gingen Eliza en ik verder met het aanvullen van de Homepagina, dit wordt het fundament voor de rest van de applicatie m.b.t. de overall look en feel. Voor de aanvulling van de Homepagina had ik de secties voor uitgelichte/populaire films, social proof en Tripadvisor reviews ontworpen voor een moderne sfeer. Dit had ik in 1 iteratie gemaakt en vond verder zelf dat het best wel goed genoeg is om van daaruit verder te gaan.  

<img width="auto" height="1279" alt="image" src="https://github.com/user-attachments/assets/2c28b5af-3ab9-4e00-978a-c3cdbe4d64bd" />

## Coding standards
Ik heb voor de coding standards een korte lijst aan rules opgezet die we zullen volgen:

* semicolon: niet
* quotes: double
* ongebruikte variabelen: wel waarchuwen

## Routes
Voor alle features heb ik de mogelijke routes opgesteld (zie "Routes")

## Custom properties
Voor de styling is het meer gebruikelijk als we variabelen kunnen hergebruiken, dit heb ik in de root van de stylesheet bovenaan gedeclareerd:

<img width="1035" height="auto" alt="image" src="https://github.com/user-attachments/assets/9d0d3a11-3e61-41ed-8c0a-7f0d5777f1a9" />

## Templates
Om individueel goed van start te gaan heb ik ook de partial templates aangemaakt en gestijld die vervolgens in elke pagina mee gerendered wordt zoals de head, header en footer.

### Templates in de folder
<img width="585" height="auto" alt="image" src="https://github.com/user-attachments/assets/cbb34525-7d0b-48d7-aa8f-4a0d737845f6" />

### Navigatie

<img width="2879" height="auto" alt="image" src="https://github.com/user-attachments/assets/3acf0680-db0c-470e-a2f4-04a931b18b82" />

### Footer

<img width="2879" height="auto" alt="image" src="https://github.com/user-attachments/assets/168397b6-d303-4fba-aa94-00e24718a178" />

## Profielpagina
Als ontwerp voor de profielpagina had ik gedacht aan een simpele en overzichtelijke opmaak met grote cards van de films/series. Gebruikers moeten in 1 oogopslag alle films kunnen bekijken die hij/zij aan de recently watched en watchlist heeft toegevoegd. Ik heb het ontwerp in 1 iteratie gedaan sinds het niet veel iteraties vereist om een simpele pagina te ontwerpen. 

<img width="1512" height="auto" alt="Profielpagina" src="https://github.com/user-attachments/assets/8ccc4261-279d-4fde-a88b-e07375a8a933" />

Voor de Recently Watched sectie ga ik het in een carousel verwerken. De Recently watched sectie is een array in elke gebruiker, de array is gevuld met de ID van de film vanuit de API, en in de API staat de titel en afbeelding van de film/serie. Dit is ook hetzelfde als de Favorites sectie.

<img width="1695" height="auto" alt="image" src="https://github.com/user-attachments/assets/086cf733-a19f-4257-8f2e-e48521e50c22" />

Voor de Watchlist ga ik het iets anders aanpakken, doormiddel van de template ListJS. Deze sectie lijkt erg op de carousel alleen is het te weergeven in een lijst of rasterweergave met een zoek en sorteerfunctie. Hierin heb ik dan ook wat frontend verwerkt. De lijstweergave weergeeft de afbeelding, titel en beschrijving, en rasterweergave alleen de afbeelding en titel.

### Lijstweergave

<img width="1618" height="auto" alt="image" src="https://github.com/user-attachments/assets/8b55f954-d9aa-4776-b183-f831349a8f1c" />

### Rasterweergave

<img width="1726" height="auto" alt="image" src="https://github.com/user-attachments/assets/15757347-db4f-4d28-9e7f-76fec430efa4" />

## Session/Cookie
Voor de session feature was ik even in de documentatie gedoken, ook had ik wat youtube filmpjes bekeken hierover.
Na het inloggen heb ik ervoor gezorgd dat een sessie en een cookie wordt aangemaakt en krijgt de gebruiker een unieke cookie ID samen met zijn ID van de database. De cookie ID wordt opgehaald doormiddel van "req.session.userId" en dat wordt opgeslagen samen met de ID (met findOne) van de gebruiker. Voor nu heb ik de cookie object zo opgesteld, de secret-key is voor nu geen probleem, later moet ik wel een betere key gebruiken en het in de .env bestand verwerken. Voor de maxAge zet ik het op een uur (6000ms keer 60). Ik had hiervoor een extra attribuut toegevoegd genaamd: Secure: true, maar dit brak de applicatie sinds ik de applicatie in een lokale server (HTTP) draai en niet live (HTTPS). Met dank aan Sonja had ik dit probleem op kunnen sporen en oplossen. 

<img width="868" height="auto" alt="image" src="https://github.com/user-attachments/assets/235639bd-244b-4db5-8df8-b51d6a4cc1a0" />

<img width="2877" height="auto" alt="image" src="https://github.com/user-attachments/assets/66b10dd3-9974-41e3-952c-60d01fe8a347" />

Maar moet ik dan niet het via de cookie.httpOnly instellen? Dat kan met true, alleen is het volgens de documentatie niet zo slim i.v.m. veiligheids redenen. Bezoekers kunnen namelijk doormiddel van front-end javascript de cookie bekijkenmet "document.cookie".

<img width="1943" height="auto" alt="image" src="https://github.com/user-attachments/assets/6b596ee9-1812-46ef-88f7-5833fb0f5b8c" />

Na succesvol inloggen wordt ook alle data opgehaald van de gebruiker vanuit de database, dit kan ik eventueel met de template(s) meegeven zoals de (gebruikers)naam van de gebruiker:

<img width="648" height="auto" alt="image" src="https://github.com/user-attachments/assets/7b6de2e0-229e-4037-ad7f-0da0a96a271b" />

<img width="1326" height="auto" alt="image" src="https://github.com/user-attachments/assets/91c1b855-e5ff-4c5d-be85-f16433cf38c0" />

## Dynamische begroeting
Natuurlijk kunnen bezoekers op elk moment de website bezoeken, de begroeting daarvan kan niet aan 1 vaste tijdstip gebonden zijn. Met behulp van een simpele Javascript code heb ik ervoor gezorgd dat de begroeting dynamisch werkt en de gebruiker verwelkomd afhankelijk van welk tijdstip het op dat moment is. Dit doe ik in de frontend template:

### De HTML
<img width="1553" height="auto" alt="image" src="https://github.com/user-attachments/assets/a7667e58-a467-4b84-adcf-c5bdd46fdb80" />

### De view
<img width="2879" height="auto" alt="image" src="https://github.com/user-attachments/assets/5b5362a8-6d33-4217-91a5-21f883a780a7" />

### Om het iets meer netter aan te pakken heb ik de javascript functie in de server.js verplaatst

<img width="1755" height="auto" alt="image" src="https://github.com/user-attachments/assets/97fa13e6-4fa1-4fa0-a3ff-0719b7fde56e" />

## Uitlog functie
Voor het uitloggen ga ik de session.destroy functie gebruiken om de sessie te "vernietigen" en de cookie ID weghalen met clearCookie. Vervolgens wordt de gebruiker weer doorverwijst naar de homepagina.

### Profileheader Partial

<img width="1929" height="auto" alt="image" src="https://github.com/user-attachments/assets/e0120c1e-2f7d-4348-b8cb-a349fba5549f" />

### Uitlog functie

<img width="1679" height="auto" alt="image" src="https://github.com/user-attachments/assets/bad370f2-1a17-4aad-8022-6e23389ddde8" />

## Feedback 19-3-2026
Ik ben redelijk goed op weg, wellicht bij sommige teamonderdelen individuele onderdelen uitzoeken en uitwerken. Eigen ontwikkeling van de competenties wordt nog meer aangevuld, de eigen features meer documenteren, ben ik gelijk bij de hi-fi gekomen? Heb ik meerfdere iteraties gedaan? Bepaalde verichtte beroepstaken niet onderschatten zoals het toepassen van performance in de feature, schrijf het op!

## Verwijderen uit de lijst
Naast een lijst weergeven van films die recentelijk bekeken zijn wil ik het ook mogelijk maken voor de gebruiker om ze weer uit de lijst te verwijderen. Ik wrap the afbeeldingen in een div want ik ga een knop rechtsbovenin zetten die de gebruiker kan klikken om het te kunnen verwijderen. (Ik voeg ook handmatig wat films toe om de lijst wat groter te maken, zo hebben we wat om mee te werken)

<img width="1045" height="auto" alt="image" src="https://github.com/user-attachments/assets/cc55a002-3957-40b8-bf92-a29a313d41a5" />

<img width="1916" height="auto" alt="image" src="https://github.com/user-attachments/assets/3ecd2873-cf7b-40f2-b171-4acd4d7c59f5" />

Voor de styling heb ik het met de huisstijl kleur toegepast met een hover effect.

<img width="1047" height="auto" alt="image" src="https://github.com/user-attachments/assets/70248aee-e6d2-45c1-b70c-9a060ec82b0b" />

<img width="1915" height="auto" alt="image" src="https://github.com/user-attachments/assets/15403afa-ee91-46dd-98e8-9dde6964caf3" />

In de view zet ik in de script onderaan de frontend javascript, dit handelt de pop-up melding die tevoorschijn komt zodat de gebruiker nooit "per ongeluk" een film zomaar uit de lijst kan verwijderen. De buttons worden opgeslagen in een variabel en sinds het knoppen zijn die constant herhalen heb ik het in een foreach gedaan. De id van de film waarop de knop zich bevindt wordt daarop opgeslagen. Als je erop klikt komt er een melding, wanneer je ja klikt wordt een await fetch uitgevoerd van de recentlyWatched met de id van de film met de method DELETE. Dit wordt in de backend nog uitgevoerd. Als het is gelukt wordt het met frontend uit de lijst gehaald met een animatie maar pas echt gereflecteerd als de gebruiker de browser herlaadt. 

<img width="1026" height="auto" alt="image" src="https://github.com/user-attachments/assets/b25a6e32-e6ed-43d5-8ca2-33054489be1d" />

Met de app.delete sla ik weer de id van de gebruiker en de film op in variabelen. Met updateOne pak ik van de huidige gebruiker (id van de gebruiker) en "pull" ik de huidige film (movie id) van de recentlyWatched array. Om te checken of er documents zijn gewijigd is er een if statement toegevoegd om met frontend aan de gebruiker te laten weten dat er iets is verwijderd. Maar sinds ik met frontend javascript al het hebt geanimeerd is dit denk ik al gemaskeerd. 

<img width="1085" height="auto" alt="image" src="https://github.com/user-attachments/assets/146c36b2-1ccb-4d2d-9711-67b8fa615fb4" />

## Favorites & Recentelijk bekeken aangepast
Voorheen had ik het mogelijk gemaakt voor de gebruiker om films uit de recentelijk bekeken lijst te verwijderen, dat is eigenlijk niet logisch. Het is juist de bedoeling dat de gebruiker films uit de Favorieten kunt verwijderen en niet andersom. Dit heb ik aangepast door simpelweg de zelfde stuk code te gebruiken voor de favorieten en de verwijderknop weg te halen van de recentelijk bekeken lijst. 

### Favorieten lijst

<img width="2879" height="auto" alt="image" src="https://github.com/user-attachments/assets/1ee54924-00ec-4878-9fdc-61489c140088" />

### Watchlist
De Watchlist komt natuurlijk heel erg overeen met de favorietenlijst. Hier heb ik hetzelfde principe toegepast zodat de gebruiker ook hier een film uit de lijst kunt verwijderen.

#### Watchlist in lijstweergave

<img width="2878" height="auto" alt="image" src="https://github.com/user-attachments/assets/15e8df58-96a9-4096-b351-01fe870d2d2e" />

#### Watchlist in rasterweergave

<img width="2879" height="auto" alt="image" src="https://github.com/user-attachments/assets/3671d136-4f11-4156-9209-f1723bd69794" />

Ook is het natuurlijk zo dat de films uit de recentelijk bekeken lijst de laatste paar bekeken films alleen weergeeft en niet een lange lijst aan alle films die ooit bekeken zijn. Dit heb ik aangepast naar de laatste 6 films met slice en reverse volgorde.

### Recentelijk bekeken forEach in EJS

<img width="1809" height="auto" alt="image" src="https://github.com/user-attachments/assets/d448815e-d7d0-4cea-8110-0434d2a3368b" />

### Recentelijk bekeken lijst

<img width="2879" height="auto" alt="image" src="https://github.com/user-attachments/assets/e4ba9e53-0df3-4f7e-87a8-058ac7d21bca" />

## Browser inlaad animatie

Bij FED was ik naast intensief frontend coderen ook bezig geweest met vormgeving en details. Als toevoeging had ik keyframe animaties toegevoegd bij bepaalde elementen. Ik vind het laden van de pagina's en bepaalde elementen van onze applicatie nogal "saai" en "flauw", dus ik heb die snippets hergebruikt voor onze applicatie. Oog voor detail is een van mijn sterke punten, en ik wil dit goed inzetten zodat het product met hoge kwaliteit opgeleverd kan worden. Zelfs kleine toevoegingen kunnen namelijk een grote impact hebben op de presentatie van onze applicatie.

### Keyframes styling body

<img width="1798" height="auto" alt="image" src="https://github.com/user-attachments/assets/e2718560-0743-4daf-a315-52d8b56389af" />

### Keyframes styling info pictogrammen

<img width="1798" height="auto" alt="image" src="https://github.com/user-attachments/assets/04cb7ed0-5b8f-4dba-afd0-abe7c61f91e4" />

<img width="2879" height="auto" alt="image" src="https://github.com/user-attachments/assets/4b814596-d780-4793-a596-ec212b35d04d" />

