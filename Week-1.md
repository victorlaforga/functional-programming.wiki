# Wiki is momenteel NL/ENG. Uiteindelijk wordt alles ENG !!

## Monday
On monday we started the week off with a short guest lecture with the client named Rik Herder. He is an 
exhibition maker for the National Museum of Worldcultures. We have to come up with a concept where we visualize the data in a (interactive) data visualization. One of the requirements for the project is that the product should be realistic to show in a real exposition (not only a digital product). 

### Concept
For the concept we had the choice to make an application for Rik, or do something with Geo locations. I chose to make a concept for Rik because in my opinion geo location is already a variable which is very general. 

First I started off searching for objects that were interesting to watch and interact.

My concept is called _**War&WeaponTreasures**_. I want the user to see the different lengths of the objects, and compare it with objects that we use or see daily. I'm gonna use 3 different categories: **_weapons, fight and war_**.

![](https://user-images.githubusercontent.com/37700441/68128160-7b54da80-ff17-11e9-8bd5-fde5f8dffdb2.png)

## Dinsdag
Afgelopen nacht heb ik een halve dienst gewerkt. Hierdoor heb ik de ochtend gemist. Ik heb aan me queries gewerkt. Uiteindelijk heb ik een query geschreven die meerdere data ophaalt en ook oa. de lengte van elk object in mijn selectie. 

```PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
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

```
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

```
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

```
const dataArray = data.results.bindings;
```

```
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
```
lengthObjects.map(function(sizeObj) {
		console.log(sizeobj)
	}
```

Hierdoor map ik door alle lengtes en geef ik die weer in me console.log.


## Vrijdag

Vandaag zijn de check-ups. Ik ben vandaag verder gegaan met het data opschonen en een paar dingetjes zijn gelukt. Ik liep wel tegen een nieuw probleem aan. In de functie hieronder wil ik alle _**x's**_ verwijderen (en dus vervangen voor een lege string) als het object een string is. Bij de regel die gecomment, kwam ik niet verder. De eerste x werd alleen vervangen in de string, niet allemaal. Hier liep ik dus vast en ik kon niet plaatsen waar het aan lag. Op een gegeven moment heb ik het in een regex expressie gezet, en dit loste het probleem op; alle x's werden vervangen voor een lege string.

```
lengthObjects.map(function(sizeObj) {
	
	if(sizeObj && typeof sizeObj === "string") {
		
		// sizeObj = sizeObj.replace('x', "");
                   sizeObj = sizeObj.replace(/x/g, "");
}
}
```