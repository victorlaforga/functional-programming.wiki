

## Maandag
Op maandag zijn we de week begonnen met een gastcollege van de klant genaamd Rik Herder. Hij is een
tentoonstelling maker voor het Nationaal Museum van Worldcultures. We moeten met een concept komen waarbij we de data visualiseren in een (interactieve) data visualisatie. Een van de vereisten voor het project is dat het product in een echte compositie moet worden tentoon gesteld (niet alleen een digitaal product. 

### Concept
Voor het concept hadden we de keuze om een applicatie te maken voor Rik, of iets met geo locaties te doen. Ik heb ervoor gekozen om voor Rik aan de slag te gaan omdat ik persoonlijk vond dat geo locaties iets algemeens is, en ik wou me meer focussen op een bepaalde categorie.

Ik begon met het zoeken naar objecten die interessant waren om te bekijken voor meerdere of een specifieke doelgroep.

Mijn concept heet _**War&WeaponTreasures**_. Ik wil de gebruiker de verschillende lengte's van de objecten tonen en het vergelijken met objecten waar we dagelijks mee te maken hebben om een goed beeld ervan te krijgen. Ik ga hierbij 3 verschillende categorieën gebruiken: **_wapens, vechten and oorlog_**.

![](https://user-images.githubusercontent.com/37700441/68128160-7b54da80-ff17-11e9-8bd5-fde5f8dffdb2.png)

## Dinsdag
Afgelopen nacht heb ik een halve dienst gewerkt. Hierdoor heb ik de ochtend gemist. Ik heb aan me queries gewerkt. Uiteindelijk heb ik een query geschreven die meerdere data ophaalt en ook oa. de lengte van elk object in mijn selectie. 

```javascript
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>

SELECT ?lengte ?cho ?place ?placeRegio ?placeRegioName ?title ?pic WHERE {
?cho edm:isRelatedTo <https://hdl.handle.net/20.500.11840/termmaster2091> .
?cho dct:spatial ?place .
?cho dc:title ?title .
?cho edm:isShownBy ?pic .
?place skos:broader ?placeRegio .
?placeRegio skos:prefLabel ?placeRegioName .
  ?cho dct:extent ?lengte.
}
```

Deze query haalt de volgende data op:

```javascript
{

place: "",
title: "",
pic: "",
placeRegio: "",
placeRegioName: "",
lengte: "",

}
```

**Onderwerp**

Ik wil gaan kijken naar Oorlog & Wapen vindingen omdat dit een erg breed begrip is waar veel doelgroepen iets mee kunnen. Hier binnen kan je als gebruiker ook door selecteren op objecten die je zelf wilt vinden. Deze feedback heb ik gekregen van Rik. Door meerdere filters toe te passen kunnen meerdere doelgroepen hun filters zelf bepalen. Zo kunnen bijvoorbeeld kinderen hier ook aan deelnemen. Hij vond het een tof concept om er verder mee te werken. 

In de middag heb ik me bezig gehouden met het filteren van de data. Veel maten/lengte's van objecten staan anders geformuleerd dus hiervoor moet ik een formule voor schrijven om uiteindelijk alleen de lengte uit de data te halen. 

## Woensdag
Vandaag heb ik de data opgehaald vanuit de database. Ik heb eerst de data gefetchd omdat we dit in het vorig project ook hadden gedaan_(frontend-applications)_. Ik haal de data op en die zet ik vervolgens om in een JSON formaat. Vanuit hier vond ik het lastig om de data buiten de functie te gebruiken. In React ging dit veel makkelijker door middel van props, met javascript kon dat helaas niet waardoor ik naar een oplossing moest zoeken om een globale variabele aan te maken met de data. Vervolgens heb ik samen met Martijn een functie geschreven die ervoor zorgde dat ik de data wel in een nieuwe functie kon meegeven vanuit de runQuery functie. Maar dat was niet ideaal waardoor ik toch voor een ander oplossing heb gekozen.

```javascript
const url = "https://api.data.netwerkdigitaalerfgoed.nl/datasets/ivo/NMVW/services/NMVW-16/sparql"


const runQuery = (url, query) => {
    // Call the url with the query attached, output data
    fetch(url + "?query=" + encodeURIComponent(query) + "&format=json")
      .then(res => res.json())
      .then(json => {
        const dataArray = (json.results.bindings); 
      });
  };
```
De vervangende oplossing was om de data van me query te downloaden en omzetten in een js bestand. Dit bestand heb ik in me project gezet en er een variabele aan mee gegeven die ik 'data' genoemd.

```javascript
const dataArray = data.results.bindings;
```

```javascript
const data = {
  "head": {
    "link": [],
    "vars": [
      "lengte",
      "cho",
      "place",
      "placeRegio",
      "placeRegioName",
      "title",
      "pic"
    ]
  },
  "results": {
    "distinct": false,
    "ordered": true,
    "bindings": [
      {
        "lengte": {
          "type": "literal",
          "value": "l 159 x br 5 x h 3.2 cm"
        },
        "cho": {....
```

## Donderdag

Afgelopen nacht heb ik weer gewerkt waardoor ik deze dag niet naar de les kon. Ik heb een beetje thuis gewerkt en geprobeerd me data op te schonen en hiermee te spelen. Het was nieuw voor mij en ik moet zeggen dat ik het wel pittig vond. Het probleem waar ik tegen aanliep was dat ik niet alle objecten in een keer kon selecteren. Ik kon bijvoorbeeld wel 1 object aanpassen dmv lengtObj[15], maar niet alle objecten tegelijk. Het is me uiteindelijk wel gelukt na wat onderzoek en proberen door de volgende code te implementeren:
```javascript
lengthObjects.map(function(sizeObj) {
		console.log(sizeobj)
	}
```

Hierdoor map ik door alle lengtes en geef ik die weer in me console.log.


## Vrijdag

Vandaag zijn de check-ups. Ik ben vandaag verder gegaan met het data opschonen en een paar dingetjes zijn gelukt. Ik liep wel tegen een nieuw probleem aan. In de functie hieronder wil ik alle _**x's**_ verwijderen (en dus vervangen voor een lege string) als het object een string is. Bij de regel die gecomment, kwam ik niet verder. De eerste x werd alleen vervangen in de string, niet allemaal. Hier liep ik dus vast en ik kon niet plaatsen waar het aan lag. Op een gegeven moment heb ik het in een regex expressie gezet, en dit loste het probleem op; alle x's werden vervangen voor een lege string.

```javascript
lengthObjects.map(function(sizeObj) {
	
	if(sizeObj && typeof sizeObj === "string") {
		
		// sizeObj = sizeObj.replace('x', "");
                   sizeObj = sizeObj.replace(/x/g, "");
}
}
```