We zijn deze week beginnen met verschillende oefening om grote datasets leesbaar te maken en om er mee te kunnen werken in JavaScript.


### Oefenen met de dataset afkomstig van de enquete
Dit zijn een paar belangrijke onderdelen die aan bod kwamen in de eerste week:

Het ophalen van API door het fetch'en van een link die in dit geval leidt naar een online Google Sheets.
'''
fetch('https://opensheet.elk.sh/1tO9SS1f9RQZ0Ay0BmkczJVkCxWcAhzGtcSDpzheKTZI/responses')
		.then(res => res.json()) 
'''