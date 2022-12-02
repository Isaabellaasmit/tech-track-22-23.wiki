# Algemeen 

**Deze week hebben we kennis gemaakt met de library van D3. We kregen daarbij de basics uitgelegd over het gebruik van D3 en hoe je kan zien waar het foutloop in je code.**

***

# D3
D3 vind ik heel erg lijken op css. Ik vind dit sneller te begrijpen, dan het opschonen van data. Deze library is makkelijk werkbaar en er valt ook een hoopt de vinden op het internet als je vast loopt. 

Nu gaan we dus echt aan de slag met het bouwen van onze visualisatie en kwamen er een aantal belangrijke onderdelen van d3 aanbod:

***

## Belangrijke onderdelen van D3

### Selecteren:

Met d3.select (+ d3.selectAll) zorg je ervoor dat je juiste elementen selecteert om met d3 je chars te gaan bouwen.
    
    const svg = d3.select("svg")

### Chart visueel updaten:

Met .join zorg je ervoor dat je in je svg-element in je html iets kan toevoegen of eventueel kan herschrijven.

    .join("text")

### Assen en schalen:

Je maakt voor je assen en schalen een variable aan en kan je die in je code hergebruiken, zodat je data de juiste geschaalde afmetingen heeft.

      const  xScale = d3.scaleBand()
                    .domain(dataItems.map((d) =>d.year))
                    .range([0, chartWidth])
                    .padding(0.4)

      const yScale = d3.scaleLinear()
                       .range([chartHeight, 0])
                       .domain([0, d3.max(dataItems, (d) => d.sales)])

      const axisLeft = d3.axisLeft(yScale)
                       .tickFormat((d) => d)
                       .ticks(10)
  
      const axisBottom = d3.axisBottom(xScale)
                           .tickFormat((d) => d)
                           .ticks(10) 

Met ticks geef je aan hoeveel waardes je wil laten zien op een as
***
# Gastcollege
De 2e gast is Wimer Hazenberg van Clarify. Bij Clarfy zijn ze vooral bezig met Information Design. Wimer kon goed vertellen hoe hij zijn project met collega's heeft aangepakt. 

[Lees meer](https://github.com/Isaabellaasmit/tech-track-22-23/wiki/Wimer-Hazenberg-%7C-Clarify)

***
# Conclusie
Ik heb ook weer veel gehad aan de freecodecamp over het gebruikt van D3. Dat had ik best hard nodig, want dit is allemaal nieuw voor mij. De voorbeelden van Vincent waren ook erg handig, maar in combinatie met de freecodecamp kon ik goed begrijpen wat ik aan het doen was.