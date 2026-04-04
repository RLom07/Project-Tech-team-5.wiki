# Het Logboek van Ronald

## 02 - 03 - 2026
Vandaag zijn we verder gegaan met het vormgeven van de website, we hebben alle bijgedragen aan het vormgeven van de homepage van de website. We zullen namelijk de rest van onze eigen pagina's zelf gaan ontwerpen op basis van de style van de homepage. Daarnaast heb ik voor het eerst gewerkt met ListJS, iets wat verassend goed ging

## 03 - 03 - 2026
Vandaag hebben we de website gezamelijk meer vormgegeven, we hebben een algemene style uitgewerkt. Ook is het eerste deel van de taken verdeeld. Ik zal het inloggen registreren en de CRUD van de profiel pagina op mij nemen.

## 10 - 03 - 2026
Vandaag heb ik verder gewerkt aan de Front End van het registreer formulier, het was nog een behoorlijke uitdaging om alles op de grid goed te krijgen. Uiteindelijk is dit gelukt, volgende les zal ik verder werken aan het stylen van de elementen in het formulier.

<img width="auto" height="auto" alt="Screenshot 2026-03-12 144421" src="https://github.com/user-attachments/assets/d10f87b8-59f7-4bec-ab5c-2b39b4ca94cc" />
<img width="auto" height="auto" alt="Screenshot 2026-03-12 144448" src="https://github.com/user-attachments/assets/ba38a0b6-42d9-4ab4-9fbf-8e41e0967bc5" />
<img width="auto" height="auto" alt="Screenshot 2026-03-12 144510" src="https://github.com/user-attachments/assets/0a92a514-9070-4ca5-9426-43cc811f5d21" />
<img width="auto" height="auto" alt="Screenshot 2026-03-12 144546" src="https://github.com/user-attachments/assets/a335c0d2-5e68-47d2-94b3-d7e9ccc6b273" />

## 12 - 03 - 2026
Vandaag ben ik verder gegaan met de Front End van de registreer pagina, nadat ik deze afgemaakt had ben ik verder gegaan met de login pagina. Dit ging heel veel sneller omdat ik de code kon hergebruiken. 

<img width="auto" height="auto" alt="Screenshot 2026-03-12 150022" src="https://github.com/user-attachments/assets/4522910e-00e8-4140-a1ef-902a10af3aa9" />
<img width="auto" height="auto" alt="Screenshot 2026-03-12 151229" src="https://github.com/user-attachments/assets/4985ef88-0a4b-464f-ae28-6e1130eb5172" />
<img width="auto" height="auto" alt="Screenshot 2026-03-12 151105" src="https://github.com/user-attachments/assets/c4adc0a8-d2d3-43c9-b778-02d39b2291ad" />
<img width="auto" height="auto" alt="Screenshot 2026-03-12 151118" src="https://github.com/user-attachments/assets/cc8c788d-dcd0-4a11-9c78-38aa4c330563" />
<img width="auto" height="auto" alt="Screenshot 2026-03-12 151129" src="https://github.com/user-attachments/assets/dee8a541-dca5-4fcb-9184-878632703100" />
<img width="auto" height="auto" alt="Screenshot 2026-03-12 151139" src="https://github.com/user-attachments/assets/ee3fde24-cb3f-4684-89ce-6625b5a77675" />
<img width="auto" height="auto" alt="Screenshot 2026-03-12 151151" src="https://github.com/user-attachments/assets/2297de27-3191-4759-8d85-39190cc2120e" />
<img width="auto" height="auto" alt="Screenshot 2026-03-12 151203" src="https://github.com/user-attachments/assets/c5d406a5-c416-43ab-9afc-a764db82dfb6" />
<img width="auto" height="auto" alt="Screenshot 2026-03-12 151212" src="https://github.com/user-attachments/assets/d3224527-034a-48e1-a260-812c690e728d" />
<img width="auto" height="auto" alt="Screenshot 2026-03-12 151222" src="https://github.com/user-attachments/assets/de96674e-2388-4c02-b655-921ce539bcde" />

## 16 - 03 - 2026
Vandaag begon met het debuggen van een probleem in de code, na een half uurtje onderzoek doen naar het probleem kwam ik erachter dat in de style.css er een } niet was afgesloten. Terrible i know. Daarna begon ik met het implementeren van de login en registratie. Dit ging bijzonder goed omdat ik de code kon hergebruiken die ik bij eerdere opdrachten al had geschreven. Hier hoefte ik alleen wat dingen bij toe te voegen zoals Watchlist en Recently watched.

<img width="auto" height="auto" alt="Screenshot 2026-03-16 105124" src="https://github.com/user-attachments/assets/0bf8d70f-9251-4a41-a5e6-3968bb937f53" />

Bij de login kon ik ook hergebruiken en deze was daarom ik snel geimplementeerd. 

<img width="auto" height="auto" alt="Screenshot 2026-03-16 105614" src="https://github.com/user-attachments/assets/d51ccb69-cfce-4ec9-9fa2-f023f8292b79" />

Uiteindelijk heb ik aan het login en registreren veiliger gemaakt door de inputs van de users te 'sanitizen', de wachtwoorden te versleutelen met bcrypt (dit had ik al gedaan maar wilde ik toch nog benoemen), en heb ik een lijst gemaakt met gelidige email providers zoals Proton en Gmail. Dit zodat gebruikers geen onzin emails kunnen gebruiken zoals hallo@hoimail.com.




# Mijn bijdrage

## Mijn onderdelen

### Registreren
Tijdens het project is een van de functies die ik op mij nam de registreren functie. Deze functie spreekt redelijk voor zich, hier kan de gebruiker een account aanmaken doormiddel van hun naam, achternaam, email en wachtwoord in te voeren. Vervolgens word dit opgeslagen in de database. Hier heb ik ook gefocust op beveiliging. Het gehele proces bij mijn ontwikkeling / ontwerp process te lezen.

### Login
Nog een van de functies die ik tijdens het project op mij nam was de login functie. Ook deze functie spreekt voor zich. Ook hier heb ik gefocust op beveiliging, dit ging echter veel makkelijker want ik kon de beveilging's methodes die ik eerder bij registreren had ontwikkeld hier hergebruiken. Ook hier is het process te vinden bij ontwikkeling / ontwerp process.

### Profiel aanpassen / verwijderen
Nog een van de functies die ik op mij genomen heb is de CRUD voor het aanpassen van de profiel van de gebruiker. Dit bleek nog een behoorlijke uitdaging. Het ophalen en updaten van de gebruikers gegevens was redelijk eenvoudig, ik had hier genoeg technische analyse naar MongoDB voor gedaan om er achter te zijn gekomen welke command's ik hiervoor moest gebruiken (findOne, updateOne, deleteOne). De grootste uitdaging was het regelen van de profiel foto's van de gebruikers. Dit was voor mij de grootste uitdaging tot nu toe. Ook hier is het gehele process te vinden bij eigen ontwikkeling / ontwerp process

## Andere taken

### Gezamelijk stijlblad maken
Naast mijn onderdelen heb ik gezamelijk met mijn teamgenoten gewerkt aan het stijlblad om zo de applicatie een consistente styling te geven. Iets wat ik interessant vond was dat een ontwerp keuze die het beste achterliggende verhaal heeft niet altijd de beste keuze is. Voor de kleuren van de kloppen zat ik namelijk te denken aan bioscoop stoel rood, omdat onze applicatie Cinematch heet. Toch zijn we uiteindelijk gegaan voor orange van de flam van een lucifer stokje (match in het engels)

### Github management
Ik heb de taak op mij mogen nemen van het managen van de github repository en het uitvoeren van pull requests van de individuele branches naar de main branch en visa versa. Dit is voor mij een enorm waardevolle vaardigheid. Ik heb al eens eerder in een team gewerkt in Github, dit deden we toen allemaal in de main branch met alle moeilijkheden van dien. Dankzei het uitvoeren van de pull requests ben ik ook comfortabeler met het oplossen van merge conflicten, ik dacht altijd dat dit hele applicaties kon breken, iets wat na het een paar keer gedaan te hebben enorm meevalt.
Helaas ging dit onderdeel niet altijd goed, er zijn namelijk vaak gevallen geweest dat er code van mijn teamnoten overschreven werd en ik niet wist waardoor dit kon omdat hier geen merge conflict was, en als deze er wel was ik deze altijd samen met mijn teamgenoten oplostte. Ook is er een geval geweest waar ik mindblown over was, ik heb dat geval eerder gedocumenteerd, dit zijn mijn aantekeningen: 

Mindblown over GitHub:

Ik ben vandaag mindblown over GitHub, pullrequests doen is iets nieuws voor mij en ik dacht dat ik het wel aardig onder de knie had. Alleen vandaag had ik iets waar ik behoorlijk mind blown over ben. Eliza had een bug op haar pagina die ze vandaag pas had gefixt en had deze nog niet gepushed. Als ik deze pagina opende had ik ook gewoon de bug alleen toen Nathan deze opende had hij de bug niet en hadden mijn pagina's wel een bug. Afgelopen donderdag heb ik naar iedereen de nieuwst versie gepulled dus iedereen zou dezelfde versie moeten hebben en Nathan werkt daarnaast ook niet aan de pagina van Eliza. Ik dacht dat hij niet de laatste versie had en pullde zijn changes naar de main en vervolgens de main terug naar zijn branch. Opnieuw deed de pagina het bij hem gewoon. Toen gingen we testen of zijn changes dan niet perongeluk overwritten worden. Ik pushte mijn code en pullde deze naar de main branch en de main terug naar mijn branch. Ik had Nathan zijn changes gewoon alleen nu ook de bug die ik eerder niet had op mijn pagina, daarnaast deed Eliza's pagina het op mijn versie ook gewoon. Ik weet niet hoe dit kan en ben er een beetje in de war van. 

Update: Inmiddels een dag later en ik ben op onderzoek uit gegaan, in van de dingen die ik heb ontdekt is dat ik een enorme fout gemaakt hebt met het mergen van Server.js. Ik weet niet precies hoe dit gebeurd is maar ik had een enorm oude versie van server.js. Ik heb hoogstwaarschijnlijk tijdens het mergen een fout gemaakt waardoor dit nu is gebeurd. 

Wat heb ik hiervan geleerd?:
2 dingen:

1. Ik moet voortaan veel voorzichtiger zijn met het mergen van de branches, hoewel ik nog steeds niet zeker ben van hoe dit gebeurd kan zijn wil ik het ten aller tijden voorkomen. 

2. Hoe ik in de history van een bepaald bestand kan kijken om vervolgens de perongeluk overgeschreven code terug te krijgen. Nu snap ik ook waarom duidelijk Git Commit Messages zo belangrijk zijn, als je oude code terug wilt halen is het belangrijk dat je weet waar. 


## Extra onderdeel

### Security
Zoals ik eerder hierboven vermeld had heb ik als extra onderdeel bijgedragen aan het beveiliging van de website. Ik heb hier meerdere technische analyses naar gedaan om zo mijn kennis wat dit betreft te vergroten om dit vervolgens toe te passen in het project. Ik heb de website vooral beveiligd tegen cyber aanvallen door alle inputs uit alle formulieren te sanitizen door middel van xss. Ook heb ik de wachtwoorden van de gebruikers versluiteld met bcrypt voor het geval dat de servers ooit zouden worden gebreached de hackers niet zomaar toegang zouden hebben tot de accounts van de gebruikers. Ik vond dit eerlijk gezegd een van de leukste dingen om te doen en hier ben ik dan ook met meest trots op. 


# Eigen ontwikkeling / ontwerp process

## Orienteren & Begrijpen

### Technische analyse XSS attacks
Ik heb een technische analyse / onderzoek gedaan naar XSS, oftewel Cross-Site Scripting-aanvallen. Dit zijn mijn bevindingen:

Cross-Site Scripting is een aanval waarbij een aanvaller kwaadaardige code in een website probeert te laten uitvoeren. Die code draait dan in de browser van het slachtoffer alsof het onderdeel is van de echte website. Dat is erg gevaarlijk, omdat de browser die code vertrouwt alsof die van de website zelf komt. Hierdoor kan een aanvaller bijvoorbeeld gegevens stelen, de inhoud van een pagina aanpassen of acties uitvoeren namens een gebruiker.

Een voorbeeld van XSS is wanneer een website invoer van een gebruiker niet goed controleert. Denk bijvoorbeeld aan een zoekbalk, reactieveld of formulier. Als een aanvaller daar schadelijke code in stopt en de website zet die code zonder beveiliging op de pagina, dan kan die code uitgevoerd worden in de browser van andere gebruikers.

Waarom is dit gevaarlijk?
Zoals eerder gezegd kan een website zonder goede beveiliging onbedoeld kwaadaardige code uitvoeren. Daardoor kan een aanvaller bijvoorbeeld cookies of sessiegegevens stelen, waardoor hij mogelijk toegang krijgt tot accounts van gebruikers. Ook kan de aanvaller de inhoud van een website aanpassen, neppe invoervelden tonen of gebruikers misleiden om gevoelige informatie in te vullen. Hierdoor vormt XSS een groot risico voor zowel gebruikers als de website zelf.

Hoe kunnen wij onze website beschermen tegen XSS aanvallen?:
Het beschermen van onze website tegen XSS aanvallen kan op meerdere manieren. Twee belangrijke manieren zijn het Sanitizen van wat er binnenkomt en het gebruiken van een Content Security Policy (CSP). De eerste manier is de belangrijkste bescherming, de CSP is een backup voor als de eerste beveiliging faalt.

1. Sanitize wat er binnenkomt
De eerste manier is het sanitizen van invoer die binnenkomt op de website. Dit betekent dat gegevens die gebruikers invoeren eerst gecontroleerd en opgeschoond worden voordat ze op de pagina worden weergegeven. Schadelijke code, zoals scripts of kwaadaardige HTML, kan dan verwijderd of onschadelijk gemaakt worden. Op die manier wordt voorkomen dat de browser deze code uitvoert.

2. Content Security Policy (CSP)
De tweede manier is het gebruiken van een Content Security Policy, ook wel CSP genoemd. Dit is een extra beveiligingsmaatregel die aangeeft welke scripts en bronnen een website wel en niet mag uitvoeren of laden. Hierdoor wordt het voor een aanvaller moeilijker om kwaadaardige code uit te voeren, zelfs als er ergens toch een fout in de website zit. CSP werkt dus als een soort back-up beveiliging boven op de normale bescherming.

Bron:
Cross-site scripting (XSS) - Security | MDN. (2025, 15 december). https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/XSS


### MongoDB database commands
Voor het inloggen, registreren en profiel aanpassen ben ik constant bezig met de MongoDB database. In eerdere projecten heb ik gewerkt met SQL databases maar nog niet eerder met MongoDB. Hierom ben ik een technische analyse gaan doen naar de verschillende commands van MongoDB. Dit zijn mijn bevindingen en waar ik ze voor zal gaan gebruiken:

find: Word gebruikt om een collectie of view te selecteren (Login, Profiel aanpassen)
insert: Voegt 1 of meerdere documenten toe (Registreren)
update: Update 1 of meerdere documenten (profiel aanpassen)
delete: Verwijderd 1 of meerdere documenten (profiel aanpassen)

Ook vond ik een hele lijst met User Management Commands:

createUser: Creeerd een nieuwe gebruiken (Kan niet worden gebruikt omdat deze niet gesuport word voor Flex, Free, M10 clusters)
dropAllUsersFromDatabase: Verwijderd alle users uit de database (Kan niet worden gebruikt omdat deze niet gesuport word voor Flex en Free clusters)
dropUser: Haalt een gebruiker weg (Word niet gesupport voor m10 clusters)
grantRolesToUser: Geeft een rol met bevoegdheden aan een gebruiker (Kan niet worden gebruikt omdat deze niet gesuport word voor Flex, Free, M10 clusters)
revokeRolesFromUser: Haalt rol van een gebruiker weg (Kan niet worden gebruikt omdat deze niet gesuport word voor Flex, Free, M10 clusters)
updateUser: Update de data van een gebruiker (Kan niet worden gebruikt omdat deze niet gesuport word voor Flex, Free, M10 clusters)
usersInfo: Geeft informatie terug over een specifieke gebruiker (Gelimiteerde support voor gratis en flex clusters)

Hierna was ik beniewd wat nu het verschil is tussen de regulieren commands en de user specifieke commands en waarom ik deze zou gebruiken in plaats van de regulieren. Dit zijn mijn bevindingen:
De specifieke User Management Commands zijn niet bedoelt als vervanging op de Query and Write Operation Commands wat ik eerder wel dacht. De User Management Commands zijn bedoelt voor het aanmaken van MongoDB users. Een MongoDB database user is bedoeld voor authenticatie en rechten op de database zelf. MongoDB gebruikt daarvoor role-based access control, rollen bepalen welke database resources en operaties een user mag gebruiken. Bijvoorbeeld createUser hoort dus bij beheer en security, niet bij het registreren van bezoekers van de website.

Bron: 
Team, M. D. (z.d.). Database commands. Database Manual - MongoDB Docs. https://www.mongodb.com/docs/manual/reference/command/


### Password Hashing
Om ervoor te zorgen dat de data van de gebruikers veilig blijven is het belangrijk dat de wachtwoorden worden versleuteld voordat ze worden opgeslagen in de database. Hierom is het belangrijk om een goedde password hash te kiezen. Eerst wil ik een technische analyse gaan doen naar wat de definitie van een goedde password hash is, daarna zal ik gaan onderzoeken welke het beste is voor ons project. 

#### Wat is een goedde password hash
Het is belangrijk om wachtwoorden te hashen voor het geval dat je database gebreached word en de data gestolen word (looking at you ODIDO). Door de wachtwoorden de hashen kunnen hackers niet zomaar meteen toegang krijgen tot de accounts van de gebruikers. Wat hackers wel zouden kunnen doen is proberen de hash van de wachtwoorden te brute forcen om zo alsog achter het wachtwoord te komen. Een goedde wachtwoord hash is dan ook een hash doe zo goed mogelijk bestand is tegen het bruteforcen van de wachtwoorden.

#### Salting
Salting is een unieke en random gegenereerde strng dat word toegevoegd als deel van het hashing process. Aangezien salting uniek is voor elke gebruiker zou een hacker elke hash een voor een moeten kraken in plaats van de hash in een keer te berekenen. Moderne wachtwoord hashing functies als Argon2id, bycrypt en PBKDF2 verplichtte de developer om salt mee te geven. Echter hebben de meeste veelgebruike implementaties en libraries dit automatisch en manages ze salt intern waardoor developers salt generation niet handmatig hoeven te handelen als ze deze libraries goed gebruiken.

#### Argon2id
Argon2 was de winnaar van de Password Hashing Competition in 2015. Dit was een open wedstrijd die in 2013 werd aangekondigd met als doel om een of meer sterke password hashing functies te selecteren die als standaard zouden kunnen dienen. Een van de belangrijkste doelen van deze competitie was ook om meer aandacht te creëren voor de noodzaak van sterke password hashing algoritmes.

Van de drie varianten van Argon2 wordt Argon2id aanbevolen, omdat deze een gebalanceerde bescherming biedt tegen zowel side-channel aanvallen als GPU-gebaseerde aanvallen. In tegenstelling tot veel andere algoritmes, die vooral werken met één simpele work factor, gebruikt Argon2id drie verschillende instelbare parameters: de minimale hoeveelheid geheugen (m), het minimale aantal iteraties (t) en de mate van parallellisme (p).

Deze parameters bepalen hoe rekenkundig intensief het is om een wachtwoordhash te berekenen. Een hoger geheugengebruik, een groter aantal iteraties of een hogere mate van parallellisme maakt pogingen tot het kraken van wachtwoorden aanzienlijk trager en kostbaarder voor aanvallers, terwijl het, mits goed afgestemd, nog steeds praktisch blijft voor normale authenticatieverzoeken. De aanbevolen configuraties zijn:

m=47104 (46 MiB), t=1, p=1 (Do not use with Argon2i)  
m=19456 (19 MiB), t=2, p=1 (Do not use with Argon2i)  
m=12288 (12 MiB), t=3, p=1  
m=9216 (9 MiB), t=4, p=1  
m=7168 (7 MiB), t=5, p=1  

Deze configuraties bieden volgens de richtlijnen een vergelijkbaar verdedigingsniveau. Het belangrijkste verschil tussen deze instellingen zit in de afweging tussen CPU-gebruik en RAM-gebruik.

#### scrypt
scrypt is een password-based key derivation function die is ontwikkeld door Colin Percival. Hoewel Argon2id over het algemeen wordt gezien als de beste keuze voor password hashing, is scrypt een goed alternatief wanneer Argon2id niet beschikbaar is. Net als Argon2id is scrypt ontworpen om het voor aanvallers moeilijker en duurder te maken om wachtwoorden te brute forcen.

Wat scrypt sterk maakt is dat het niet alleen rekenkracht vraagt, maar ook relatief veel geheugen gebruikt. Dit zorgt ervoor dat aanvallen met gespecialiseerde hardware, zoals krachtige GPU’s, minder efficiënt worden. scrypt maakt hierbij gebruik van drie instelbare parameters: de memory cost parameter (N), de blocksize (r) en de mate van parallellisme (p). Samen bepalen deze instellingen hoeveel geheugen en rekenkracht nodig is om een hash te berekenen. Een hogere configuratie zorgt voor meer weerstand tegen brute force aanvallen, maar vraagt ook meer van de server. De belangrijkste afweging bij scrypt zit daarom tussen RAM-gebruik en parallellisme. Hierdoor is scrypt een sterke keuze wanneer Argon2id niet beschikbaar is, zolang de parameters goed worden afgestemd op het systeem.

#### PBKDF2
PBKDF2 is een password hashing algoritme dat door NIST wordt aanbevolen en waarvoor ook FIPS-140 gevalideerde implementaties bestaan. Hierdoor is PBKDF2 vooral een logische keuze in systemen waar zulke standaarden verplicht zijn. Hoewel Argon2id en scrypt vaak worden gezien als sterkere moderne keuzes voor password hashing, blijft PBKDF2 relevant in omgevingen waar compatibiliteit met officiële standaarden belangrijk is.

PBKDF2 werkt door een intern hashing algoritme te gebruiken, zoals een HMAC met SHA-1, SHA-256 of SHA-512. Van deze opties wordt HMAC-SHA-256 breed ondersteund en ook door NIST aanbevolen. De sterkte van PBKDF2 hangt grotendeels af van het aantal iteraties dat gebruikt wordt. Hoe hoger het aantal iteraties, hoe meer rekenkracht en tijd nodig is om een hash te berekenen, waardoor brute force aanvallen moeilijker worden. Het aanbevolen aantal iteraties verschilt per gebruikte hashfunctie. Voor PBKDF2-HMAC-SHA1 worden 1.400.000 iteraties aanbevolen, voor PBKDF2-HMAC-SHA256 600.000 iteraties en voor PBKDF2-HMAC-SHA512 220.000 iteraties. Hierdoor kan PBKDF2 nog steeds een veilige keuze zijn, mits het correct wordt geconfigureerd.

#### bcrypt
Volgens de Password Storage Cheat Sheet zou bcrypt alleen gebruikt moeten worden in oudere systemen waar Argon2id en scrypt niet beschikbaar zijn. bcrypt is dus niet per se slecht, maar wordt tegenwoordig vooral gezien als een legacy oplossing in plaats van de beste moderne keuze. Een belangrijk voordeel van bcrypt is dat het expres traag gemaakt kan worden met een work factor. Hoe hoger deze factor staat, hoe meer rekenkracht het kost om een hash te berekenen en hoe moeilijker het dus wordt om wachtwoorden te brute forcen. De minimale aanbevolen work factor is 10, al hangt de uiteindelijke keuze ook af van hoeveel vertraging de server aankan tijdens het inloggen.

Een nadeel van bcrypt is dat het een maximale inputlengte van 72 bytes heeft voor wachtwoorden. Alles boven die limiet kan in veel implementaties worden afgekapt, wat betekent dat een langer wachtwoord niet altijd volledig wordt meegenomen in de hash. Daarom is het belangrijk om bij bcrypt een maximale wachtwoordlengte af te dwingen. Ook moet er voorzichtig worden omgegaan met het vooraf hashen van wachtwoorden voordat bcrypt wordt toegepast. Hoewel dit soms gedaan wordt om de lengtebeperking op te lossen, kan dit nieuwe beveiligingsproblemen veroorzaken, zoals null byte problemen en password shucking. Daarom is bcrypt een optie, maar vooral als fallback voor systemen waar modernere opties niet beschikbaar zijn.


#### Mijn keuze
Alle stukken geschreven over de verschillende manieren van password hashing kijken ze allemaal 1 kant op, Argon2id. Deze word beschouwd als het meest veilig en heeft ook niet voor niets de Password Hashing Competition gewonnen. Echter, als ik kijk naar Cinematch en groot de kans is dat de website het doelwit zal worden van hackers acht ik de kans vrij klein. Het lijkt mij zeer onwaarschijnlijk dat hackers geintereseerd zouden zijn in smaak van films van gebruikers. Rekening hiermee gehouden valt voor mij de keuze voor dit project op BCRYPT password hashing. Dit bied voor deze case voldoende beveiliging voor het geval waarin de database zou worden gehacked, door de wachtwoorden te versleutelen met BYCRYPT zullen hackers niets kunnen met de wachtwoorden en de tijd en computerkracht dat het voor hackers kost om de wachtwoorden te bruteforcen is het voor hackers niet waard


Bronnen: 
Password Storage - OWASP Cheat Sheet Series. (z.d.). https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html?
Wikipedia contributors. (2025, 12 augustus). Password hashing competition. Wikipedia. https://en.wikipedia.org/wiki/Password_Hashing_Competition

## Verbeelden & Conceptualiseren

### Jobstories
Samen met de rest van het team hebben we in de eerste nadat de teams waren samengesteld en we begonnen aan het project Jobstories opgezet. Nadat we ons concept en doelgroep rond hadden zijn we samen gaan zitten om deze Jobstories uit te denken. 

<img width="auto" height="auto" alt="Screenshot 2026-03-31 152357" src="https://github.com/user-attachments/assets/6182e400-2ef7-4eaf-bc6f-0ca0631d680a" />

De 2 specifieke Job stories die ik op mij genomen heb zijn de 2 over het verwijderen van het account en het wijzigen van de gebruikers data

<img width="auto" height="auto" alt="Screenshot 2026-03-31 152418" src="https://github.com/user-attachments/assets/80e656d2-4c4f-4df8-a334-15a39bae9e84" />

In de laatste paar maanden ben ik erg bewust geworden van hoe belangrijk cyberveiligheid is. Zo heb ik eerder verhalen gehoord over de website Ashley Madison, een website voor mensen die zochten naar een afaire. Deze website was een grove leuge, en behield de gebruikers data zelfs wanneer zei betaalde om alle data te verwijderen. Uiteindelijk werden de servers van Ashley Madison gebreached en kwamen alle gebruikers gegevens op straat terecht. Of laatst met de ODIDO breach waaruit ook is gebleken dat ODIDO veelste lang gegevens van gebruikers bewaarden. Daarom vind ik het belangrijk dat gebruikers de optie moeten hebben om in een keer alle hun data te verwijderen van de servers als zei niet langer willen dat deze zich op die servers bevinden. Of als ze hun gegevens willen veranderen omdat ze online onder een alias willen gaan met een alias email adres.


### Concepten / Requirements

Nadat we Jobstories hadden uitgewerkt gingen we verder met deze omzetten in concepten. Hierna deelde we de concepten in op basis van hoe belangrijk deze zijn met de MoSCoW methode: 


<img width="auto" height="auto" alt="Screenshot 2026-03-31 152500" src="https://github.com/user-attachments/assets/f9e4e3fa-ea4f-4c4d-aa42-bfeb51db5924" />

De twee concepten wat betreft het verwijderen en updaten van de accounts zijn hier gerankt in de must haves:
<img width="auto" height="auto" alt="Screenshot 2026-03-31 152510" src="https://github.com/user-attachments/assets/d5615132-2632-412a-9aa2-483d174cd2bb" />


### Features en taakverdeling

Nadat we de concepten hadden uitgedacht en gerankt met MoSCoW was het tijd om deze om te zetten naar features en deze te verdelen onder alle teamleden.

<img width="auto" height="auto" alt="Screenshot 2026-03-31 153011" src="https://github.com/user-attachments/assets/1aff9cb6-9605-4129-9221-a0b3420a1357" />

<img width="auto" height="auto" alt="Screenshot 2026-03-31 153025" src="https://github.com/user-attachments/assets/7de3829d-b54a-41e6-b41d-479db216446a" />

Ik was blij om zelf de Login / Registratie en de CRUD op mij te mogen nemen. Zoals ik eerder schreef is cyberveiligheid voor mij een grootte prioriteit en dit zijn exact de twee features waar ik de cyberveiligheid van Cinematch mee kan opschroeven.

## Prototype en Uitwerken

### Stijlblad

Nadat we de User stories, Concepten en features hadden uitwerkt zijn in teamverband aan de slag gegaan met het stijl blad. Hier begonnen we mee door te kijken naar al bestaande platforms met films als IMDB en Rotten Tomatoes.

<img width="auto" height="auto" alt="Screenshot 2026-04-01 120743" src="https://github.com/user-attachments/assets/e60f286d-d1b2-44aa-89a6-dfdbe58c4a58" />

<img width="auto" height="auto" alt="Screenshot 2026-04-01 120828" src="https://github.com/user-attachments/assets/99b81417-6df6-4544-9072-1f47456e63db" />

Beide vond ik persoonlijk inspiratievol maar niet op dezelfde manier, IMDB vond ik een goedde donkere bioscoop stijl hebben die wij ook goed zouden kunnen toepassen in Cinematch. Rotten Tomatoes vond ik juist een goedde inspiratie van hoe we het vooral NIET moeten doen, ik vond de website verouderd en het kleuren pallet niet prettig. 

<img width="auto" height="auto" alt="Stijlblad (1)" src="https://github.com/user-attachments/assets/78cd0a55-f0a4-4ebc-a9e9-9cc9ac46cece" />

Uitendelijk na veel overleg met elkaar kwamen we tot dit stijlblad, over de oranje knoppen hadden Eliza en ik nog een discussie. Ik wilde namelijk de knoppen "Bioscoop stoel rood" maken, dit vind ik leuk en passend voor cinematch omdat je dan een soort bios sfeer creeerd door het donkeren kleuren pallet samen met het rood van de stoelen. 

<img width="auto" height="auto" alt="Frame 12" src="https://github.com/user-attachments/assets/074b28cb-cbcd-463b-bc55-bc296ab13c08" />

Eliza was daarintegen van mening dat als we deze kleur zouden kiezen onze stijl teveel weg zou gaan hebben van dat van Netflix. Nu was ik van mening dat dit niet een heel groot probleem zou zijn, toch dachten mijn teamgenoten daar anders over. Na wat overleg met elkaar kwamen we gezamelijk tot de conclusie dat oranje de betere kleur is voor onze website, we zijn tot deze kleur gekomen omdat Match ook Lucifer betekent in het engels. 


### Scherm schetsen

Tijdens het maken van het stijlblad zijn we al bezig gegaan met wat schermschetsen, hierin zijn we aan het experimentere geweest met verschillende kleuren en layouts. 

<img width="auto" height="auto" alt="MacBook Pro 14_ - Home screen" src="https://github.com/user-attachments/assets/4f827c83-6668-4354-aaa1-90cbae37256c" />

<img width="auto" height="auto" alt="MacBook Pro 14_ - Home screen2 0" src="https://github.com/user-attachments/assets/55ccec82-4fc8-433c-9bc7-eaf3659615cf" />

<img width="auto" height="auto" alt="MacBook Pro 14_ - Home screen3 0" src="https://github.com/user-attachments/assets/51272f41-f5c6-4758-a20f-c5a963edd0cc" />

Nadat we gezamelijk het stijlblad hadden opgezet en een algemene stijling hadden ontworpen was het voor mij tijd om mijn eigen features vorm te geven. 
Dit zijn mijn eerste versies:

<img width="auto" height="auto" alt="MacBook Pro 14_ - registreren" src="https://github.com/user-attachments/assets/5027218e-a934-4912-94c5-eea1dbd4075f" />

<img width="auto" height="auto" alt="MacBook Pro 14_ - inloggen" src="https://github.com/user-attachments/assets/498bbb26-a4c0-4cd6-afa4-5d5733c2d4eb" />

Deze versies gingen echter al snel de prullenbak in. Na met het team eens goed overlegt te hebben over welke data we van eem gebruiker precies willen opslaan heb ik deze features herontworpen en de andere feature ook meteen ontworpen:

<img width="auto" height="auto" alt="MacBook Pro 14_ - Registreer" src="https://github.com/user-attachments/assets/af45920b-c205-48fc-a438-88778fa1fe1c" />

<img width="auto" height="auto" alt="MacBook Pro 14_ - Login" src="https://github.com/user-attachments/assets/39b6e35f-b8df-4efa-998f-b5d2367542fe" />

<img width="auto" height="auto" alt="MacBook Pro 14_ - Profiel aanpassen" src="https://github.com/user-attachments/assets/83af7a61-2959-419a-86fd-b15d477f8b14" />

<img width="auto" height="auto" alt="MacBook Pro 14_ - Profiel aanpassen2 0" src="https://github.com/user-attachments/assets/d0c1e04c-97bd-42d3-8009-fd7507016d5d" />

In de eerste instantie wilde we gebruikers in laten loggen aan de hand van een gebruikersnaam, echter hebben we uiteindelijk besloten om in plaats van een gebruikersnaam gebruikers in te laten loggen met een Email. Dit omdat naast dat een email uniek is voor alleen een specifieke gebruiker deze ook kan worden gebruikt voor communicatie. Ook heb ik stiekem hier het "Bioscoop stoel rood" alsnog in verwerkt voor de account verwijderen knop.

### Werkend Prototype

Ik begon hier met het in orde maken van de Front End van het formulier, dit was vrij eenvoudig. Ik kon vanuit figma met de Developer mode bepaalde stylingen exporteren naar css code waarna ik deze gemakkelijk kon gebruiken in het werkende prototype. Daarnaast maakte ik de layout in orde met GRID.

<img width="auto" height="auto" alt="FireShot Capture 020 - Register -  localhost" src="https://github.com/user-attachments/assets/31a7fe13-f39a-461f-982d-e01cad4828f4" />

Hierna begon ik met het in orde maken van de backend van het registratie formulier, dit ging met vallen en opstaan en met mijn server die vaker crashte dan ik op 2 handen kan tellen. Uiteindelijk was het met behulp van Codex voor het oplossen van problemen uiteindelijk gelukt:

<img width="auto" height="auto" alt="Screenshot 2026-03-16 105124" src="https://github.com/user-attachments/assets/16d4d565-81a4-4cfe-8557-25432114a7c8" />

Hierna was mijn volgende stap om de beveiliging te regelen van het registreren, voor meer informatie naar wat ik gebruikt heb zie bij het kopje Orienteren & Begrijpen mijn technische analyses. Het was bij in eerdere opdrachten al gelukt om een registratie op te zetten met Bcrypt dus deze had ik hier al toegepast, bycrypt heb ik ook voor deze case gekozen als manier de wachtwoorden van gebruikers te versleutelen, ook hier wil ik verwijzen naar mijn technische analyses. Hierna begon met het Saniteren van alle text inputs die binnenkomen om zo cross site scripting te voorkomen en vijandigen scripts onschadelijk te maken. Met behulp van Codex schreef ik de functie "sanitizeTextInput" 

<img width="auto" height="auto" alt="Screenshot 2026-03-19 134833" src="https://github.com/user-attachments/assets/53edc052-e8e6-49fa-a620-da4c297e3414" />

In deze functie word eerst gecheckt of de gegeven input een string is, zo niet word er een lege string terug gegeven. Vervolgens word de xss package gebruikt om HTML of JavaScript code uit de input te halen. Vervolgens hebben we ook nog een Whitelist voor als bepaalde code wel is toegestaan, deze is in mijn functie leeg omdat geen enkele vorm van code in de inputs zijn toegestaan. Vervolgens word bij stripIgnoreTag alle HTML uit de input gehaald en blijft alleen de tekst nog over, dus h1>Hallo</h1 word gewoon Hallo. Vervolgens word bij stripIgnoreTagBody alle scripts uit de input gehaald dus alles wat JavaScript bevat word compleet weg gehaald, dus <script>alert("xss")</script>Hoi word gewoon Hoi. Als laatste haalt Trim voor de netheid alle overbodige spaties in de input weg. Zo word laag voor laag alle input die schadelijke code bevat compleet onschadelijk gemaakt.

Hierna paste ik de code aan door alle input eerst door de sanitizeTextInput functie te halen voordat ze verder verwerkt worden.

<img width="auto" height="auto" alt="Screenshot 2026-03-19 135132" src="https://github.com/user-attachments/assets/bd4fbba4-8730-427c-bfdc-0a0ea2370fcc" />

Zie hier een klein testje:

<img width="auto" height="auto" alt="Screenshot 2026-04-01 134616" src="https://github.com/user-attachments/assets/7a91b56f-8f06-47e0-b163-bf5bbf334b9e" />

<img width="616" height="195" alt="Screenshot 2026-04-01 134726" src="https://github.com/user-attachments/assets/3f7f52d1-ae8f-469b-aa71-96906219f3b7" />

Na dit te hebben geimplementeerd was het tijd voor het developen van de login feature. Ik begon net als registreren met het opzetten van de Front-End door wat code te hergebruiken van de registratie feature en de layout goed te maken met grid.

<img width="auto" height="auto" alt="FireShot Capture 019 - Login -  localhost" src="https://github.com/user-attachments/assets/6e664ee1-bdc0-407d-9ac1-da13e2d6bfa2" />

Hierna was het tijd om de backend van het login formulier te implementeren, hierbij gebruikte ik voor de veiligheid opnieuw de sanitizeTextInput functie om zo vijandige input onschadelijk te maken. 

<img width="auto" height="auto" alt="Screenshot 2026-04-01 153640" src="https://github.com/user-attachments/assets/71f0ba9f-349a-4f9d-820a-0521a3ca491d" />

Hoe de logica van het login formulier kort gezegd werkt is als volgt: Wanneer er op de update knop geklikt word worden de gegevens uit het formulier opgehaald en gesanitized. Vervolgens word er aan de hand van de email in de database gezocht (findOne) naar de bijbehorende gebruiker, mocht deze er niet zijn word er een error 401 terug gegeven. Mocht de user wel gevonden worden word het ingevoerde wachtwoord vergeleken (compare) met het wachtwoord in de database, als deze niet exact gelijk is word er een error 401 terug gegeven. Mocht deze wel gelijk zijn word er een sessie aangemaakt en word de gebruiker naar de indexingelogd gestuurd of naar next wat een pagina is wat een gebruiker eerder probeerde te bezoeken maar niet kon omdat deze niet ingelogd is. 

Na deze dingen geimplementeerd te hebben was het tijd voor de CRUD oftueel de profiel aanpassen feature. Als aller eerste begon ik met de Front-end op de zelfde manier als de eerdere 2 features:

<img width="auto" height="auto" alt="FireShot Capture 021 - Profiel aanpassen -  localhost" src="https://github.com/user-attachments/assets/653851e8-46a9-4af4-b265-35335f9be487" />

Hierna was de volgende stap om de backend van het formulier in orde te gaan maken, de eerste stap was om de huidige gegevens op te halen uit de database en in het formulier te tonen. Alle gebruikers krijgen als ze een account aanmaken een default profiel foto, deze word hier ook mee gegeven:

<img width="auto" height="auto" alt="Screenshot 2026-04-01 160657" src="https://github.com/user-attachments/assets/6d5499c2-1543-4cb8-ad28-09f4bd968147" />

Hoe deze code simpel gezegd werkt is als volgt: als aller eerst word er gecheckt of de gebruiker wel is ingelogd, dit gebeurd aan de hand van te checken of er wel een sessie is. Zo niet dan word de gebruiker terug gestuurd naar de login pagina maar krijgt deze wel een next mee zodat als er word ingelogd ze meteen terug belanden op de profiel aanpassen pagina. Vervolgens word er in de database gezocht naar de voornaam, achternaam, email en profiel foto van de gebruiker. Als de profiel foto niet kan worden gevonden word er terug gevallen op de default profiel foto. 

Vervolgens kwam een erg lastig onderdeel, dit was het kunnen uploaden van de profiel foto. Dit probeerde ik te gaan doen met Multer, alleen was dit absoluut geen eenvoudig iets. Tekens ging er iets verkeerd en kreeg ik verschillende errors waarna mijn server crashte, helaas ben ik tijdens dit process in de ban van de hyperfocus en frustratie vergeten hier foto's van te nemen. Uiteindelijk is het met behulp van Codex alsnog gelukt om deze feature werkend te krijgen:

<img width="auto" height="auto" alt="Screenshot 2026-04-01 160728" src="https://github.com/user-attachments/assets/3928f905-6e4d-492e-9988-36afd0aadf57" />


<img width="auto" height="auto" alt="Screenshot 2026-04-01 170550" src="https://github.com/user-attachments/assets/e48014e1-0b8d-4795-896e-91b7e7bb8a55" />

Nadat dit uiteindelijk gelukt was was de volgende stap om de update functie te implementeren, dit ging eenvoudiger maar niet zonder slag of stoot:

<img width="auto" height="auto" alt="Screenshot 2026-04-01 160757" src="https://github.com/user-attachments/assets/14139493-9732-4819-85e4-35d2c1008aea" />

Ook hier word eerst gekeken of de gebruiker wel echt is ingelogd om zo errors te voorkomen. Vervolgens worden de inputs opgehaald vanuit het formulier en opgeslagen in de updates const, dit zodat als er velden leeg zijn deze gewoon niet worden meegenomen. Nadat de inputs zijn opgehaald worden de wel ingevoerde inputs verder verwerkt, eerst worden deze gesanitized, word de email daarnast ook gevalideerd, dit gebeurd trouwens door te checken of de gegeven email provider in de lijst met email providers staat, zo niet is deze niet geldig:

<img width="auto" height="auto" alt="Screenshot 2026-04-01 172400" src="https://github.com/user-attachments/assets/3db8d3e5-bc20-42ed-9e6a-c0a6b30befa1" />

Vervolgens als er een wachtwoord is opgegeven word deze versleuteld met bcrypt voordat deze naar de database verzonden word. Na dit alles worden de nieuwe gegevens geupdate in de database (updateOne).

Hierna was het tijd voor de laatste stap, dit was dat een gebruiker definitief het account kan verwijderen. Ik begon met het implementeren van wat er gebeurd als er op de verwijderen knop geklikt word. Er moet dan namelijk een melding verschijnen dat de gebruiker vraagt of ze zeker weten dat ze hun account willen verwijderen en verteld dat dit niet meer ongedaan kan worden gemaakt. Ik maakt hier eerst de HTML voor.

<img width="auto" height="auto" alt="Screenshot 2026-04-01 174300" src="https://github.com/user-attachments/assets/8b8008ac-4922-4bc2-8b11-e14484524ba2" />

Vervolgens was de volgende stap het implementeren van de JavaScript om de melding te laten verschijnen: 

<img width="auto" height="auto" alt="Screenshot 2026-04-01 160937" src="https://github.com/user-attachments/assets/568ae024-25ac-473d-837c-bdbdc06fafac" />

Als er op nee geklikt word sluit het menu zich gewoon weer, als er op ja word geklikt word het menu verzonden en word de backend in actie gezet. Na dit was de Front-end voor deze functie compleet.

<img width="auto" height="auto" alt="Screenshot 2026-04-01 131004" src="https://github.com/user-attachments/assets/b2935080-a9c6-4a5b-8252-9153a1dffd76" />

Hierna was de volgende stap om de backend van deze functie te implementeren:

<img width="auto" height="auto" alt="Screenshot 2026-04-01 160818" src="https://github.com/user-attachments/assets/be1aab39-1fe0-4d16-b29d-75ef451affb5" />

Als eerst word er weer dubbel gecheckt of de gebruiker wel echt is ingelogd nogmaals om errors te voorkomen. Vervolgens word de gebruiker opgehaald uit de database en word het bevel aan de server gegeven om deze te verwijderen. Vervolgens word er gezocht naar de profiel foto van de gebruiker, deze word namelijk niet in de database maar in de webserver opgeslagen. Er worden verschillende methodes gebruikt om zo ervoor te zorgen dat ECHT de profiel foto verwijderd word en niet perongeluk een ander bestand in de webserver, dit uiteraard voor de veiligheid. Vervolgens als de profiel foto gevonden is word deze van de webserver verwijderd. Hierna word de sessie vernietigd en word de cookie verwijderd waarna de gebruiker terug zal worden gestuurd naar de homepage

## Evalueren

### Usability test Sammy Ligthart
Nadat de development grotendeels klaar was heb ik cinematch getest op de doelgroep, dit heb ik gedaan met mijn vriendin Sammy. Zei is 21 jaar oud en houd van films kijken, s'avonds na het werk zet zei vaak als ontspanning een filmpje aan. Maar omdat ze zo vaak films kijkt heeft ze regelmatig het probleem dat ze niet weet wat ze moet gaan kijken. Hierdoor is Sammy een zeer geschikte kandidaat voor deze usability test. De video van de Usability test zal ik meesturen tijdens het inleveren. 

Dit is wat ik uitgeschreven heb voordat de test begon: 

Scenario:
Het is vrijdag avond, bent thuis na een hele week werken of studeren en je wilt een avondje ontspannen. Je besluit om een film te gaan kijken, alleen heb je alle leuke films al gezien en wil je iets nieuws proberen alleen heb je geen idee wat. Je klapt je laptop open en komt uit bij Cinematch.

Vragen:
Was de website gemakkelijk te gebruiken?
Waren de vragen duidelijk?
Zijn er nog vragen die we mogelijk kunnen toevoegen om zo een beter resultaat te krijgen?
Zou deze website een oplossing zijn als je een film of serie wilt gaan kijken maar niet weet waar je zin in hebt?

Tijdens de test zal ik Sammy waar nodig wat meer scenario's voorschotelen om haar de juiste kant in te sturen.

De test:

Scenario:
Het is vrijdag avond, bent thuis na een hele week werken of studeren en je wilt een avondje ontspannen. Je besluit om een film te gaan kijken, alleen heb je alle leuke films al gezien en wil je iets nieuws proberen alleen heb je geen idee wat. Je klapt je laptop open en komt uit bij Cinematch.

Het eerste dat Sammy doet is een beetje rondkijken wat er allemaal te vinden is op de website, meteen zegt ze dat ze zich enorm getrokken voelt naar de vind je match knop. Na het klein beetje gescrolled te hebben door de website klikt ze op vind je match. 

Vraag 1 (Welk genre heb je zin in?)
Bij de eerste vraag selecteert Sammy horror. 

Vraag 2 (Wat voor sfeer zoek je?)
Bij deze volgende vraag selecteert Sammy al vrij snel de sfeer spannend omdat ze dat zoekt in een goedde horrorfilm.

Vraag 3 (Wat vind je belangrijk?)
Bij deze vraag twijfelt Sammy voor een paar seconde maar klikt vervolgens op populair. 

Vraag 4 (Welke filmperiode spreekt je aan?)
Bij de volgende vraag is ze nog iets langer aan het twijfelen maar ze klikt vervolgens op geen voorkeur.

Vraag 5 (Voor welke doelgroep zoek je een film?)
Bij deze vraag twijfelt Sammy een seconde maar kiest uiteindelijk voor volwassenen, ook omdat dit aansluit bij een goedde horrorfilm

Vraag 6 (Welke taal heeft je voorkeur?)
Bij deze vraag selecteerd Sammy al bijna direct engels.

Wanneer Sammy uitkomt bij haar matches klinkt ze enthousiast over de match die ze gekregen heeft, ook kijkt ze erg positief naar de andere matches die ze gekregen heeft. Vervolgens gebeurd er iets interesants, Sammy wilt graag haar bovenste match selecteren alleen doet ze dit door op de foto van de film te klikken. Deze is niet klikbaar en ze is duidelijk in de war en blijft er kort overheen hoveren. Ik vraag haar vervolgens of ze er vanuit gaat dat deze klikbaar is en ze geeft aan dat ze daar inderdaad vanuit gaat. Vervolgens loopt Sammy vast bij dit onderdeel en zie ik haar voor een paar seconde verward hoveren. Ik vraag haar waar ze precies vast loopt en ze geeft aan de ze nu niet weet wat ze moet doen om de details van de film in te zien, ik vertel haar dat ze op de knop "Bekijk details" moet klikken. Uiteindelijk ziet ze deze en ze bevestigt dat deze knop bijna niet te zien is. 

Nadat Sammy een beetje door de detail pagina is gegaan schotel ik haar een mini scenario voor "Je wilt de film gaan kijken en wilt deze toevoegen aan je later bekijken, alleen heb je hiervoor een account nodig". Bijna meteen hover Sammy richting registreren en klikt ze erop, waarna ze zonder problemen een account aanmaakt. Hierna logt ze ook zonder problemen in. 

Vervolgens schotel ik Sammy nog een scenario voor "Je hebt bij het aanmaken van je account een email ingevoerd, alleen heb je nu een nieuwe email". Vrijwel meteen hoverde Sammy richting de instellingen knop en klikte op deze. Deze functie was op dit moment nog in development maar ze gaf aan dat het duidelijk genoeg was. Vervolgens vroeg ik wat ze zou doen als ze haar account wilde verwijderen en meteen ging ze naar de rode knop voor account verwijderen. Vervolgens ging ik met Sammy de 4 vragen af die ik vooraf aan het interview had uitgeschreven.

Was de website gemakkelijk te gebruiken?
Sammy gaf aan de ze de website duidelijk vind, vooral dat ze snel zag waar ze een match kon vinden. Daarnaast vond Sammy het erg fijn dat ze naast 1 hoofdmatch ook nog een paar andere matches krijgt. 

Waren de vragen duidelijk?
Sammy gaf aan dat ze de vragen duidelijk vond, ze zegt dat als ze een avondje aan het ontspannen is en snel een match wilt vinden zijn de vragen prima en kosten niet veel denkvermogen.

Zijn er nog vragen die we mogelijk kunnen toevoegen om zo een beter resultaat te krijgen?
Sammy gaf aan dat ze denkt dat de belangrijkste vragen er al in zaten, er hoeven dus geen nieuwe vragen erbij worden toegoevoegd.

Zou deze website een oplossing zijn als je een film of serie wilt gaan kijken maar niet weet waar je zin in hebt?
Sammy gaf aan dat de website zeker een oplossing zou kunnen bieden, vooral omdat ze het probleem vaak zelf ervaart dat ze een film wilt kijken maar ze weet niet wat en dat door gematch te worden aan films dit voor haar echt als oplossing kan dienen.

Samengevat:
De website is over het algemeen duidelijk en gemakkelijk te gebruiken
Bij de match pagina is het belangrijk dat de foto van de film klikbaar word
Ook is het bij de match pagina belangrijk dat de "Bekijk details" knop duidelijk word gemaakt, omdat deze nu snel als nog in zijn geheel over het hoofd word gezien. 


### Blackbox ethical hacking test Tyler VDS

Omdat ik het onderdeel security op mij genomen heb wilde ik dit graag laten testen door iemand die hier meer verstand van had. Mijn goede vriend en eerste jaars Cybersecurity student aan de HVA wilde mij hier graag mee helpen. Hij heeft de website op een paar manieren onder de loep genomen en heeft kort een mini rapport getypt van zijn bevindingen.

### bevindingen

#### login/registratie

##### input sanitazation
er word een goede input sanitazation gedaan op de input tijdens login, hierdoor kan een threat actor niet het systeem ongeautorizeerd binnen komen

##### domain name manipulation
bij het registreren word er goed gekeken of de domain van een email [@gmail] of [@protonmail] is, zelf na het versturen kijkt de server of de email binnen de requirements valt, en stuurd een json foutmelding terug als dat niet zo is


#### review

##### XSS
er word goed gekeken of er speciale characters binnen een review staan voor en na het versturen van de review, hierdoor kan er geen malicious javascript code uitgevoerd worden wanneer een review inlaad

##### rating manipulation
er word goed gekeken of de rating binnen 1 en 5 zit, zelfs na het versturen van de review geeft de server een json response als het buiten die requirements valt

Na de test vroeg ik aan Tyler wat hij van de security op de website vond, hij stelde hierop mij de vraag "Hoe interessant denk je dat de website is voor hackers op een schaal van 1 tot 10?". Ik antwoordde hierop met 1, omdat de website voor hackers niet echt interessante data bevat. Tyler antwoorde hierop maar dat de website hier duidelijk op gebouwd is. Op basis van wat de website is en hoe interessant deze is voor hackers is deze zoals deze nu is prima beveiligd tegen hacking en vooral tegen cross site scripting. Tyler heeft tijdens het doen van de test niet kunnen inbreken of vijandige scrips naar de webserver kunnen sturen.


### Feedback Sonya
Tijdens feedback sessies heb ik feedback ontvangen van mijn docent begeleider Sonya Rouwhorst. Ik zal hier de feedback noteren en hoe ik deze verwerkt heb gedurende het ontwerp process:

#### Zorg voor het gesprek dat je echt kennis laat horen. Vertel daarbij echt wat voor beveiliging voor deze case de beste is 
Deze feedback was voor mij een kleine eye opener, zoals ik eerder hierboven schreef is beveiliging iets wat ik enorm belangrijk vind en hierom wilde ik de website ook enorm goed beveiligen. Sonya vertelde mij tijdens het gesprek dat beveiliging ten kosten kan gaan van de gebruiksvriendelijkheid van het product en dat je bij de website van bijvoorbeeld een bank een hele andere soort beveiliging nodig hebt dan voor een website als bijvoorbeeld Netflix. Hierom ben ik eens een extra goedde technische analyse gaan doen naar verschillende manieren om de website de beveiligen, hierom deed ik technische analyses naar XSS aanvallen en verschillende manieren om wachtwoorden de versluitelen (hashen). Uiteindelijk kwam ik na het doen van technische analyses en het implementeren van input sanitization en bcrypt hashing dat dit voor deze case voldoende beveiliging heeft, dit omdat hackers bijna tot helemaal niet geintereseerd zouden zijn in het hacken van de website omdat hier bijna geen gevoelige informatie word opgeslagen. Dit werd bevestigd na de ethical hacking test met Tyler, hij bevestigde dat met hoe interessant de website is voor hackers deze zo voldoende beveiligd is.