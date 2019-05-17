- Vad har du gjort?
- Vad har du lärt dig?
- Vad förstod du inte / Vilka frågor har du inte fått svar på
- Vad vill du lära dig mer om?

## 23-04-2019
Gjorde klart Treesort. Sedan fixade jag lite med detta projektet, får upp en docker-compose med postgres och basic  sinatra appen med rerun.

Har lärt mig mer om treesort och förstår hur det fungerar. Sedan har jag lärt mig hur man sätter upp en postgres db med docker. 

Det jag inte förstår är ORM, och hur jag sätta upp en grund för det. 

Vill lära mig ORM :)

## 24-04-2019
Idag kom jag igång med att skapa min egna ORM, fick lite hjälpa av Victor för han har gjort detta innan. 

Det jag lärt mig ät mer om hur det fungerar under huven, sedan mer syftet av det. Aldrig tänkt på varför men ja blir ju gaaaanska mycket smidigare mer ORM :) 

Det jag inte förstår är alla delar som behövs. Vet inte riktigt vart man ska börja och det ska struktureras.

Det jag vill lära mig mer om är YARdoc för har inte börjat med det än  

## 25-04-2019
Jobbade vidare med ORM, skrev om en del för att fatta det lilla jag gjort.

Lärt mig om hur ORM bör fungera och nu hur min kod fungerar.

Förstår inte sequel fungerar riktigt, får bara läsa dokumentationen mer.

Återigen YARdoc :)

## 26-04-2019
Jag hade problem med att skapa en connection till databasen, först försökte jag starta en docker-compose men vet inte varför det inte funkade, sen testade bara att kö docker run men fick inte det att funka heller. Så jag bara skapa en på datorn istället.

Hade glömt av hur man gjorde det så lärde mig det igen :)

Jag förstår inte varför jag inte kunde få docker att fungera med postgres.

Jag vill lära mig det jag inte kan om ORM, liksom jag vet inte vad jag inte vet. Och vet inte vad som krävs och inte behövs.

## 29-04-2019
Ja kopplingen till databasen "funkar" men kan inte göra något med den... Testat lite olika att ge rättigheter till databasen för olika användare. Testat att byta typer för id, från integer till serial (för hade problem med id null förut). Så det jag gjorde var att försöka lösa varför jag inte kan inserta något i databasen. Kan skapa table, men inte göra något med den. 

MEr om postgres, hur det funkar lite med användare, fortfarande förvirrande. 

Användare för postgres vill jag får mer förståelse av, så jag kan vara mer produktiv och använda postgres i framtiden. (för de två sista)

## 2-05-2019
Kort dag ju, så jag löste typ mitt databas problem. PÅ något vänster har min användare som inte ska ha tillgång till databasen. Kan skriva grejer till databasen men lite svårt att hämta datan korrekt.

Mer om sequel. Hur man skrver ren sql. 

sequel :(

sequel :D

## 3-05-2019

Snackade lite med Daniel, kom fram till att koden ska flyttas runt lite. Skapade lite problem med inserta värdena korrekt. Löste det, slutade med att det var ett fel från min sida. Glömde kanske några ' 

Inte lärt mig men påmind om ren SQL igen.

Vet ej :P

vet ej, så sequel och yardoc

## 6-05-2019
Jobba med find, den "funkar" men endå inte för får ingen data. (+ fredikt och daniels föreläsningar)

Lärt mig om databas, dokument och graf.

tidsdatabaser

tidsdatabaser

## 7-05-2019

Löste find, gjorde även klart update. Efter det gick destroy snabbt att skapa, sedan fixade jag så att create kan användas av alla models.

Återigen har jag blivit lite mer säker med ren sql. Gör fortfarande lite basic misstag.

Det jag börja kolla på men inte riktigt vet hur jag ska göra än är att göra om alla funktioner så att de kan användas av alla models. 

i18n 
(gör riktig dokument o sedan i18n)

## 8-05-2019

Gjorde en ny model för att se om allt fungerade som det skulle, hade en liten bugg men löste den ganska snabbt. Sedan påbörjade jag att dokumentera med YARD.

Hur man använder YARD.

Vet inte hur mycket jag behöver dokumentera

Hur man skannar in alla filerna för YARD istället för att enbart ta en.

## 9-05-2019

Dokumentera baseclass

Hade lite problem med att få det bra och fungera helt, lite fel från min sida. 

Hur mycket är det som krävs för att uppfylla kraven?

Antar att det finns en heldel mer till YARD än vad jag använder det för.

## 10-05-2019

Blev klar med dokumenteringen och gjorde sedan i18n.

HUr man använder i18n.

vet ej

vet ej

## 13-05-2019

Började skriva mitt manus för min presentation, sedan ändrade jag frågeställning lite för, den var lite för stor. Den täckte ett ganska stort område så gjorde den mer specifik. 

Vej ej

vet ej

vet ej

## 14-05-2019

Fixade så att man inte kan SQL INJECTA, BÖRJADE KOLLA på metoder för att stoppa xss.

Mer om hur man kan stoppa sql-injection

vet ej

xss och sql injection

## 15-05-2019

Fixade så att man inte kan xss

Mer om hur man kan stoppa xss

slim magi

xss och sql injection

## 16-05-2019

Skrev på examensarbetet

fler metoder för att porta kod

vet ej

vet ej

## 17-05-2019

Skrev på manus

fler metoder för att porta kod

vet ej

vet ej