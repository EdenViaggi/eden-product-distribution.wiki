**Descrizione:**

Restituisce i video relativi alle strutture di Eden Viaggi: viene restituito l'elenco dei link video (e una serie di informazioni aggiuntive) relativi alle strutture.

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
    "id": "82401",
    "titolo": "Villa Ekati, Santorini - Grecia",
    "descrizione": "",
    "durata": "",
    "link": "http://www.youtube.com/watch?v=PSPoBDSq8KI",
    "thumb": "http://i1.ytimg.com/vi/PSPoBDSq8KI/hqdefault.jpg"
  },
  {
    "id": "83172",
    "titolo": "Hotel Los Olivos, Tenerife - Spagna",
    "descrizione": "",
    "durata": "",
    "link": "http://www.youtube.com/watch?v=MPLT0t4l-C0",
    "thumb": "http://i1.ytimg.com/vi/MPLT0t4l-C0/hqdefault.jpg"
  },
  ...
]
```

**(ricerca per 2 singole strutture)**
```json
[
  {
    "id": "72209",
    "titolo": "Peters Studios, Mykonos - Grecia",
    "descrizione": "",
    "durata": "",
    "link": "http://www.youtube.com/watch?v=ItUNYigZAj0",
    "thumb": "http://i1.ytimg.com/vi/ItUNYigZAj0/hqdefault.jpg"
  }
]
```

**SOAP**

**(ricerca per tutte le strutture)**
```xml
	<?xml version="1.0" encoding="UTF-8" ?>
	<getVideoRS>
		<response>
			[ { "id": "82401", "titolo": "Villa Ekati, Santorini - Grecia", "descrizione": "", "durata": "", "link": "http://www.youtube.com/watch?v=PSPoBDSq8KI", "thumb": "http://i1.ytimg.com/vi/PSPoBDSq8KI/hqdefault.jpg" }, { "id": "83172", "titolo": "Hotel Los Olivos, Tenerife - Spagna", "descrizione": "", "durata": "", "link": "http://www.youtube.com/watch?v=MPLT0t4l-C0", "thumb": "http://i1.ytimg.com/vi/MPLT0t4l-C0/hqdefault.jpg" }, ... ]
		</response>
	</getVideoRS>
```

**(ricerca per 2 singole strutture)**
```xml
<?xml version="1.0" encoding="UTF-8" ?>
	<getVideoRS>
		<response>
			[ { "id": "72209", "titolo": "Peters Studios, Mykonos - Grecia", "descrizione": "", "durata": "", "link": "http://www.youtube.com/watch?v=ItUNYigZAj0", "thumb": "http://i1.ytimg.com/vi/ItUNYigZAj0/hqdefault.jpg" } ]
		</response>
	</getVideoRS>
```

**Output:**
- **id**: identificativo della struttura
- **titolo**: titolo del video
- **descrizione**: breve descrizione del video
- **durata**: durata del video in secondi
- **link**: link al video
- **thumb**: url completo dove reperire l'immagine del video