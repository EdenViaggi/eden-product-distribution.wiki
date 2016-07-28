**Descrizione:** 

Tale funzione permette di ottenere tutte le località in cui Eden Viaggi possiede strutture ricettive. E' fortemente consigliato richiamare questa funzionalità almeno una volta al giorno poiché le strutture ricettive vengono aperte e chiuse quotidianamente. Se la funzione non viene interrogata giornalmente, si rischia di cercare strutture in località che “potrebbero” non averne più perché chiuse.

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

**Input:**
- **username**
- **password**
- **lang**

**Esempio Response:**

**REST**
```json
	{
	  "0": {
	    "id": "2",
	    "name": "Croazia"
	  },
	  "1": {
	    "id": "7",
	    "name": "Sicilia - Italia"
	  },
	  ...
	}
```

**SOAP**
```xml
	<?xml version="1.0" encoding="UTF-8" ?>
	<getPlacesRS>
		<response>
			{ "0": { "id": "2", "name": "Croazia" }, "1": { "id": "7", "name": "Sicilia - Italia" }, ... }
		</response>
	</getPlacesRS>
```

**Output:**
- **id:** identificativo della località
- **name:** nome della località

**Esempio Request & Response Errati: credenziali errate**

**REST**
```json
[  
   {  
      "auth":{  
         "username":"24515",
         "password":""
      }
   },
   {  
      "core":{  
         "lang":"it"
      }
   }
]


{
  "error": "Invalid Username/Password!"
}
```

**SOAP**
```xml
	<?xml version="1.0" encoding="UTF-8" ?>
	<getPlacesRQ>
	<0>
		<auth>
			<username>24515</username>
			<password></password>
		</auth>
	</0>
	<1>
		<core>
			<lang>it</lang>
		</core>
	</1>
	</getPlacesRQ>


	<?xml version="1.0" encoding="UTF-8" ?>
	<getPlacesRS>
		<response>
			{ "error": "Invalid Username/Password!" }
		</response>
	</getPlacesRS>
```