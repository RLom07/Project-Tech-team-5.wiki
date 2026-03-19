# Eigen ontwikkeling

## Orienteren & Begrijpen
Ik heb aan deze competentie kunnen werken en verder ontwikkelen door zelfstandig technische analyses uitvoeren. Ik heb gekeken naar welke licenties wij als team kunnen gebruiken voor het project en goed vergeleken met andere mogelijkheden. Voor de API was ik zeer diep ingegaan met wat wij kunnen gebruiken. Hier had ik verschillende API's gevonden en ook echt geexperimenteerd welke daadwerkelijk werkten. Het was een proces van "trial & error" maar ik ben blij dat ik het zelfstandig kon uitvoeren, al was het een heel belangrijk en groot onderdeel sinds het bepalend is wat wij kunnen maken ermee. Bij het ontwerp keek ik ook kritisch naar wat gebruikers van onze applicatie kunnen verwachten, dit en ook vergelijken met andere (mogelijke) concurrenties die bijna dezelfde service bieden. Hier had ik de Job Stories uitgewerkt en het e vrtaald in concrete User requirements gerangschikt op prioriteit (MSCW).

## Verbeelden & Conceptualiseren
Met deze competentie had ik met meer plezier mezelf in ontwikkeld. Ik was vooral meer bezig met doen dan denken. Ik werkte gezamenlijk met de team aan de opzet/opmaak/layout van de homepage en stijlblad. Ik wilde voor dit project een ontwerp hebben die niet zo zeer snel overeenkomt met andere concurrenties maar iets wat net anders is, dit heb ik toegepast bij het meebedenken van mogelijke kleur combinaties. Bij het ontwerp van de homepage paste ik creatieve design principes toe doormiddel van het gebruik van moderne layout stijlen en elementen die ik vaker voorbij zag komen op soortgelijke websites zoals de assymetrische window stijl voor populaire films:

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


## Afspraken samenwerking opgesteld
Voor de afspraken van de samenwerking had ik globale maar ook fundamentele afspraken opgesteld voor een goede en vlotte samenwerking zoals communicatie binnen de team, werkhouding en openheid.

## Opzet voor takenverdeling gemaakt
Sinds het maken van de stijlblad had ik al een algemene idee welke functionaliteiten of schermen naar voren komen. Dit heb ik voor nu allemaal op een rijtje gezet in een aparte wikipage "Takenverdeling". Per taak/component wordt het toegewezen aan een teamlid of zelfs meer indien nodig maar dat laat ik voor nu even leeg sinds we het nog met zijn allen moeten bespreken.

## Stijlblad
Voordat we aan de slag gingen vonden wij het belangrijk om een stijlblad te maken. Styling is natuurlijk voor dit project niet de prioriteit maar het zorgt wel voor een houvast en richting over hoe onze applicatie eruit gaat zien. Sinds we allemaal met branches werken en consistent willen blijven is het noodzakelijk om ons aan een vaste stijl te houden zoals kleurenpalette, typografie, iconen, knoppen, lettergroottes etc. Hiermee kunnen we ook variabelen opstellen zodat we later die kunnen aanroepen.

## Homepagina ontwerp
Voor de ontwerp van de homepagina had ik geholpen met het ontwerpen van de secties voor uitgelichte/populaire films, social proof en Tripadvisor reviews.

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
Als ontwerp voor de profielpagina had ik gedacht aan een simpele en overzichtelijke opmaak met grote cards van de films/series. Gebruikers moeten in 1 oogopslag alle films kunnen bekijken die hij/zij aan de recently watched en watchlist heeft toegevoegd. Voor de Recently Watched sectie ga ik het in een carousel verwerken. De Recently watched sectie is een array in elke gebruiker, de array is gevuld met de ID van de film vanuit de API, en in de API staat de titel en afbeelding van de film/serie.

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

