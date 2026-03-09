# Data van gebruikers 
1. Voornaam
2. Achternaam
3. email
4. wachtwoord (encrypted)
5. object (watchlist)

## Hoe gaan we films opslaan in een watchlist
Als de films worden opgehaald door middel van een API zullen we van de bepaalde film de ID pakken en deze opslaan in de Object van de gebruiker in de database.

## Hoe zal de gebruiker zijn watchlist kunnen inzien?
Als de gebruiker zijn watchlist wilt inzien zullen alle film ID's opgeslagen in de object in de database de films ophalen en op een rijtje zetten. Als deze leeg is zal er staan "Je hebt momenteel niets in je watchlist staan"