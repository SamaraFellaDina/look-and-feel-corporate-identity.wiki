## Wat is er besproken tijdens deze sprint review?
Net zoals sprint 2 en 3 is er een sprint review opgezet om even een momentje van reflectie te krijgen. Wij als studenten zijn natuurlijk nog geen professials op het gebied van frontend en design. Alle feedback die we krijgen kunnen wij weer integreren in onze website of het biedt als een reflectie op onszelf as beginnende frontenders. Tijdens deze sprint review zijn er verschillende onderwerpen aan bod gekomen. Zo stond toegankelijkheid en het testen van je website hoog op het lijstje. 

### Feedback
#### Feedback opdrachtgever 

**Toegankelijkheid**:
We hebben een aantal positieve feedbackpunten teruggekregen van Lars vanuit onze opdrachtgever Funda. Zo vond hij het erg goed dat we veel de focus hadden gelegd op toegankelijkheid. Zo hadden we bijvoorbeeld nagedacht over hoe het kleurcontrast verbeterd kon worden in een nieuwe site. Wij waren er namelijk aan de hand van de toegankelijksheidstesten van de client website achter gekomen dat de kleuren binnen de site niet volledig toegankelijk waren. Zo had oranje bijvoorbeeld niet een goed contrast met wit en daarom hebben we deze kleur aangepast naar een secundaire kleur binnen het kleurpallet van de Funda living styleguide. Tijdens het presenteren kwamen we ineens op het onderwerp 'ouderen' en hoe bepaalde functies voor hen niet zo duidelijk zouden kunnen zijn. Zodoende hebben wij vanuit onszelf aangegeven dat het wellicht een goed idee is om een meer simplistisch design te bedenken, waarbij allerlei verschillende soorten mensen (denk hierbij bijvoorbeeld aan laaggeletterden, ouderen, zwakbegaafden, etc) kunnen navigeren op je website. Een manier om te testen of je website begaanbaar is, zou het wellicht een idee zijn om in je omgeving mensen je site te laten gebruiken (kwalitatief onderzoek). Doordat je het laat testen door echte mensen buiten het project vind je misschien bepaalde problemen die je zelf niet had herkend. Een goede afsluiter voor het kopje toegankelijkheid is dat Lars benadrukte dat je bij toegankelijk eigenlijk zo veel mogelijk naar de 100% wil gaan.  

Je zou kunnen zeggen dat dit het hoofdthema was van de sprint review. 
- toegankelijkheid --> misschien testen op een daadwerkelijke gebruiker?
- ook goed dat we ons houden aan de styleguide en dat we rekening houden met de toegankelijkheid --> zorg ervoor dat je richting de 100% komt!!
- goed dat het consistent is mbt logo en kleuren website. Hij gaat hier zelfs naar kijken voor de echte Funda website.
- goed om te zien dat we een eigen interpretatie hebben mbt tot design en niet alleen kijken naar hoe het er op de echte website uitziet. Niet blijven hangen op een idee met wat er nou van je verwacht wordt.
- goed dat we de feedback van de vorige keer hebben gewerkt
- hoe snel laadt je website? Onderzoek dit. Inspecteren --> performance tab (prestaties). Kijk op Google of YouTube. 
- houd de code zo kort mogelijk om het testen ook makkelijker te maken. Gebruik clean code, ook met dry bijvoorbeeld en maak je code gestructureerd.

##### Algemene feedback?
Ee algemeen puntje vanuit Lars was dat hij het goed vond dat we de feedback van de vorige sprints hadden verwerkt in onze site. Ook vond hij het sterk van ons dat wij ons wilden differentieren van de daadwerkelijke Funda site. Het is goed om een creatief idee in te brengen, om nieuwe inzichten op te doen. Hij kreeg verder ook zelfs een klein kritiekpuntje van ons, namelijk dat een bepaalde logo van Funda niet de goede huisstijlkleuren bevat. Hier zal Lars naar gaan kijken voor de daadwerkelijke Funda site. Wij zijn er benieuwd naar hoe dit zal verlopen. Lars had tevens nog een vraag, namelijk: 'waarom zijn jullie begonnen met het schrijven van een volledig nieuwe code?' en wij gaven als antwoord dat we vanuit de opleiding aangespoord worden om steeds opnieuw te beginnen met coderen. Je leert namelijk steeds nieuwe dingen en inzichten en deze kun je dan implementeren in nieuwe, schone code.

#### Feedback klasgenoten
Wij kregen de volgende vraag van een klasgenoot, namelijk: 'is er een stukje code waar je het meest trots op bent?' Dit is een erg interessante vraag, omdat je echt positief gaat nadenken over je code. In plaats van dat je misschien in een negatieve spiraal beland waarin je in gaat op de dingen die niet goed gaan. Wanneer je trots bent op iets wat je gemaakt hebt en je reflecteert hierop inspireer je jezelf misschien om weer verder te gaan op een positieve manier. Hieronder zal per persoon beschreven staan wat iedereen goed vond aan zijn of haar geschreven code.

### Sascha
Ik ben het meest trots op de code die ik gemaakt heb om een grid te maken. Uiteindelijk hebben we alles samengevoegd, maar deze code had ik wel gecommit. Ik vind een grid maken erg lastig en toen het lukte was ik erg tevreden.
```
  display: grid; 
    grid-gap: .5rem;
    grid-template-columns: 1fr 1fr;
    grid-template-rows: 1fr 1fr;
    grid-template-areas: 
    "header header"
    "aside main"
    "footer footer";
    }

    aside{
        grid-area: aside; 
        background-color: black;
    }
    header{
        grid-area: header;
    }
    main{
        grid-area: main;
    }
    footer{
        grid-area: footer;
    }
```
### Nadira
### Jasper
### Riley
### Sammy
Wat een leuke vraag eigenlijk, zo heb ik er nog niet naar gekeken. Ik heb tijdens maken van deze site aan de header en de footer gewerkt en gekeken hoe ik deze op een goede manier toepas. Ikzelf vind het heel vet dat ik de header heb kunnen maken. Ik wil eigenlijk in de volgende sprint proberen een hamburger menu te maken door middel van Javascript. Hiervoor heb ik eigenlijk geen ervaring, maar ik sta er voor open om er meer van te leren. Ik vond het vooral lastig om de hyperlinks goed te plaatsen, maar na wat traantjes en moeite is dat eindelijk gelukt.

css
.nav-list-right,
.nav-list-left {
  margin-block-start: 0;
  margin-block-end: 0;
  padding-inline-start: 2em;
  gap: 1.3em;
}
```

.hamburger,
.nav-list-right,
.nav-list-left {
  height: auto;
  width: auto;
  background: none;
  color: var(--primairy-color-2);

  text-align: center;
  cursor: pointer;
  font-size: 0.8em;
  display: flex;
  justify-content: center;
```


- misschien nog vragen of iemand issues kan geven??
 
***


## Wat is onze persoonlijke ervaring van de sprint review? Wat haal je eruit voor jezelf (misschien feedback naar jezelf toe)?

### Sascha
Ik heb de sprint review erg positief ervaren. Wij hebben nieuwe elementen en onderwerpen gepresenteerd waarna we eigenlijk de conformatie kregen van Lars dat we op het goede pad zaten. Ik heb onder andere veel ingebracht met betrekking tot het design, dus om te horen dat wat ik heb gemaakt een goede interpretatie is van het maken van de nieuwe site is erg fijn. Ik weet dan dat wat ik maak redelijk goed is en zodoende kan ik verder werken.
### Nadira
### Jasper
### Riley
### Sammy
Ik ben blij met hoe de sprint review is verlopen. Ik had voor de gemakkelijkheid ook een miro bord gemaakt, zodat je al het werk kan zien wat we hebben gemaakt. Het is wel belangrijk bij de volgende sprint misschien meer feedback van buitenaf komt en er naar een gebruiker word gekeken die het kan hebben over de flow van de site. Daarnaast vind ik het goed als de issues van de vorige sprints word geanalyseerd. 
#### Wat neem je mee voor de volgende sprint
* Meer feedback vragen van de omgeving
  * Wat vind jij van de interface?
  * Vind je dat de website egaal eruitziet?
  * En natuurlijk om issues vragen, om zo een clean code te krijgen
* Neem alle feedback mee van alle sprints en kijk of deze van toepassing zijn voor je huidige code
  * Zet het in je project board en geef ze een duidelijk label 
  * Wanneer nodig, omschrijf ze in je wiki 
* Maak je eigen idee van de user stories, je hoeft niet te blijven hangen in de huidige interface.
* Verdiep meer in clean code en pas de dry methode goed toe