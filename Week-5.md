# Algemeen

**Deze week kon ik op de maandag niet aanwezig zijn en was de woensdag alleen voor vragen. Ik was deze week dus veel thuis en goed aan het werken aan mijn project. Vrijdag was ik er wel en alles was niet is gelukt kon ik vragen de docenten.**
***

# Importeren 

Eerst had ik alleen een regel met import file en werk mijn data gelijk ingeladen. Ik kreeg een goede tip over dat ik de data moet inladen door middel van een functie.

Eerst had ik het zo:

    import dataItems from '/JSON/itemSales.json' assert {type: "json"};

    console.log(dataItems);

Nu staat het aanroepen van de functie zo in mijn code:

    d3.json("../JSON/AppleRevenue.json").then(d => {
        makeMap(apple)
        console.log(makeMap)
    })

***

# Filteren 

Robbert heeft mij goed op weg geholpen met het filteren van mijn data door buttons. Het lukte mij niet helemaal waar ik nou de data moest ophalen in de filter functie.

Robbert heeft het nu zo gedaan:

    function getData(filterFunction) {
      d3.json("../JSON/itemSales.json").then(d => {

        if(filterFunction) {
            d = d.filter(item => {
              return item.item === filterFunction;
            })
        } 
        makeChart(d)
    })
    }

Nu wordt de data op de goede manier binnen gehaald als er op de buttons wordt gedrukt, en dus als er gevraagd wordt om de data, dan pas wordt de data opgehaald.

***

## .map

Ik heb heel moeite gehad met mijn .json en .map/.max. Als ik deze propperties gebruikte dan gaf de console aan dat er geen waarde aan gehangen kan worden. Ik heb geen idee waar het aan kon liggen, want in de .json werd de data wel gezien als Number. 

<img width="735" alt="Schermafbeelding 2022-12-01 om 08 51 29" src="https://user-images.githubusercontent.com/94471118/205257539-a0829e9b-5d36-4899-94f1-2a25ace229a9.png">

***

## Herschrijven van mijn chart

Ik was echt helemaal happy. Mijn chart was zichtbaar, mijn filters werkte als je op de buttons drukte, maar helaas werkte het nog niet helemaal. Elke keer als ik op een button druk, dan werd en een nieuwe gemaakt boven op de andere. Echt super lelijk. Ik was helemaal bezig met het schrijven van een if else functie om de ene zicht baar te maken en de ander weer weg te halen. Lukte niet helemaal. Toggelen was ook geen optie.

<img width="560" alt="Schermafbeelding 2022-11-25 om 15 56 59" src="https://user-images.githubusercontent.com/94471118/205258142-f38a4e60-ff85-4675-aadd-9b2e272c150c.png">

Uiteindelijk toch maar naar Vincent gegaan, want ik kreeg het niet voor elkaar en werkte zeker niet zoals het moest werken. Hij had vrij snel het antwoord al. Ik had een mooie tuturial gevonden van mijn chart, maar de code die werkt gebruikt was een oude manier van het schrijven van D3. Met append werd alles opnieuw aangemaakt en geschreven, dus er stond vaak .enter().append("text"). Ook werd alles aangeroepen met 'g'.

          g.selectAll(".bar")
          .data(dataItems)
          .enter().append("rect")
          .attr("class", "bar")
          .attr("x", (d) => xScale(d.year))
          .attr("y", (d) => yScale(d.sales))
          .attr("width", xScale.bandwidth())
          .attr("height", (d) => height - yScale(d.sales));

Ik hoefde dus helemaal geen moeite functies te maken, maar ik moest mijn code herschrijven naar de nieuwe manier van d3 schrijven.

Dit was mijn code met oude d3:

<img width="840" alt="Schermafbeelding 2022-11-25 om 15 43 13" src="https://user-images.githubusercontent.com/94471118/205259284-03705079-7fe5-428b-b317-9cba88dbc6a1.png">

Er zaten ook vele bruikbare onderdelen in, maar het moest op een andere manier. In plaats van .enter().apppend moet je gebruik maken van de .join, damn overschrijft d3 de code van de chart en kan je er makkelijk een transitie aan hangen.
