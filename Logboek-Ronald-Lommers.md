# Het Logboek van Ronald

## 02 - 03 - 2026
Vandaag zijn we verder gegaan met het vormgeven van de website, we hebben alle bijgedragen aan het vormgeven van de homepage van de website. We zullen namelijk de rest van onze eigen pagina's zelf gaan ontwerpen op basis van de style van de homepage. Daarnaast heb ik voor het eerst gewerkt met ListJS, iets wat verassend goed ging

## 03 - 03 - 2026
Vandaag hebben we de website gezamelijk meer vormgegeven, we hebben een algemene style uitgewerkt. Ook is het eerste deel van de taken verdeeld. Ik zal het inloggen registreren en de CRUD van de profiel pagina op mij nemen.

## 10 - 03 - 2026
Vandaag heb ik verder gewerkt aan de Front End van het registreer formulier, het was nog een behoorlijke uitdaging om alles op de grid goed te krijgen. Uiteindelijk is dit gelukt, volgende les zal ik verder werken aan het stylen van de elementen in het formulier.

<img width="auto" height="956" alt="Screenshot 2026-03-12 144421" src="https://github.com/user-attachments/assets/d10f87b8-59f7-4bec-ab5c-2b39b4ca94cc" />
<img width="auto" height="962" alt="Screenshot 2026-03-12 144448" src="https://github.com/user-attachments/assets/ba38a0b6-42d9-4ab4-9fbf-8e41e0967bc5" />
<img width="auto" height="939" alt="Screenshot 2026-03-12 144510" src="https://github.com/user-attachments/assets/0a92a514-9070-4ca5-9426-43cc811f5d21" />
<img width="auto" height="938" alt="Screenshot 2026-03-12 144546" src="https://github.com/user-attachments/assets/a335c0d2-5e68-47d2-94b3-d7e9ccc6b273" />

## 12 - 03 - 2026
Vandaag ben ik verder gegaan met de Front End van de registreer pagina, nadat ik deze afgemaakt had ben ik verder gegaan met de login pagina. Dit ging heel veel sneller omdat ik de code kon hergebruiken. 

<img width="auto" height="954" alt="Screenshot 2026-03-12 150022" src="https://github.com/user-attachments/assets/4522910e-00e8-4140-a1ef-902a10af3aa9" />
<img width="auto" height="1233" alt="Screenshot 2026-03-12 151229" src="https://github.com/user-attachments/assets/4985ef88-0a4b-464f-ae28-6e1130eb5172" />
<img width="auto" height="1013" alt="Screenshot 2026-03-12 151105" src="https://github.com/user-attachments/assets/c4adc0a8-d2d3-43c9-b778-02d39b2291ad" />
<img width="auto" height="972" alt="Screenshot 2026-03-12 151118" src="https://github.com/user-attachments/assets/cc8c788d-dcd0-4a11-9c78-38aa4c330563" />
<img width="auto" height="957" alt="Screenshot 2026-03-12 151129" src="https://github.com/user-attachments/assets/dee8a541-dca5-4fcb-9184-878632703100" />
<img width="auto" height="954" alt="Screenshot 2026-03-12 151139" src="https://github.com/user-attachments/assets/ee3fde24-cb3f-4684-89ce-6625b5a77675" />
<img width="auto" height="871" alt="Screenshot 2026-03-12 151151" src="https://github.com/user-attachments/assets/2297de27-3191-4759-8d85-39190cc2120e" />
<img width="auto" height="865" alt="Screenshot 2026-03-12 151203" src="https://github.com/user-attachments/assets/c5d406a5-c416-43ab-9afc-a764db82dfb6" />
<img width="auto" height="850" alt="Screenshot 2026-03-12 151212" src="https://github.com/user-attachments/assets/d3224527-034a-48e1-a260-812c690e728d" />
<img width="auto" height="1229" alt="Screenshot 2026-03-12 151222" src="https://github.com/user-attachments/assets/de96674e-2388-4c02-b655-921ce539bcde" />

## 16 - 03 - 2026
Vandaag begon met het debuggen van een probleem in de code, na een half uurtje onderzoek doen naar het probleem kwam ik erachter dat in de style.css er een } niet was afgesloten. Terrible i know. Daarna begon ik met het implementeren van de login en registratie. Dit ging bijzonder goed omdat ik de code kon hergebruiken die ik bij eerdere opdrachten al had geschreven. Hier hoefte ik alleen wat dingen bij toe te voegen zoals Watchlist en Recently watched.

<img width="auto" height="776" alt="Screenshot 2026-03-16 105124" src="https://github.com/user-attachments/assets/0bf8d70f-9251-4a41-a5e6-3968bb937f53" />

Bij de login kon ik ook hergebruiken en deze was daarom ik snel geimplementeerd. 

<img width="auto" height="747" alt="Screenshot 2026-03-16 105614" src="https://github.com/user-attachments/assets/d51ccb69-cfce-4ec9-9fa2-f023f8292b79" />

Uiteindelijk heb ik aan het login en registreren veiliger gemaakt door de inputs van de users te 'sanitizen', de wachtwoorden te versleutelen met bcrypt (dit had ik al gedaan maar wilde ik toch nog benoemen), en heb ik een lijst gemaakt met gelidige email providers zoals Proton en Gmail. Dit zodat gebruikers geen onzin emails kunnen gebruiken zoals hallo@hoimail.com.




# Mijn bijdrage

## Mijn onderdelen

### Registreren
Het registreren opzich was niet een heel inspannende taak voor mij, dit had ik immers in de eerste week al gedaan en het was mij gelukt om een registratie te maken met Bycrypt. Ik wilde dit wel zo veilig mogenlijk maken en had in de les van Meneer Ivo gehoord dat het mogelijk was om de gegevens die worden ingevoerd bij het registreren te 'Sanitizen' zodat er geen schadelijk code kan worden ingevoerd. Na het doen van een technische analyse kwam ik erachter dat ik dit kon doen door middel van de XSS package, na deze te hebben geimplementeerd en de sanitizeTextImput te hebben gekregen van Codex paste ik het registreren aan door de input te door de sanitize functie te halen en daarna op te slaan in een variabelen en die uiteindelijk te gebruiken. Na dit gedaan te hebben zat mij nog een ding niet lekker, iets wat ik graag wel opgelost wilde hebben. Gebruikers konden namelijk met alle soorten emails registreren, bijvoorbeeld Ronald@hallomail.nl, of zelfs Ronald@Lommers.com. Ik wilde mij graag uitdagen en wilde dit probleem oplossen. Ik dacht in de eerste dit te kunnen doen met Validator.js maar ik kwam er snel genoeg achter dat deze voor

### Login

### Profiel aanpassen / verwijderen

## Andere taken

### Gezamelijk stijlblad maken
Naast mijn onderdelen heb ik gezamelijk met mijn teamgenoten gewerkt aan het stijlblad om zo de applicatie een consistente styling te geven. Iets wat ik interessant vond was dat een ontwerp keuze die het beste achterliggende verhaal heeft niet altijd de beste keuze is. Voor de kleuren van de kloppen zat ik namelijk te denken aan bioscoop stoel rood, omdat onze applicatie Cinematch heet. Toch zijn we uiteindelijk gegaan voor orange van de flam van een lucifer stokje (match in het engels)

### Github management
Ik heb de taak op mij mogen nemen van het managen van de github repository en het uitvoeren van pull requests van de individuele branches naar de main branch en visa versa. Dit is voor mij een enorm waardevolle vaardigheid. Ik heb al eens eerder in een team gewerkt in Github, dit deden we toen allemaal in de main branch met alle moeilijkheden van dien. Dankzei het uitvoeren van de pull requests ben ik ook comfortabeler met het oplossen van merge conflicten, ik dacht altijd dat dit hele applicaties kon breken, iets wat na het een paar keer gedaan te hebben enorm meevalt.


# Eigen ontwikkeling

## Orienteren & Begrijpen

### Technische analyse XSS attacks
Ik heb een technische analyse / onderzoek gedaan naar XSS of Cross-site scripting aanvallen, dit zijn mijn bevindingen: 
Cross site scripting is een aanval waarin de aanvaller zijn eigen code op de webserver van het slachtoffer laat draaien alsof het eigen code is. Dit is een enorm risico, want zo is het voor de aanvaller mogelijk om te doen wat een developer van een server ook kan doen, met alle gevolgen van dien. Voorbeelding zijn Cross site scripting zijn code injecties in de browers of code injecties in de server. 
Waarom is dit gevaarlijk?
Zoals eerder gezegd kan een website dat geen goedde beveiliging 

## Verbeelden & Conceptualiseren

## Prototype en Uitwerken

## Evalueren