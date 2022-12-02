# Algemeen

Week 6, laatste week om alles te vragen en te fixen. Voor mijn gevoel was ik er nog lang niet en moest ik echt nog heel erg aan de bak(en dat was ook zo). Ik heb deze week erg hard gewerkt om er nog wat van de maken. Gelukkig werd ik goed geholpen tijdens te lessen en heb ik zo vele stappen kunnen maken.

***

## Map

Ik heb een eigen kaart gemaakt, wat ik graag wilde doen. Daar moest ik wel zelf code voor schrijven om het te laten werken, zoals ik voor ogen had. 

### SVG opschonen
Ik begon het sorteren van de code in de svg, zodat ik makkelijk landen kon aanroepen en een kleur geven.

<img width="976" alt="Schermafbeelding 2022-12-02 om 10 34 26" src="https://user-images.githubusercontent.com/94471118/205261954-a4c1d2aa-c523-4004-829b-3bbe9efd9a1e.png">

Elk onderdeel van een land heeft een #id gekregen. 

## Variabelen aanmaken
Ik moest wel de landen een kleur geven dus ik heb variabelen aangemaakt in css met de kleuren voor de landen. Op die manier kan snel en makkelijk bij al mijn kleuren en hoef ik niet te zoeken ik al mijn files.


<img width="277" alt="Schermafbeelding 2022-12-02 om 10 36 36" src="https://user-images.githubusercontent.com/94471118/205262390-22db225e-071e-454f-841d-9fef87597d5a.png">


### Functie aanmaken
Hierdoor kon ik makkelijk een functie maken die elk land de juiste kleur zou geven:

<img width="466" alt="Schermafbeelding 2022-11-30 om 11 09 23" src="https://user-images.githubusercontent.com/94471118/205262578-8e48baeb-b8b6-4eaa-9314-7ffc0fcef2e1.png">

Daarna liep ik een beetje vast en kon ik de buttons niet zo goed koppelen aan de functie.

### Herschrijven van de functie
Ik heb hulp gevraagd aan Laura en heeft zij samen met mij de functie eenvoudiger her geschreven. Ergens dacht ik had het zelf moeten bedenken, maar het duwtje in rug van "je kan het beter zo doen" hielp heel erg. 

<img width="373" alt="Schermafbeelding 2022-12-02 om 10 42 50" src="https://user-images.githubusercontent.com/94471118/205263707-f88043c8-4627-41d7-8d5d-99324ad6fa4e.png">

Het werkte en ik was echt heel blij. Weer een stap vooruit naar het eindproduct, maar de kleuren bleven staan helaas.

### De juiste buttons

Ik was aan het kijken hoe ik het kon fixen om de buttons te laten toggelen. Ik dacht dat ik het gevonden had door radiobuttons te gebruiken, maar doen ik het liet zien aan Laura zei ze dat het niet de oplossing was en moest ik het ergens anders zoeken.

### Aanpassen van de functie

Het probleem zat dus niet bij de buttons, maar bij de functie. Ik moet anders beschrijven in de functie wat er moest gebeuren, namelijk de basis kleur van een land: zwart. Dus hebben we gezegd in de functie dat een land zwart is en als er op geklikt wordt, dan krijgt zij een andere kleur. Maar als er op een ander lang wordt geklikt, dan overschrijft de functie het land weer met de kleur zwart.

<img width="233" alt="Schermafbeelding 2022-12-02 om 10 47 39" src="https://user-images.githubusercontent.com/94471118/205264632-f47396d7-51cd-4c57-b0bb-0b14b5a85bf6.png">

Het is gelukt opgelost door het gebruik maken van een simpele d3.select.

***

## Multifunctionele buttons

Het lukte helaas niet om de buttons in dezelfde functie te zetten. Ik heb ook geen hulp hiervoor gevraagd, want het werkt wel. Alleen de cote voor de button is nu niet zo netjes... De ene buttons wordt aangeroepen met het gebruik van d3 en de andere met standaard JanaScript. Het kan dus beter, maar het werkt en als ik tijd over heb dan wil ik het nog fixen.

 
<img width="650" alt="Schermafbeelding 2022-12-02 om 10 52 30" src="https://user-images.githubusercontent.com/94471118/205265563-807492b7-89f0-4327-ad5a-1b25918fef7e.png">

***

## .map AGAIN

De eerste keer toen in de error kreeg kon robbert het gelukkig voor me oplossen. De 2e keer was wat lastiger, maar met lieve mensen om me heen kreeg ik de gouden tip om een 2e JavaScript file aan maken en daar mijn 2e chart in de zeggen. Het werkte gelukkig voor mij en de error was opgelost.

***

## Uploaden met Vercel

Ik dacht "oh easy, even inloggen en gaan", maar gelukkig was Vincent er (2 keer zelf) om mij even te helpen met het werkend maken van de deployment. 

De eerste keer kon Vercel mijn data niet lezen, omdat ik mijn .json files niet in de public map had staan. Ik ging helemaal met een goed gevoel naar huis woensdag, want alles was gefixt voor het uploaden. "Kan niet meer fout gaan dacht ik".

Dus ik wilde uploaden een dag van tevoren en kan Vercel mijn data niet meer lezen. Heel erg naar. Gelukkig had Vincent weer even tijd en kon mij vertellen dat ik stupid was en dat ik bij het importeren niet ../public/ ervoor moet zetten. Vite ziet de map niet en kon daardoor mijn code niet lezen.

***

## Layout

Ik had eerst een lichte layout, maar uiteindelijk vond ik het toch niet mooi en heb ik alles omgegooid naar donker en komt de paarse kleur mooier naar voren.

***

# Resultaat

Ik ben nog best trots op wat het is geworden. Natuurlijk kan altijd beter, maar goed... Ik had echt geen tijd meer om verder te gaan, helaas.

<img width="1440" alt="Schermafbeelding 2022-12-02 om 11 03 17" src="https://user-images.githubusercontent.com/94471118/205268036-7c962516-a456-42b8-bade-a823ddd18ee0.png">

Je komt op een pagina met een laptop. Ik vond het wel lachen om de zeggen "have you tried turning it off and on again", omdat dat 9 van de 10 keer wordt gezegd als je mac het niet meer doet, dus ook niet in mijn visualisatie. 

Dan doe je natuurlijk de laptop aan met de "on" button.

<img width="1439" alt="Schermafbeelding 2022-12-02 om 11 03 58" src="https://user-images.githubusercontent.com/94471118/205268377-19cf908c-44a9-4097-84d0-8885322834b0.png">

Dan krijg je een 'pagina' te zien op de laptop waar de eerste chart kunt vinden over hoeveel items Apple heeft verkocht in de laatste jaren.

Daarna scroll je naar beneden:

<img width="1416" alt="Schermafbeelding 2022-12-02 om 11 03 40" src="https://user-images.githubusercontent.com/94471118/205268585-baaba9f1-3800-4908-abbb-919e0d0fd9c9.png">

Daar krijg je nog een chart te zien met een kaart over voor hoeveel geld elk land/werelddeel besteed aan Apple producten.

***

Gezien de opmaak had ik achteraf beter de kaart en de chart kunnen omdraaien, maarja dit is het voor nu.

***

