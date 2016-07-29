#getInfos - Descrizione Strutture


**Descrizione:** Le informazioni dettagliate sulle strutture di Eden Viaggi possono essere ottenute con la chiamata alla procedura getInfos(), la quale restituisce un elenco di link a files html contenenti le descrizioni.


**Esempio Request:** 

**REST**

**(ricerca per tutte le strutture)** 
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

**(ricerca per 2 singole strutture)**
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
         "lang":"it",
         "ids": [
         	"72209",
         	"58438"
         ]
      }
   }
]
```

**SOAP**

**(ricerca per tutte le strutture)**
```xml
	<?xml version="1.0" encoding="UTF-8" ?>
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
```

**(ricerca per 2 singole strutture)**
```xml
	<?xml version="1.0" encoding="UTF-8" ?>
	<0>
		<auth>
			<username>24515</username>
			<password>P4T26O</password>
		</auth>
	</0>
	<1>
		<core>
			<lang>it</lang>
			<ids>
				<id>72209</id>
				<id>58438</id>
			</ids>
		</core>
	</1>
```

**Input:**:
- **auth:**
	- **username/password:** username e password assegnati
- **core:**
	- **ids:** facoltativo; se NON presente, la procedura restituisce un elenco di link alle descrizioni di tutte le strutture. Se presente, DEVE essere un stringa contenente gli id (separati da virgola) delle strutture di Eden Viaggi (campo id) ottenuti dalla chiamata a getHotels vista precedentemente
	- **lang:** facoltativo; lingua in cui si vogliono prelevare le informazioni


**Esempio Response:** 

**REST**

**(ricerca per tutte le strutture)** 
```json
[
	{
		"id": "1000",
		"link": "http://a.b.c.d/info/fheyh.html"
	},
	...
]
```

**(ricerca per 2 singole strutture)**
```json
[
  {
    "id": "72209",
    "link": "http://images.edenviaggi.it/ws/76588.html"
  },
  {
    "id": "58438",
    "link": "http://images.edenviaggi.it/ws/75277.html"
  },
  {
    "lang": "it"
  }
]
```

**SOAP**

**(ricerca per tutte le strutture)**
```xml
	<?xml version="1.0" encoding="UTF-8" ?>
	<getInfosRS>
		<response>
			[ { "id": "1000", "link": "http://a.b.c.d/info/fheyh.html" }, ... ]
		</response>
	</getInfosRS>
```

**(ricerca per 2 singole strutture)**
```xml
	<?xml version="1.0" encoding="UTF-8" ?>
	<getInfosRS>
		<response>
			[ { "id": "72209", "link": "http://images.edenviaggi.it/ws/76588.html" }, { "id": "58438", "link": "http://images.edenviaggi.it/ws/75277.html" }, { "lang": "it" } ]
		</response>
	</getInfosRS>
```