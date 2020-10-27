# Debriefing

## De opdrachtgever  
De Volkskrant wordt gezien als een kwaliteitskrant, samen met de Trouw en het NRC handelsblad. Sinds 2009 kwam er meer aandacht voor kunste en lifestyle in de kranten artikelen en de opmaak van de krant werd gericht op het aantrekken van jongere lezers. De krant is tot 1990 een linkse krant geweest maar later is de krant meer naar rechts opgeschoven. Ze hebben een objectieve kijk op politieke zaken en leunen niet alleen naar de rechtse of linkse kant zoals veel concurrenten dat wel doen.

## De opdracht  
het Datalab van de Volkskrant heeft ons meerdere datasets voorgeschoteld die gaan over "auto's in de stad", de datasets bevatten vooral data over de parkeerplaatsen door heel Nederland. Dit is een nu nog een breed begrip en de datasets bevatten veel data waar, op het eerste oog, nog weinig uit te halen valt.  

Voor ons de uitdaging om uit deze verschillende datasets interessante relaties te vinden. Door de datasets door te spitten, en zelf nieuwsgierig te worden over de gemeten data, kunnen er leuke en boeiende hypotheses worden opgesteld. Het is de bedoeling om deze bevindingen te documenteren en vooral visualiseren zodat een journalist van de Volksrant hier eventueel een artikel over zou kunnen gaan schrijven. Het visualiseren wordt een interactieve datavisualisatie op een zelf gebouwde website aan de hand van HTML, CSS en Javascript. De visualisatie verteld een verhaal die de gevonden bevinding uit de datasets duidelijk maakt.  

De volkskrant heeft sinds 2004 al een interactieve webpagina en maken daar de dag vandaag dit soort interactieve visualisaties:  
![Example Volkskrant datavis](https://github.com/SimonPlanje/functional-programming/blob/main/images/volkskrant_example.PNG)  
[Volkskrant datavisualisaties](https://www.volkskrant.nl/nieuws-achtergrond/corona-wereldwijd-cijfers-over-het-coronavirus-in-alle-landen-op-een-rij~b14e8079/)

## Leuke verbanden en relaties in de RDW Datasets

* ### Invaliden parkeerplekken per stad
  
Er is een overzicht van het aantal parkeerplekken en of hier een optie is voor invaliden om te parkeren.  
Ook de capiciteit wordt in deze dataset weergegeven:  
https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-SPECIFICATIES-PARKEERGEBIED/b3us-f26s

* ### Welke steden zijn het meest betaalbaar om te parkeren tijdens feestdagen/koopzondagen? Welke wijken het minst af van het standaardtarief op deze feestelijke dagen?

https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-SPECIALE-DAG/hpi4-mynq  
In deze dataset wordt aangegeven in welke steden er alternatieve tarieven zijn voor op feestdagen en koopzondagen.

* ### Waar zou je het best kunnen parkeren als je niet zeker weet hoelang je er gaat staan en niet weet wanneer je de parkeergarage weer gaat veralten? (bijv midden in de nacht)

https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-PARKING-OPEN/figd-gux7  
In deze dataset staat of de parkeerplekken het hele jaar open zijn en of je er altijd weer uit kan rijden, ook tijdens gesloten uren. 

* ### Is er een relatie tussen de veel voorkomende parkeermethodes per stad en de hoeveelheid oude mensen per stad/ ontwikkeling van de stad/ parkeerdrukte. 
* ### Heeft de simpelheid van het betalen bij parkeerautomaten invloed op het parkeergedrag van de stad, parkeren er bijv meer mensen in een stad als het betalen makkelijker gaat.  
Voor deze vraag moet er worden onderzocht hoe mensen het het makkelijkst vinden om te betalen bij een parkeerautomaat. En waar het dus makkelijk is om te betalen. Zit hier nog verschil in per stad?  
https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-BETAALMETHODE-GEBIED/r3rs-ibz5  

### Hoeveel plek is er per parkeerplaats. Welke stad zou je het best een megafeest kunnen houden en allemaal met de auto vanaf buitenaf komen?  
Dataset over capaciteit van de parkeerplaatsen:
https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-SPECIFICATIES-PARKEERGEBIED/b3us-f26s

### Is er een relatie tussen de criminaliteit van een stad en het parkeergedrag van de bewoners?
* #### Subvraag 1: zijn er meer garages in steden waar meer criminaliteit is?
* #### Subvraag 2: In welke steden is het meest criminaliteit?
* #### Subvraag 3: In welke steden kan er het meest op straat worden geparkeerd?

## Eindkeuze onderzoeksvraag  

### Waar kan je het best parkeren om vanaf de parkeerplaats te gaan wandelen/hardlopen?  
#### Subvragen  
* Waar lopen de wandelroutes door Nederland?
* Welke parkeerplaatsen liggen dichtbij wandelroutes?
* Bij welke parkeerplaatsen moet je betalen tijdens het wandelen?

### visualisatie
Het idee voor de visualisatie is een geografische kaart waar een locatie kan worden ingevuld. Op basis van deze ingevulde locatie worden de beste parkeerplaatsen ingeladen en de daarbij horende wandelroute. Ook kan er worden gefilterd op of de parkeerplaats betaald of niet mag zijn. (ook zou de bezetting van de parkeerplaats erbij kunnen om aan te geven of er vaak plek is of niet)