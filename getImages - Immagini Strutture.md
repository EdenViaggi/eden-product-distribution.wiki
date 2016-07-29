**Descrizione:**

Restituisce un elenco di link verso le immagini relative alle strutture di Eden Viaggi.

**NB: le immagini presenti agli indirizzi restituite devono essere scaricate e importate sul proprio sistema.**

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

**(ricerca di tutte le immagini)** 
```json
[
  {
    "id": "41398",
    "index": "0",
    "link": "https://images.edenviaggi.it/eware/images/71724/65662_Hotel_Delfino_Beach_Village_Hotel_e_Residence_Marsala_Family_Club_1200_4842_.jpg"
  },
  {
    "id": "41398",
    "index": "0",
    "link": "https://images.edenviaggi.it/eware/images/71724/68297_Hotel_Delfino_Beach_Village_Hotel_e_Residence_Marsala_Family_Club_4842_.jpg"
  },
  ...
]
```

**(ricerca di 2 singole strutture)**
```json
[
  {
    "id": "58438",
    "index": "0",
    "link": "https://images.edenviaggi.it/eware/images/75277/121543_Hotel_Resort_Santa_Maria_Marina_di_Ascea_4842_.jpg"
  },
  {
    "id": "58438",
    "index": "0",
    "link": "https://images.edenviaggi.it/eware/images/75277/121546_Hotel_Resort_Santa_Maria_Marina_di_Ascea_1200_4842_.jpg"
  },
  ...
  {
    "id": "72209",
    "index": "0",
    "link": "https://images.edenviaggi.it/eware/images/76588/75885_Appartamenti_Appartamenti_Peters_Ornos_1200_4842_.jpg"
  },
  {
    "id": "72209",
    "index": "0",
    "link": "https://images.edenviaggi.it/eware/images/76588/75885_Appartamenti_Appartamenti_Peters_Ornos_1200_4842_.jpg"
  },
  ...
]
```


**SOAP**

**(ricerca di tutte le descrizioni)**
```xml
	<?xml version="1.0" encoding="UTF-8" ?>
	<getImagesRS>
		<response>
			[ { "id": "41398", "index": "0", "link": "https://images.edenviaggi.it/eware/images/71724/65662_Hotel_Delfino_Beach_Village_Hotel_e_Residence_Marsala_Family_Club_1200_4842_.jpg" }, { "id": "41398", "index": "0", "link": "https://images.edenviaggi.it/eware/images/71724/68297_Hotel_Delfino_Beach_Village_Hotel_e_Residence_Marsala_Family_Club_4842_.jpg" }, ... ]
		</response>
	</getImagesRS>
```

**(ricerca per 2 singole strutture)**
```xml
	<?xml version="1.0" encoding="UTF-8" ?>
	<getImagesRS>
		<response>
			[ { "id": "58438", "index": "0", "link": "https://images.edenviaggi.it/eware/images/75277/121543_Hotel_Resort_Santa_Maria_Marina_di_Ascea_4842_.jpg" }, { "id": "58438", "index": "0", "link": "https://images.edenviaggi.it/eware/images/75277/121546_Hotel_Resort_Santa_Maria_Marina_di_Ascea_1200_4842_.jpg" }, ... { "id": "72209", "index": "0", "link": "https://images.edenviaggi.it/eware/images/76588/75885_Appartamenti_Appartamenti_Peters_Ornos_1200_4842_.jpg" }, { "id": "72209", "index": "0", "link": "https://images.edenviaggi.it/eware/images/76588/75885_Appartamenti_Appartamenti_Peters_Ornos_1200_4842_.jpg" }, ... ]
		</response>
	</getImagesRS>
```

**Output:**
- **id:** identificativo della struttura
- **index:** può assumere i valori 1 o 0. Nel primo caso (1) indica l'immagine di riferimento (principale) della struttura, nel secondo (0) un immagine della galleria.
- **link:** indica la locazione in cui si trova l'immagine