#getInfos - Descrizione Strutture


**Descrizione:** Le informazioni dettagliate sulle strutture di Eden Viaggi possono essere ottenute con la chiamata alla procedura getInfos(), la quale restituisce un elenco di link a files html contenenti le descrizioni.


**Esempio Request:** 

**REST** 
```json
{
	"username": "00100",
	"password": "XXXXXX",
	"ids": "72275,80007",
	"lang": "it"
}
```

**SOAP**

	<getInfosRQ>
		<username>00100</username>
		<password>XXXXXX</password>
		<ids>72275,80007</ids>
		<lang>it</lang>
	</getInfosRQ>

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


**REST (ricerca descrizione per due strutture)** 
```json
[
	{
		"id": "72275",
		"link": "http://195.96.200.202/info/18965.html"
	},
	{
		"id": "80007",
		"link": "http://195.96.200.202/info/19190.html"
	}
]
```

**SOAP (ricerca descrizione per due strutture)**

	<?xml version="1.0" encoding="UTF-8" ?>
	<getInfosRS>
		<response>
			{ "id": "72275", "link": "http://195.96.200.202/info/18965.html" }, { "id": "80007", "link": "http://195.96.200.202/info/19190.html" }
		</response>
	</getInfosRS>