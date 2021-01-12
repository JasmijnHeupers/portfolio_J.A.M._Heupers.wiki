# Persoonlijk Portfolio
Naam: Jasmijn Heupers <br/> 
Student nummer: 18081363 <br/> 
Course: Applied Data Science <br/> 
Project: OrthoEyes


# Inhoudsopgave
* [Datacamp Courses](#DataCamp)
* [Research Project](#Research)
  * [Task Definition](#Task)
  * [Evaluation](#RPEval)
  * [Conclusions](#Conclusions)
  * [Planning](#Planning)
* [Predictive Analytics](#Predictive)
  * [Selecting a model](#Selecting)
  * [Configuring a Model](#Configmodel)
  * [Training a Model](#Trainmodel)
  * [Evaluating a Model](#Evalmodel)
  * [Visualizing the outcome of a model](#Vismodel)
* [Domain Knowledgde](#Domain)
  * [Introduction of the subject field](#Introduction)
  * [Literature](#Literature)
  * [Explanation of terminology](#Explanation)
* [Data preprocessing](#Preprocessing)
  * [Data Exploration](#Exploration)
  * [Data Cleaning](#Cleaning)
  * [Data Preparation](#Preparation)
  * [Data Explanation](#Explanation)
  * [Data Visualization (exploratory)](#Exploratoryvis)
* [Communication](#Communication)
  * [Presentations](#Presentations)
  * [Writing Paper](#Paper) 
  * [Feedback](#Feedback)
* [Evaluation](#Evaluation)
  * [Own Contribution](#Contribution)
  * [Learning Objectives](#Learning)
  * [Group Project](#GroupProject)


## <a name="DataCamp"></a> DataCamp courses
<details><summary>DataCamp</summary>
Ik heb alle datacamp opdrachten zelf afgerond.

![](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/Afbeeldingen/datacamp.png)
![](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/Afbeeldingen/datacamp1.png)
![](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/Afbeeldingen/datacamp2.png)
![](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/Afbeeldingen/datacamp3.png)
</details>

## <a name="Research"></a> Research Project
### <a name="Task">
<details><summary>Task Definition</summary>

Om kosten en tijd te besparen bij een fysiotherapeut of orthopeed zou een eerste diagnose van een rotatorcuff injury al in de wachtkamer gemaakt kunnen worden. Dit zou gedaan kunnen worden door middel van video-opnames, waarna de computer bepaalt of er sprake is van een rotatorcuff injury of niet. In een eerdere uitvoering van dit project is het OR-ensemble bedacht. Dit OR-ensemble maakt op basis van sensordata een beslissing of iemand zo'n schouderblessure heeft of niet. 
Het doel van het project was het verder uitbreiden van het al eerder bedachte OR-ensemble. Dit moest uitgebreid worden door nieuwe, en betere, features toe te voegen aan het OR-ensemble. 

### Plan of attack 
Om in het begin een beetje op gang te komen, besloten wij een plan van aanpak te maken. 
Samen met Emma en Donna heb ik de eerste versie van de hoofdvragen en de deelvragen opgesteld. Uiteindelijk zijn de hoofd-en deelvragen door de gehele groep enigszins aangepast. De hoofd- en deelvragen waren als volgt:

![](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/Afbeeldingen/hoofd-en%20deelvragen.png)

In het Plan of Attack heb ik de hoofdstukken Introduction en Planning geschreven. 
[Klik hier](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/PDF/Plan%20of%20Attack.pdf) voor het Plan of Attack.

</details>

### <a name="RPEval">
<details><summary>Evaluation</summary>
Het door ons uitgevoerde project zou in een vervolg nog uitgebreid/aangepast kunnen worden door de volgende punten: <br/>
- De data dat in dit project is gebruikt is verzameld in verschillende studies, waarin niet 1 vast protocol is gevolgd. Het maken van 1 protocol en het daarna meten van nieuwe data zou ervoor zorgen dat er geen protocol wordt gemeten, maar daadwerkelijk de verschillen in armfunctie; <br/>
- De gebruikte dataset was erg klein, dit betekent dat er weinig data was om op te trainen. Meer data kan helpen om nog betere voorspellingen te maken; <br/>
- Wij hebben gewerkt met sensordata. In het geval dat dit in de praktijk wordt toegepast zou het nuttiger zijn om echt te werken met cameraopnames, waar dus geen sensoren voor nodig zijn. Er zal dus meer onderzoek nodig zijn om het OR-ensemble zo te kunnen gebruiken dat er geen sensoren aan te pas hoeven te komen. 

</details>

### <a name="Conclusions">
<details><summary>Conclusions</summary>
Het door ons gecreëerde OR-ensemble gaf goeie resultaten: vooral het onderscheiden van niet-patiënten was bijna perfect. Het onderscheiden van patiënten met een rotator cuff blessure van een andere schouderblessure ging minder goed. Ook bleek dat het Random Forest eigenlijk betere resultaten gaf dan ons OR-ensemble. Zie hieronder de afbeeldingen ter bevestiging. <br/>
<b> Patienten onderscheiden van niet-patiënten <b/><br/>

![](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/Afbeeldingen/1:234.png) <br/>

<b> Patienten met een rotatorcuff injury onderscheiden van patiënten zonder rotatorcuff injury <b/><br/>

![](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/Afbeeldingen/2:34.png) <br/>

De features waaruit het OR-ensemble bestaat zijn te zien in de volgende afbeelding: <br/>

![](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/Afbeeldingen/features.png)

</details>

### <a name="Planning">
<details><summary>Planning</summary>

Bij het schrijven van het Plan van Aanpak heb ik een globale planning gemaakt voor het gehele project. 
![](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/Afbeeldingen/planning.png) </br>
Daarnaast hebben wij een [trellobord](https://trello.com/b/qDsYp6bk/ortho-project) bijgehouden. Hierin zetten wij in het begin van de week de taken voor die week en verdeelden wij deze taken. Danny had hier de rol van scrummaster. Gedurende week werd het bord ge-update en aangevuld waar nodig. 
</details>

## <a name="Predictive"></a> Predictive Analytics

### <a name="Selecting">
<details><summary>Selecting a Model</summary>

Er zijn verschillende ensemble methodes vergeleken met het OR-ensemble om te controleren of het OR-ensemble daadwerkelijk de beste methode is. Aan de hand van [dit artikel](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/PDF/AdaBoost%20lit.pdf) heb ik besloten het model AdaBoost te testen. Bij het zoeken naar geschikte literatuur heb ik vooral gelet op het gebruik van ensemble methodes in de medische wereld. 

</details>

### <a name="Configmodel">
<details><summary>Configuring a Model</summary>

In [dit bestand](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/PDF/features%20overzicht.pdf) is de code gezien die ik heb geschreven om een experiment uit te voeren met een aantal gekozen features. De functies symmetrie, afstand, schouderhoogte, maxhoogte, hoek en beweging heb ik zelf geschreven. Deze code is nog redelijk aan het begin van het project gemaakt, deze code wordt dus in het eindproduct niet meer gebruikt. Het is door anderen uit de projectgroep overzichtelijker en efficiënter toegepast op de dataset. 

</details>

### <a name="Trainmodel">
<details><summary>Training a Model</summary>

Bij het trainen van het AdaBoost model heb ik de hyperparameters "learning rate" en "n_estimators" getuned. Om dit duidelijk inzichtelijk te maken heb ik deze geplot. Hiervoor heb ik [deze pythoncode](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/PDF/AdaBoost%20hyperparameter%20tuning.pdf) gebruikt. Deze code heb ik zelf geschreven. Aan de hand van deze code heb ik de volgende plots gemaakt. Aan de hand van deze plots heb ik de optimale learning rate en n_estimators gekozen. Voor beide hyperparameters heb ik verschillende combinaties van waarden geprobeerd.
Hieronder zijn afbeeldingen van de plots te zien, zoals deze ook in de appendix van de paper te zien zijn. 
Om er zeker van te zijn dat ik de beste waarde koos, heb ik rondom het hoogste punt de plot verfijnd, zodat ik preciezer kon zien wat de beste waarde van de piek was. 
Klik [hier](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/PDF/appendix%20adaboost%20.pdf) voor de plots die ik heb gemaakt, met de daarbij gekozen waardes voor de hyperparameters.


</details>

### <a name="Evalmodel">
<details><summary>Evaluating a Model</summary>

Ik heb [deze code](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/PDF/AdaBoost%20met%20boom.pdf) geschreven voor het trainen van de ensemble methode AdaBoost. Daarbij heb ik gebruik gemaakt stratified KFold als crossvalidation. In deze code heb ik ook de meest belangrijke features geprint en ook heb ik de bomen geprint. Aan de hand van de trainingsdata heb ik de beste instellingen voor de hyperparameters gekozen. Om de scores van AdaBoost te kunnen vergelijken heb ik [deze code](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/PDF/AdaBoost%20testen.pdf) geschreven waarin de testdata wordt getest op het getrainde model. De resultaten en de verschillen ten opzichte van het OR-ensemble heb ik beschreven in het hoofdstuk 5.1.2 van de paper en in de tabel van hoofdstuk 5. 
</details>

### <a name="Vismodel">
<details><summary>Visualizing the outcome of a Model</summary>

De volgende afbeelding laat de uitkomst zien van het AdaBoost model: ![](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/Afbeeldingen/plot%20adaboost.png) <br/>
Op de y-as is de classificatie te zien van de items en op de x-as het aantal items te zien. De roze lijn is de voorspelling van het model en de grijze punten zijn de daadwerkelijke classificaties. Het is dus te zien dat het AdaBoost model hier een goede voorspelling heeft gedaan. Slechts 1 punt is verkeerde geclassificeerd. <br/>
<br/>
Het AdaBoost model is opgebouwd uit verschillende kleine bomen. Om te kijken of het model wel logische beslissingen maakt heb ik de bomen laten printen. In de volgende afbeelding is 1 van de bomen te zien: ![](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/Afbeeldingen/Adaboost%20boom.png)
</details>

## <a name="Domain"></a> Domain Knowledge

### <a name="Introduction"> 
<details><summary>Introduction of the subject field</summary>

Rotator cuff blessures komen relatief vaak voor bij mensen boven de leeftijd van 60 en mensen die hun schouder(s) overbelasten bij hun werk of tijdens sporten. De diagnosestelling vraagt vaak het gebruik van dure en tijdrovende technieken. Door middel van machine learning algoritmes, zou een deel van de kosten en de tijd teruggeschroeft kunnen worden. Van groot belang bij het gebruik van machine learning in het medische veld, is de verklaarbaarheid van de uitkomst. Een arts zal nooit zomaar van een uitkomst uitgaan, als hij/zij niet kan achterhalen op basis van welke gegevens deze beslissing is gemaakt. 

</details>

### <a name="Literature"> 
<details><summary>Literature</summary>

Voor het literatuuronderzoek heb ik gezocht naar artikelen over het werken met sensordata van bewegingen en het diagnostiseren van sensordata. Ik heb de volgende nuttige artikelen gevonden:

<details><summary>Schouderprobleem detectie met behulp van de Kinect </summary>

[Zie artikel](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/PDF/Schouderprobleem%20detectie%20met%20behulp%20van%20de%20Kinect.pdf) <br/>
Dit artikel is van een onderzoek wat veel met ons project overeen heeft. Sinds het in het Nederlands is geschreven en in relatief makkelijk te begrijpen taal, was het voor mij een belangrijk artikel om meer begrip van de data te krijgen. 

</details>

<details><summary>Measurement of three dimensional shoulder movement patterns with an electromagnetic tracking device in patients with a frozen shoulder </summary>

[Zie artikel](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/PDF/Measurement%20of%20three%20dimensional%20shoulder%20movement%20patterns%20with%20an%20electromagnetic%20tracking%20device%20in%20patients%20with%20a%20frozen%20shoulder.pdf) <br/>
Dit artikel gaat over het vergelijken van mensen met en zonder schouderblessure. Ook hier is gebruik gemaakt van "flock of Birds". Dit artikel hebben wij mede gebruikt in de zoektocht naar alternatieve manieren om een schouderprobleem te herkennen, maar uiteindelijk bleek dit niet te passen binnen ons onderzoek. 
</details>

<details><summary>3D Analysis of Upper Limbs Motion during Rehabilitation Exercises Using the KinectTM Sensor:  Development, Laboratory Validation and Clinical Application </summary>

[Zie artikel](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/PDF/Analysis%20of%20Upper%20Limbs%20Motion.pdf)<br/>
Ook dit artikel gaat over het meten van 3D bewegingen door middel van een kinectcamera. Dit artikel leek in eerste instantie nuttig, omdat er hierdoor duidelijk gevisualiseerd kon worden wat de bewegingsrange van een testpersoon is. Deze bewegingsrange hebben wij uiteindelijk gevonden op een andere manier, dus niet zoals het in dit artikel is beschreven.
 
</details>

<details><summary>Classification of Walking Patterns in Parkinson’s Disease Patients Based on Inertial Sensor Data </summary>

[Zie artikel](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/PDF/Classification%20of%20Walking%20Patterns%20in%20Parkinson’s%20Disease%20Patients%20Based%20on%20Inertial%20Sensor%20Data.pdf)<br/>
Dit artikel gaat over het herkennen en classificeren van bepaalde afwijkingen van het lopen bij patiënten met de ziekte van Parkinson. In dit artikels een algoritme gebruikt die bepaalde kenmerken herkent en classificeert. In eerste instantie leek ene soortgelijk algoritme voor ons project ook nuttig, maar uiteindelijk bleek dit onnodig ingewikkeld en was het beter om bij het OR-ensemble te blijven. 

</details>

<details><summary>Classification of K-Pop Dance Movements Based on Skeleton Information Obtained by a Kinect Sensor </summary>

[Zie artikel](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/PDF/Classification%20of%20K-Pop%20Dance%20Movements%20Based%20on%20Skeleton%20Information%20Obtained%20by%20a%20Kinect%20Sensor.pdf) <br/>
Dit artikel gaat over het herkennen van bepaalde dansstijlen aan de had van sensordata, opgenomen door een kinectcamera. Dit onderzoek leek in eerste opzicht erg overeen te komen met de opzet van ons onderzoek, sinds er aan de hand van sensoropnames een classificatie gemaakt moet worden. Voor het onderzoeken en oriënteren van de data hebben we uit dit artikel wel wat inspiratie kunnen halen. Echter werd het al snel wat te ingewikkeld, omdat zij gebruik gingen maken van neurale netwerken.

</details>

<details><summary>Clinical Examination of the Rotator Cuff </summary>

[Zie artikel](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/PDF/Clinical%20Examination%20of%20the%20Rotator%20Cuff.pdf)<br/>
Dit artikel gaat over de diagnosestelling van een rotatorcuff injury. Dit artikel is voor mij erg belangrijk geweest voor het schrijven van de medical justificatie. Het was voor ons erg belangrijk om features te kiezen die medisch verklaarbaar zijn. Daarom heb ik gezocht naar medische literatuur waarin staat beschreven welke stappen een arts/fysiotherapeut neemt als er een rotator cuff minjury wordt vermoed. 

</details>

<details><summary>MR Image classification using adaboost for brain tumor type </summary>

[Zie artikel](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/PDF/AdaBoost%20lit.pdf)<br/>
Dit artikel gaat over het herkennen en classificeren van hersentumoren door middel van AdaBoost. Ik vond dit een heel nuttig artikel, omdat ik op zoek was naar literatuur waarin AdaBoost werd toegepast in de medische wereld. 
</details>

<details><summary>One-sided Classification for Interpretable Predictions </summary>

[Zie artikel](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/PDF/ortho.pdf) <br/>
Dit artikel is het artikel wat is geschreven door Jeroen Vuurens, Tony Andrioli en Erwin de Vlugt. Hierop is ons project gebaseerd. Omdat wij hier eigenlijk aan verder werken, hebben wij veel gehad aan de [comments](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/PDF/comments%20paper.pdf) die op deze paper zijn gegeven. Ik heb de paper en de comments nauwkeurig doorgelezen en met de groep hebben we besloten deze comments mee te nemen in ons project. Zo hebben wij de volgende punten in ons project verwerkt aan de hand van de comments: <br/>
- de hyperparameters van de ensemble methodes om goed tunen zodat deze goed vergeleken kunnen worden met het OR-ensemble; <br/>
- de medische verklaarbaarheid van de features goed onderbouwen, we hebben ervoor gezorgd dat de gekozen features het diagnoseproces van een arts nabootsen. <br/>
</details>
</details>

### <a name="Explanation">
<details><summary>Explanation of Terminology </summary>
<b> OR-ensemble:</b> Het OR-ensemble is een model wat bestaat uit allemaal losse modelletjes. In ons geval zijn dat allemaal one-sided logistiek regression modellen. Elke model beschrijft 1 bepaalde eigenschap. In ons geval beschrijft elk model 1 kenmerk waaraan een rotator cuff blessure mogelijk te herkennen is. Je zou de verschillende logistieke regressie modellen kunnen zien als allemaal artsen. Elke arts bekijkt een ander kenmerk van de blessure. Wanneer minstens 1 arts een rotator cuff injury herkent, dan zal deze persoon ook daadwerkelijk door het model gezien worden als iemand met een blessure. <br/>
<b> Ensemble method:</b> Het OR-ensemble is een voorbeeld van een ensemble method. Bij een ensemble method worden meerdere modellen samengevoegd tot een groter model. Er worden meerdere algoritmes samengevoegd om een betere voorspelling te kunnen maken. Andere voorbeelden van Ensemble Methods zijn: AdaBoost, random Forest, Bagging.<br/>
<b> Feature:</b> Een feature is een kenmerk op basis waarvan een model gemaakt kan worden. In ons geval is er per feature een logistieke regressie model gemaakt. Belangrijk bij het selecteren van features is dat de verschillende groepen te onderscheiden zijn en dat het verschil tussen de groepen niet een verschil in protocol is. <br/>
<b> Flock of Birds:</b> Flock of Birds is een manier om door middel van elektromagnetische straling beweging vast te leggen. De participanten krijgen hiervoor sensoren op hun lichaam geplakt. <br/>
<b> Interpretability:</b> Een erg belangrijk onderdeel van ons project is de verklaarbaarheid. Het model moet voor een arts doorzichtig zijn en mag dus geen black box zijn. <br/>
<b> Rotator cuff:</b> de rotator cuff is een groep spieren rondom de schouder. Bij een scheur in een van deze spieren wordt er gesproken Vane en rotator cuff injury. <br/> 
 
![](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/Afbeeldingen/rotator%20cuff.png) <br/>

In deze afbeelding is te zien uit welke spieren de rotator cuff bestaat en voor welke beweging welke spieren worden gebruikt.  

</details>

## <a name="Preprocessing"></a> Data Preprocessing

### <a name="Exploration">
<details><summary>Data Exploration</summary>

In het begin van het project heb ik een beetje geprobeerd grip te krijgen op de data. Op dat moment in het project waren er nog niet echt vaste taken verdeeld, dus ik ging aan de slag een beetje te onderzoeken. [Klik hier](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/PDF/Test%20jas%20.pdf) voor een notebook wat ik heb gemaakt om eerste mogelijke features te onderzoeken. Allereerst heb ik per patiëntgroep de waardes gehaald die ik nodig had. Achteraf bleek dit veel makkelijker en korter gedaan te kunnen worden, maar op dat moment had ik daar nog geen idee van. In dit bestand heb ik per patient het gemiddelde verschil in hoogte bepaald. Vervolgens heb ik dit gevisualiseerd, zodat ik kon bekijken of er een verschil was tussen de verschillende groepen. Er was een redelijk verschil te zien. Dit heeft geholpen om in een later stadium dit als mogelijke feature te gebruiken. Ook was dit handig om een eerste indruk te geven van in welke richting we een beetje konden zoeken wat betreft de features. <br/>
<br/>
Ook heb ik samen met Tim onderzoek gedaan naar de hyperparameter f(de factor) gedaan. We hebben uitgezocht wat er gebeurt bij een verhoging, verlaging van de waarde. 
</details>

### <a name="Cleaning">
<details><summary>Data Cleaning</summary>

Voor alle patiënten en oefeningen uit categorie 4 heb ik de ruis aan het begin en het eind van de oefening weggeknipt. Per oefening heb ik aan de hand van de animaties bepaald op welk frame de patient begint met de oefening en wanneer de patient klaar is met de oefening. Op deze mannier worden de features niet beïnvloed door de ruis in de oefeningen. [Klik hier](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/PDF/cleaning%20cat4.pdf) voor de tabel waarin te zien is tussen welke frames de oefeningen worden uitgevoerd. Emma en Donna hebben de overige categorieën gecleaned en Danny heeft ervoor gezorgd dat de frames daadwerkelijk worden weggeknipt.
</details>

### <a name="Preparation">
<details><summary>Data Preparation</summary>

Door andere groepsleden is de data van de verschillende groepen geschaald, zodat de waardes van de verschillende groepen binnen dezelfde range vallen. Ook kon op deze manier het verschil in lengte van de testpersonen weggenomen worden. Het schalen is gebaseerd op de lengte van de bovenarm. De gemiddelde lengte van de bovenarmen was op lengte 1 gezet. Het was mijn taak om te controleren of het schalen goed was gegaan. Hierbij heb ik gekeken naar de lengte van de onderarm en de verhouding tussen de lengte van de onderarm en de bovenarm. Allereerst viel het mij op dat de gemiddelde lengte van de bovenarm niet gelijk was aan 1. Dit kwam doordat er tijdens het cleanen data was weggeknipt, waardoor de gemiddelde lengte van de armen was veranderd. Door mijn bevinding heeft Danny de data opnieuw geschaald. Daarna heb ik gekeken naar de verhoudingen tussen de onderarm en de bovenarm. Doordat de sensoren over de huid glijden zijn de lengtes van de armdelen niet constant. Per frame heb ik de verhouding bekeken en vervolgens heb ik de minimale waarde en de maximale waarde van de verhouding bekeken. Ik heb een willekeurige steekproef van patiënten uit de verschillende categorieën bekeken of de minimale en maximale waardes acceptabel zijn. [Klik hier](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/PDF/valideren%20onderarm.pdf) voor de notebook wat ik heb gebruikt. Hierin kun je zien dat voor deze willekeurige patiënt, die de oefening AF uitvoert, de verhouding binnen acceptabele marges ligt.  

</details>

### <a name="Explanation">
<details><summary>Data Explanation</summary>

Gedurende het project waren wij het overzicht een beetje verloren wat betreft de features die wij hadden en de functies die wij daarvoor hadden gebruikt. Om een overzicht te maken heb ik [dit bestand](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/PDF/Functies%20en%20features.pdf) gemaakt waarin per feature een onderbouwing staat geschreven waarom deze nuttig is voor het project. Daarnaast heb ik kort beschreven wat elke gebruikte functie doet en welke functie voor welke feature is gebruikt. 
</details>

### <a name = "Exploratoryvis">
<details><summary>Data Visualization (exploratory)</summary>

Om te kijken of er een verschil in prestatie was tussen de verschillende categorieen heb ik voor een aantal features de verdeling gevisualiseerd. 
Zie hier een aantal voorbeelden:

[EL elleboogafstand](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/PDF/EL%20elleboogafstand.pdf): Hierin is te zien dat ik de afgelegde afstand van de elleboog over de x-as heb berekend, dit heb ik gedaan door de minimale x-as waarde van de maximale x-waarde af te halen. Vervolgens heb ik de linkerarm met de rechterarm vergeleken, waarna ik de minimale waarde van deze 2 heb genomen, ervanuitgaand dat de kleinste waarde hoort bij de geblesseerde arm. Al deze uitkomsten heb ik in geplot door middel van een scatterplot. Bij de scatterplot heb ik op de x-as de afgelegde afstand gezet en op de y-as de categorie. Aan de hand van deze plot was te zien of het nuttig is om de feature verder te onderzoeken. Ook is in de code te zien wat de scores zijn, waarbij er gevalideerd is door middel van stratified KFold.

[EL polsafstand](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/PDF/EL%20polsafstand.pdf): Deze is op dezelfde manier opgebouwd als EL elleboogafstand, alleen is de afgelegde afstand van de pols bepaald, in plaats van de elleboog. Daarnaast heb ik bij deze feature er ook nog voor gekozen om categorie 1,2 en 3 samen te voegen en deze te vergelijken met categorie 4. Dit zag er [zo](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/PDF/EL%20polsafstand%204%20onderscheiden.pdf) uit.

[EL schouderhoogte](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/PDF/EL%20schouderhoogte.pdf) en [AF schouderafstand](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/PDF/AF%20schouderafstand.pdf): Deze features zijn weer op dezelfde manier opgebouwd als EL elleboogstand, alleen is hier het verschil in hoogte (over de z-as) bepaald van de schouders. 

[AB schouder elleboog hoogte](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/PDF/AB%20schouder%20elleboog%20hoogte.pdf): In dit bestand is er gezocht naar een verband tussen de hoogte van de schouder bij de maximale ellebooghoogte. Een scatterplot met op de x-as de schouderhoogte en op de y-as de maximale ellebooghoogte laat weinig zien. Daarnaast is er een scatterplot gemaakt met op de y-as de categorie en op de x-as de schouderhoogte bij de maximale ellebooghoogte. Deze feature gaf niet al te beste scores.

[AB symmetrie ellebogen](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/PDF/AB%20Symmetrie%20ellebogen%201%20onderscheiden.pdf): In deze code is de symmetrie in de ellebogen bij de oefening AB onderzocht. Hierbij is er per frame het verschil van de z-waarde tussen links en rechts bepaald. Alle verschillen zijn bij elkaar opgeteld en gedeeld door het aantal frames. Op deze manier kunnen de patiënten met elkaar vergeleken worden. Bij deze code is categorie 1 vergeleken met de categorieën 2,3 en 4. Zo is er een scatterplot gemaakt met het gemiddelde verschil per frame. Op de x-as is dit gemiddelde verschil gezet en op de y-as de categorie (dus in dit geval categorie 1 of niet-categorie 1).

</details>

## <a name="Communication"></a> Communication
### <a name="Presentations">
<details><summary>Presentations</summary>

[Week 2](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/Powerpoints/OE%20w1.pptx): Samen met Donna heb ik de presentatie gehouden en de powerpoint gemaakt.\
[Week 8](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/Powerpoints/OE%20w8.pptx): Ik heb de presentatie gehouden en de powerpoint gemaakt.\
[Week 14](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/Powerpoints/OE%20w14.pptx): Ik heb de presentatie gehouden en de powerpoint gemaakt.
</details>



### <a name="Paper">
<details><summary> Writing Paper</summary>
Voor de paper heb ik aan de hieronder beschreven onderdelen gewerkt. Hiervoor heb ik de eerste versies geschreven, de overige groepsleden hebben waar nodig comments geplaatst ter verbetering.

<details><summary> Abstract</summary>
In dit hoofdstuk heb ik kort en bondig beschreven wat wij in het project hebben gedaan en wat de lezer van de paper kan verwachten.  
</details>

<details><summary> 3.1 Interpretability</summary>
In dit hoofdstuk heb ik beschreven waarom het van belang is dat het OR-ensemble een goed te interpreteren model moet zijn. 
</details>

<details><summary> 3.2.1 Medical justification </summary>
In dit hoofdstuk heb ik aan de hand van medische literatuur beschreven wat de medische onderbouwing is van features die in het model gebruikt kunnen worden. Hiervoor heb ik allereerst onderzocht welke stappen een arts neemt bij het stellen van de diagnose van een rotator cuff injury. Daarbij heb ik er op gelet dat deze diagnostiserende stappen omgezet zouden kunnen worden in een feature voor in het OR-ensemble. 
</details>

<details><summary> 5.1.2 AdaBoost</summary>
In dit hoofdstuk heb ik de werking van het AdaBoost model beschreven. Ook staat er beschreven wat de resultaten van de dataset zijn als AdaBoost hierop is toegepast.  
</details>

<details><summary> 6. Discussion</summary>
In de discussie heb ik beschreven wat de belangrijkste bevindingen van het project zijn en welke aspecten van het onderzoek een vertekend  beeld hebben kunnen geven van de uitkomst. Hier heb ik geschreven over de volgende onderdelen:<br/>
 - Verschillende protocollen tussen de verschillende groepen;<br/>  
 - De kleine dataset;<br/>  
 - De geforceerde precisie van 1; <br/> 
 - Het gebrek aan achtergrondinformatie van de testpersonen; <br/>
 - Het niet meenemen van de belangrijkheid van de features. 

Emma en Beau hebben de onderdelen Future research en Factor hierin geschreven.
</details>

<details><summary> 7. Conclusion</summary>
In de conclusie heb ik kort en helder beschreven wat het eindresultaat van het onderzoek was.
</details>

Daarnaast heb ik de door de andere projectleden geschreven stukken kritisch doorgelezen, en comments gezet waar nodig.
</details>

### <a name="Feedback">
<details><summary>Feedback</summary>
Hierin zijn afbeeldingen te vinden van de 360 graden feedback die we in het begin van het project hebben moeten invullen. 
<details><summary>Ontvangen feedback</summary>

![](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/Afbeeldingen/Ontvangen%20feedback.png)

</details>
<details><summary>Feedback aan Emma</summary>

![](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/Afbeeldingen/feedback%20aan%20emma.png)

</details>
<details><summary>Feedback aan Donna</summary>

![](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/Afbeeldingen/feedback%20aan%20donna.png)

</details>
<details><summary>Feedback aan Beau</summary>

![](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/Afbeeldingen/feedback%20aan%20beau.png)

</details>
<details><summary>Feedback aan Tim</summary>

![](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/Afbeeldingen/feedback%20aan%20tim.png)

</details>
<details><summary>Feedback aan Danny</summary>

![](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/Afbeeldingen/feedback%20aan%20danny.png)

</details>
<details><summary>Feedback aan mezelf</summary>

![](https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/blob/main/Afbeeldingen/feedback%20aan%20mezelf.png)

</details>
</details>

## <a name="Evaluation"></a> Evaluation
### <a name="Contribution">
<details><summary>Own Contribution</summary>
Wat betreft mijn eigen bijdrage, vind ik dat ik aan het gehele project net zoveel heb bijgedragen als de rest van de groep. Hoewel ik in het begin heel erg merkte dat ik voor dezelfde hoeveelheid werk meer tijd nodig had dan de anderen, heb ik dit wel kunnen compenseren door later in het project meer werk te doen en werk van anderen over te nemen. Bij het testen van de andere ensemble methodes heb ik vooral veel kunnen bijdragen door de andere projectleden hierin goed te ondersteunen. 
Hieronder zal ik 1 voorbeeld in STARR uitwerken. <br/> 
<b>S</b> Om te testen dat het OR-ensemble de beste ensemble methode is voor onze data, was het nodig om dit te vergelijken met andere ensemble methodes. <br/> 
<b>T</b> Het was mijn taak ook de ensemble methode AdaBoost te testen. <br/> 
<b>A</b> Allereerst heb ik in literatuur gezocht naar geschikte ensemblemethodes. Hierbij heb ik er vooral op gelet dat de techniek acceptabel is in de medische wereld. AdaBoost bleek een geschikte methode te zijn. Ik heb vervolgens de methode geïmplementeerd op onze dataset.  <br/> 
<b>R</b> Het heeft wel wat moeite gekost om de methode helemaal werkend te krijgen en er zaten in het begin nog wel eens wat kleine foutjes in. Uiteindelijk is het gelukt het model helemaal kloppend te krijgen en ook de bomen waaruit het model is opgebouwd waren geprint. Dit was voor ons een bevestiging dat het model werkt zoals het zou moeten werken. In eerste instantie hadden we nog niet gedacht aan het testen van het model. Ik heb toen zelf een stukje code geschreven waarmee het model getest kon worden. Andere groepsleden hebben toen deze code ook gebruikt (en deels omgeschreven) om andere ensemblemethodes mee te testen. <br/> 
<b>R</b> Achteraf bleek de werkwijze van de verschillende ensemblemethodes best veel op elkaar te lijken. Hoewel ik wel redelijk samen heb gewerkt met Tim, die het random Forest model heeft gemaakt, denk ik dat we veel efficiënter hadden kunnen werken door meer samen te werken. Uiteindelijk hebben we aan de hand van elkaar werk onze eigen codes aangepast. Als we dit direct met ons allen hadden gedaan, had het heel wat tijd bespaard. Uiteindelijk ben ik wel heel tevreden met mijn eigen bijdrage hier. Ik had een goed overzicht van wat er moest gebeuren en ik had een goed begrip van de data en de code. 
</details>

### <a name="Learning">
<details><summary>Learning Objectives</summary>
In dit project heb ik mijn kennis op verschillende gebieden kunnen ontwikkelen. Naast dat ik nog niet eerder zo lang en zo intensief aan 1 project heb, heb ik veel geleerd over hoe het is om zo nauw samen te werken met dezelfde mensen. Ik denk dat dit een goede voorbereiding zal zijn op mijn stage. <br/> 
Ik merkte al vroeg in het project dat ik best wel een achterstand had op het gebied van programmeerkennis. Ik heb direct geprobeerd dit in te halen door veel te werken aan de datadamp opdrachten en de tutorials op Jupyter notebooks. Door veel te oefenen, en veel vragen te stellen aan mijn groepsgenoten heb ik mij veel kunnen ontwikkelen op dit gebied. Waar ik in het begin nog vaak hulp moest inschakelen en nog redelijk wat feedback kreeg, lukte het me na verloop van tijd zelfstandig volledig werkende notebooks te maken.  <br/> 
Hieronder zal ik 1 voorbeeld in STARR uitwerken. <br/> 
<br/> 
<b>S</b> In het begin van het project was het nodig om op zoek te gaan naar nieuwe features <br/> 
<b>T</b> Ik had als specifieke taak, de opdracht om features te zoeken aan de hand van de EL oefening. <br/> 
<b>A</b> Ik ben begonnen met het analyseren van de animaties die gemaakt zijn van de sensordata. Aan de hand van deze animaties ging ik letten op de verschillen tussen mensen uit de patiëntgroep ten opzichte van mensen uit de controlegroep. Als ik een opvallend verschil had gevonden noteerde ik dit en maakte ik een plan om deze bevinding om te zetten in een stukje code waarna het gebruikt kon worden als feature. Omdat het zoeken naar features mij goed af ging, heb ik wat werk van de andere groepsgenoten overgenomen door mee te helpen zoeken naar features in de andere categorieën. <br/> 
<b>R</b> De code die ik had geschreven voor het maken van de nieuwe features werkte op zich zoals het zou moeten, maar ik had het niet heel efficiënt geprogrammeerd. Ik heb de andere groepsleden gevraagd mij te helpen met het logischer programmeren. Het resultaat was dat er een heleboel nieuwe features gemaakt waren, die toegevoegd konden worden aan het OR-ensemble en een verbetering voor dit ensemble zouden kunnen betekenen. <br/> 
<b>R</b> Aan de ene kant vond ik het wel heel frustrerend dat de codes die ik had geschreven voor het maken van de features verbeterd werd, maar als ik er nu op terugdenk heeft de feedback die ik daarop had gekregen mij heel veel bijgebracht over het efficiënter programmeren. Ook is het jammer dat we direct heel veel op zoek zijn gegaan naar heel veel features, zonder specifiek plan. Achteraf had het misschien beter geweest om eerst een plan te maken over de features die handig waren geweest en daarna deze op een efficiënte manier te maken. 
</details>

### <a name="GroupProject">
<details><summary>Group Project</summary>
De werksfeer binnen onze groep was erg goed. We konden serieus werken goed afwisselen met gezelligheid. Af en toe hadden we onze frustraties, maar iedereen voelde zich comfortabel genoeg om deze uit te spreken. <br/>
Hieronder zal ik 1 voorbeeld in STARR uitwerken. <br/>
<br/>
<b>S</b> In het begin van het project verliep de samenwerking nog niet helemaal zo soepel als zou moeten. Er bestond nog wat onduidelijkheid over het doel van het project en er waren in die tijd nog niet hele specifieke taken verdeeld. <br/> 
<b>T</b> In het begin was iedereen, dus ik zelf ook, niet met een specifieke taak bezig. Op dit moment van het project waren we nog niet dusdanig met het plannen bezig dat we de taken zo strict verdeelden. <br/> 
<b>A</b> In het begin was ik vooral bezig met het maken van de datacamp opdrachten, literatuuronderzoek doen en een beetje de data onderzoeken door middel van jupyter notebooks. <br/> 
<b>R</b> Het resultaat hiervan was dat ik wel netjes alle opdrachten van datacamp heb kunnen afmaken, maar we hebben de tijd helaas niet zo nuttig besteed als had gekund. Het resulteerde erin dat er in het begin wat frustraties en onenigheden waren, omdat we niet 1 doel voor ogen hadden met ons allen. Bij mij persoonlijk zorgde het er ook voor dat ik gestresst en onzeker werd doordat ik het gevoel had dat we totaal niet aan het opschieten waren met het project. <br/> 
<b>R</b> Als ik er nu op terugdenk, vind ik dat we al veel eerder in het project specifieker te werk hadden moeten gaan wat betreft het plannen en het verdelen van de taken. Aan de andere kant was het voor mijzelf ook wel weer fijn dat ik rustig de tijd heb gehad om me te oriënteren op het project. 
</details>




