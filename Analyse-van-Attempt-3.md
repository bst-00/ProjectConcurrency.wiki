In dit artikel wordt Attempt 3 onder de loep genomen. Hopelijk vallen er logische conclusies uit te trekken waarop we kunnen verbeteren. 

# De opdrachtomschrijving
Het scenario wat we simuleren speelt zich af in een bibliotheek. In die bibliotheek heb je medewerkers en klanten. Je hebt ook twee "tafels", één waar klanten boeken kunnen afhalen (de afhaaltafel) en één waar klanten de gelezen boeken weer kunnen terugbrengen (de terugbrengtafel). 
De medewerkers (clerks) brengen continu boeken naar de afhaaltafel voor de klanten, en vervolgens gaan ze naar de terugbrengtafel om teruggeleverde boeken weer in de kast te zetten. De clerks doen dit allemaal precies één keer, dus één keer halen ze boeken uit de kast en één keer zetten ze boeken weer terug. Daarna zit de werkdag erop en gaan ze naar huis. Hadden wij maar zo'n korte werkdag...
De klanten doen iets vergelijkbaars. Ze pakken een boek, lezen het voor een poosje, leggen het terug op de terugbrengtafel en peren hem naar huis.

Tot zover de theorie...

# De lege code 
Je hebt hier drie bestanden:
* Program.cs
* Customer.cs
* Clerk.cs

Dit volgt de logica van meeste C# programma's, waarin Program.cs de plek is waarin alles gebeurt en waar de `main`-functie zich bevindt, en Customer.cs en Clerk.cs zijn bestanden met alleen de gelijknamige classes inclusief hun functies.

# Program.cs
Goed, dit is dus het aanstuurpunt van het hele feest. Er zijn een paar stukken die wij niet mogen aanpassen en een paar stukken die we wel moeten aanpassen. De stukken die we niet mogen aanpassen zijn bepalend voor het verloop van het scenario.

Laten we kijken hoe de class `Program` eruit ziet zoals we die leeg opgeleverd hebben gekregen van de docent

## Eigenschappen van de `Program` class
We zien een paar variabelen om mee te beginnen. Eerst zien we een `public static int n_threads` met de waarde `1000`. Dit is de maximale hoeveelheid threads die aangemaakt kan worden door het programma. Waar die threads precies voor gebruikt worden, zien we later. 


We zien een aantal strings voor de naam en studentnummer. Niet veel spannends.


Vervolgens zien we `public static int n_books` en `public static int n_customers` die beiden de waarde van `n_threads` overnemen. **Er zijn dus net zoveel books en net zoveel customers als dat er threads zijn.**


Daarna zien we twee readonly lists, namelijk `public static readonly Clerk[] clerks` en `public static readonly Customer[] customers`. Deze worden geïnitialiseerd als lijsten met de lengte gelijk aan `n_threads`. **Er zijn dus net zoveel clerks en net zoveel customers als threads**. 


Daarna worden nog twee LinkedLists gemaakt, namelijk `public static LinkedList<Book> counter` en `public static LinkedList<Book> dropoff`. Dit zijn dus de afhaaltafel en de terugbrengtafel. 

> Wat precies is een LinkedList? Dat is een lijst die niet gebruik maakt van een index. In plaats daarvan zijn alle elementen in de lijst verbonden aan elkaar, dus het eerste element verwijst naar de volgende, de middelste elementen hebben een verwijzing naar het element ervoor en erna, en het laatste element verwijst alleen naar de vorige. Het voordeel hiervan is dat het aanzienlijk efficiënter is wanneer je continu elementen toevoegt of verwijdert in de lijst, omdat alle elementen niet hoeven worden verschoven zoals met een normale List wel het geval is. Je kunt dus ook niet "Linkedlist[3]" doen bijvoorbeeld, want die index bestaat niet.


## Omschrijving `Main` functie
Het begint met een gezellige print statement die vertelt dat het programma aftrapt. 

Vervolgens roept het de functie `InitLibrary()` aan.

Daarna `InitClerks()`

Daarna `Clerk.initRecords(dropoff)` met als argument `dropoff`. Onthoud, `dropoff` is die LinkedList van het type `Book`, de afhaaltafel. 

Daarna wordt `dropoff` leeggemaakt, doormiddel van `dropoff.Clear()`. 

Daarna komt de functie `StartClerks()`.

En daarna `StartCustomers()`.

De `Main` functie sluit af door te printen hoeveel boeken er nog over zijn in de bibliotheek. Dat zou moeten gebeuren middels `Clerk.checkBookInInventory())`. 
