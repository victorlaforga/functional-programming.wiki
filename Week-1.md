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