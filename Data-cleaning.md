## Toegang tot de dataset

Door het JSON bestand in een javascript bestand te zetten en de dataset te koppelen aan een variable kan er met de dataset worden gecommuniceerd, zonder te fetchen of een server op te hoeven zetten. Thanks to Robert 👍 

![Fake data](https://github.com/SimonPlanje/functional-programming/blob/main/week-1/images/fake_data_js.PNG)

## Eerste kolom 😅💦



Ik begon met alle niet ingevulde velden te herkennen en deze een waarde te geven, zodat deze allemaal overeen komen. Ook zijn er soms streepjes ingevuld en ook deze worden getackeld, omdat ik met deze functie alles onder de 2 tekens omzet naar "GEENVOORKEUR"

```javascript

const deData = data;
console.log(data);

//fix empty strings
let dataList = fillEmptyStrings(deData);

//function for fixen empty strings
function fillEmptyStrings(data){
    let cleanData = [];

    data.forEach(function(value){
        if(value.politiekeVoorkeur.length < 2){
            cleanData.push("GEENVOORKEUR");
        }else{
            cleanData.push(value.politiekeVoorkeur);
        }
    })
    console.log("dit is de nieuwe array", cleanData)
    return cleanData
}  

```
![Clean data console output](https://github.com/SimonPlanje/functional-programming/blob/main/week-1/images/cleandata.PNG)

Toen dacht ik dat het slim was om hier de waardes van de kolom meteen om te zetten naar uppercase zodat er geen verschil meer kan zitten in kleine- en hoofdletters...

```js
        else{
            cleanData.push(value.politiekeVoorkeur.toUpperCase());
        }
```  

Maar het leek mij uiteindelijk toch verstandiger om ook hier een kleine functie van te schrijven zodat ik deze ook kan hergebruiken voor andere kolommen en zo blijven de stappen leesbaarder en overzichelijker.

```js
function bringAllToUpper(data){
    let dataUpperCase = [];
    data.map(function(value){
        dataUpperCase.push(value.toUpperCase())
    })
    return dataUpperCase;
}
```
![data to capital letters output](https://github.com/SimonPlanje/functional-programming/blob/main/week-1/images/capitaldata.PNG)



