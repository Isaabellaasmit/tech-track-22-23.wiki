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

Robbert heeft mij goed opweg geholpen met het 