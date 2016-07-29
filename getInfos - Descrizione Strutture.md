#getInfos - Descrizione Strutture


**Descrizione:** Le informazioni dettagliate sulle strutture di Eden Viaggi possono essere ottenute con la chiamata alla procedura getInfos(), la quale restituisce un elenco di link a files html contenenti le descrizioni.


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

**Input:**:
- **username/password:** username e password assegnati
- **ids:** facoltativo; se NON presente, la procedura restituisce un elenco di link alle descrizioni di tutte le strutture. Se presente, DEVE essere un stringa contenente gli id (separati da virgola) delle strutture di Eden Viaggi (campo id) ottenuti dalla chiamata a getHotels vista precedentemente
- **lang:** facoltativo; lingua in cui si vogliono prelevare le informazioni


**Esempio Response:** 

**REST (ricerca di tutte le descrizioni)** 
```json
[
	{
		"id": "1000",
		"link": "http://a.b.c.d/info/fheyh.html"
	},
	...
]
```

**SOAP (ricerca di tutte le descrizioni)**

	<?xml version="1.0" encoding="UTF-8" ?>
	<getInfosRS>
		<response>
			[ { "id": "1000", "link": "http://a.b.c.d/info/fheyh.html" }, ... ]
		</response>
	</getInfosRS>


**REST** 
```json
[
  {
    "id": "72209",
    "link": "http://images.edenviaggi.it/ws/76588.html"
  },
  ...
]
```

**SOAP**
```xml
<?xml version="1.0" encoding="UTF-8" ?>
	<getInfosRS>
		<response>
			[ { "id": "72209", "link": "http://images.edenviaggi.it/ws/76588.html" }, ... ]
		</response>
	</getInfosRS>
```