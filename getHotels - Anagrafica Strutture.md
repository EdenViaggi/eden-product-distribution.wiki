**Descrizione:**

Permette di ottenere tutte le informazioni anagrafiche sulle strutture di Eden Viaggi.

**Esempio Request:** 

**REST** 
```json
[  
   {  
      "auth":{  
         "username":"24515",
         "password":"P4T26O"
      }
   },
   {  
      "core":{  
         "lang":"it"
      }
   }
]
```

**SOAP**
```xml
	<?xml version="1.0" encoding="UTF-8" ?>
	<getPlacesRQ>
	<0>
		<auth>
			<username>24515</username>
			<password>P4T26O</password>
		</auth>
	</0>
	<1>
		<core>
			<lang>it</lang>
		</core>
	</1>
	</getPlacesRQ>
```

**Input:**:
- username/password: username e password assegnati
- lang: facoltativo; lingua in cui si vogliono prelevare le informazioni


**Esempio Response:** 

**REST (esito positivo)** 
```json
{
  "0": {
    "id": "72209",
    "program": "HMK",
    "name": "Appartamenti Peters",
    "type": "Appartamenti",
    "publication_name": "MARGO' GRECIA 2016",
    "publication_type": "margo_greciaturchia",
    "table_name": "",
    "category": "Chiavi 3",
    "indirizzo": "ORNOS",
    "zip_code": "84600",
    "latitude": "37.417718",
    "longitude": "25.326536",
    "phone": "",
    "fax": "",
    "number_of_rooms": "0",
    "currency": "EUR",
    "credit_card_accepted": "",
    "checkin_time": "",
    "checkout_time": "",
    "min_price": "",
    "max_price": "",
    "id_loc": "2514",
    "citta": "ORNOS",
    "localita": "Mykonos",
    "nazione": "GRECIA"
  },
  ...
}
```

**SOAP (esito positivo)**

	<?xml version="1.0" encoding="UTF-8" ?>
	<getHotelsRS>
		<response>
			{ "0": { "id": "72209", "program": "HMK", "name": "Appartamenti Peters", "type": "Appartamenti", "publication_name": "MARGO' GRECIA 2016", "publication_type": "margo_greciaturchia", "table_name": "", "category": "Chiavi 3", "indirizzo": "ORNOS", "zip_code": "84600", "latitude": "37.417718", "longitude": "25.326536", "phone": "", "fax": "", "number_of_rooms": "0", "currency": "EUR", "credit_card_accepted": "", "checkin_time": "", "checkout_time": "", "min_price": "", "max_price": "", "id_loc": "2514", "citta": "ORNOS", "localita": "Mykonos", "nazione": "GRECIA" }, ... }
		</response>
	</getHotelsRS>

Il capo **id_loc** corrisponde alla località di appartenenza della struttura, per identificare esplicitamente il nome della località si faccia riferimento al campo **id** restituito dalla funzione **getPlaces**.