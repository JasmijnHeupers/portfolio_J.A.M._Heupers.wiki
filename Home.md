# Persoonlijk Portfolio
Naam: Jasmijn Heupers   
Student nummer: 18081363  

## Research project
### Task definition
///

Met de volgende hoofdvraag:
	
> <b> Which models can be added to the OR-ensemble to improve the ability to identify individuals as part of the correct patient group, using the existing data gained from a Flock of Birds system?  </b>
		
Om deze hoofdvraag te beantwoorden zijn te volgende deelvragen opgesteld:

1. Based on the 3D animations from the Flock of Birds system, which features are promising for classifying shoulder injuries from a physiotherapeutic perspective? 
2. Based on the data from the Flock of Birds system, which features are promising for classifying shoulder injuries from a data science perspective? 
3. Which ensemble methods result in the highest recall given a precision of 1.0 and is medically justifiable? 
4. What is the certain added value of the parameters that were chosen in addition to the existing ensemble? 
5. How do patients refrain certain parts of movements and how can this be recognized in the dataset?

# Inhoudsopgave
* [Courses](#Courses)
  * [DataCamp](#DataCamp) 
  * [Jupyter Notebooks](#Jupyter)
* [Research Project](#Research)
  * [Task Definition](#Task)
  * [Planning](#Planning)
* [Predictive Analytics](#Predictive)
  * [Configuring a Model](#Configmodel)
  * [Training a Model](#Trainmodel)
  * [Evaluating a Model](#Evalmodel)
  * [Visualizing the outcome of a model](#Vismodel)
* [Domain Knowledgde](#Domain)
  * [Literature](#Literature)
* [Data preprocessing](#Preprocessing)
* [Communication](#Communication)
  * [Presentations](#Presentations)
  * [Writing Paper](#Paper) 
* [Evaluation](#Evaluation)
* [Other](#Other)

## <a name="Courses"></a> Courses
### <a name="DataCamp"></a> DataCamp
<details><summary>DataCamp</summary>

![](https://user-images.githubusercontent.com/72500306/97192861-a24f9080-17a8-11eb-8579-cad0f0a5d1ab.png)
![](https://user-images.githubusercontent.com/72500306/97192835-9c59af80-17a8-11eb-97df-30fd0a24e368.png)
![](https://user-images.githubusercontent.com/72500306/97192854-a11e6380-17a8-11eb-97fb-ccdc355c4340.png)
![](https://user-images.githubusercontent.com/72500306/97192849-9fed3680-17a8-11eb-8e1c-e81ee8afd094.png)
</details>

<details><summary>Jupiter</summary>

### <a name="Jupyter"></a> Jupyter Notebooks
Om mijn vaardigheid in Jupyter notebooks te ontwikkelen heb ik tutorials behorende bij de colleges gemaakt.
</details>

## <a name="Research"></a> Research Project
### <a name="Task"></a> Task Definition
<details><summary>Task Definition</summary>

Samen met Emma en Donna heb ik de eerste versie van de hoofdvragen en de deelvragen opgesteld. Uiteindelijk zijn de hoofd-en deelvragen door de gehele groep enigszins aangepast.

In het Plan of Attack heb ik de hoofdstukken Introduction en Planning geschreven.
</details>

### <a name="Planning"></a> Planning
<details><summary>Planning</summary>

Bij het schrijven van het Plan van Aanpak heb ik een globale planning gemaakt voor het gehele project. 
![](https://user-images.githubusercontent.com/72500306/98532235-b94eb200-2281-11eb-9242-9df67004017b.png) 
</details>

## <a name="Predictive"></a> Predictive Analytics
### <a name="Configmodel"></a> Configuring a Model
<details><summary>Configuring a Model</summary>

Voor de verschillend features heb ik onderbouwd waarom deze nuttig zou zijn voor het onderscheiden van bepaalde klassen. 
https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/files/5511118/Features.oefeningen.pdf

In dit pdf-bestand is de code gezien die ik heb geschreven om een experiment uit te voeren met een aantal gekozen features. Hierbij heb ik de functies zelf geschreven.
https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/files/5531101/van.alles.maar.dan.beter.pdf
</details>

### <a name="Trainmodel"></a> Training a Model
<details><summary>Training a Model</summary>

Bij het trainen van het AdaBoost model heb ik de hyperparameters "learning rate" en "n_estimators" getuned. Om dit duidelijk inzichtelijk te maken heb ik deze geplot. 
![](https://user-images.githubusercontent.com/72500306/101362026-e6ea4380-389f-11eb-86b8-f9e469e057fe.png)
![](https://user-images.githubusercontent.com/72500306/101362032-e782da00-389f-11eb-86c7-c071fff871e0.png)
</details>

### <a name="Evalmodel"></a> Evaluating a Model
<details><summary>Evaluating a Model</summary>

Ik heb de code geschreven voor het toepassen van de ensemble methode AdaBoost.
https://github.com/JasmijnHeupers/portfolio_J.A.M._Heupers/files/5653294/EL.polsafstand.pdf
</details>

### <a name="Vismodel"></a> Visualizing the outcome of a model
<details><summary>Visualizing a Model</summary>

Ik het volgende logistic regression model gemaakt, waarin ik ter verduidelijking de data heb geplot.
</details>

## <a name="Domain"></a> Domain Knowledge

## <a name="Literature"></a> Literature
<details><summary>Literature</summary>

Voor het literatuuronderzoek heb ik gezocht naar artikelen over het werken met sensordata van bewegingen en het diagnostiseren van sensordata. Ik heb de volgende nuttige artikelen gevonden:

Schouderprobleem detectie met behulp van de Kinect 
https://docplayer.nl/124928258-Schouderprobleem-detectie-met-behulp-van-de-kinect.html

Measurement of three dimensional shoulder movement patterns with an electromagnetic tracking device in patients with a frozen shoulder
https://ard.bmj.com/content/61/2/115

3D Analysis of Upper Limbs Motion during Rehabilitation Exercises Using the KinectTM Sensor:  Development, Laboratory Validation and Clinical Application
https://www.mdpi.com/1424-8220/18/7/2216/htm

Classification of Walking Patterns in Parkinson’s Disease Patients Based on Inertial Sensor Data
https://www.researchgate.net/profile/Mirjana_Popovic/publication/224197918_Classification_of_walking_patterns_in_Parkinson%27s_disease_patients_based_on_inertial_sensor_data/links/5770eac808ae842225abfa20/Classification-of-walking-patterns-in-Parkinsons-disease-patients-based-on-inertial-sensor-data.pdf

Classification of K-Pop Dance Movements Based on Skeleton Information Obtained by a Kinect Sensor
https://www.mdpi.com/1424-8220/17/6/1261/htm

Clinical Examination of the Rotator Cuff
https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3826176/
</details>

## <a name="Preprocessing"></a> Data Preprocessing

## <a name="Communication"></a> Communication
### <a name="Presentations"></a> Presentations
<details><summary>Presentations</summary>

In week 2 heb ik samen met Donna de wekelijkse presentatie gegeven.
In week 8 en week 14 heb ik alleen de wekelijkse presentatie gegeven. Voor deze presentaties geldt dat ik zelf de powerpoints heb gemaakt.
</details>

### <a name="Paper"></a> Writing Paper
<details><summary>Paper</summary>
In de paper heb ik de volgende hoofdstukken geschreven:
-Feature selection (de medische verantwoording van de features.

Daarnaast heb ik de door de andere projectleden geschreven stukken kritisch doorgelezen, en comments gezet waar nodig.
</details>

## <a name="Evaluation"></a> Evaluation

## <a name="Other"></a> Other




