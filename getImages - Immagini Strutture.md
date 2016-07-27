#getImages - Immagini Strutture


**Descrizione:** Le immagini delle strutture di Eden Viaggi possono essere ottenute con la chiamata alla procedura getImages(): viene restituito iun elenco di link verso le immagini relative alle strutture.

**NB: le immagini presenti agli indirizzi restituite devono essere scaricate e importate sul proprio sistema.**


**Esempio Request:** 

**REST** 
```json
{
	"username": "00100",
	"password": "XXXXXX",
	"ids": "72275,80007"
}
```

**SOAP**

	<getInfosRQ>
		<username>00100</username>
		<password>XXXXXX</password>
		<ids>72275,80007</ids>
	</getInfosRQ>

**Input:**:
- **username/password:** username e password assegnati
- **ids:** facoltativo; se NON presente, le procedura restituisce l'elenco dei link allae immagini di tutte le strutture. Se presente, deve essere una stringa dai valori (separa da virgola) corrispondenti agli ID delle strutture di Eden Viaggi.

**Esempio Response:** 

**REST (ricerca di tutte le immagini)** 
```json
[
	{
		"id": "72081",
		"index": "0",
		"link":
		"http://195.96.200.202/images/3174/51694_Hotel_Punta_Arabi_Club_Es_Canar_z_.jpg"
	},
	{
		"id": "72081",
		"index": "1",
		"link":
		"http://195.96.200.202/images/3174/53250_Hotel_Punta_Arabi_Club_Es_Canar_z_.jpg"
	},
	{
		"id": "72081",
		"index": "0",
		"link":
		"http://195.96.200.202/images/3174/49216_Hotel_Punta_Arabi_Club_Es_Canar_z_.jpg"
	},
	{
		"id": "56109",
		"index": "1",
		"link":
		"http://195.96.200.202/images/6944/93901_Residence_Villaggio_Turistico_Defensola Vieste_z_.jpg"
	},
	{
		"id": "56109",
		"index": "0",
		"link":
		"http://195.96.200.202/images/6944/93902_Residence_Villaggio_Turistico_Defensola_Vieste_z_.jpg"
	}
]
```

**SOAP (ricerca di tutte le descrizioni)**

	<?xml version="1.0" encoding="UTF-8" ?>
	<getImagesRS>
		<response>
			[ { "id": "72081", "index": "0", "link": "http://195.96.200.202/images/3174/51694_Hotel_Punta_Arabi_Club_Es_Canar_z_.jpg" }, { "id": "72081", "index": "1", "link": "http://195.96.200.202/images/3174/53250_Hotel_Punta_Arabi_Club_Es_Canar_z_.jpg" }, { "id": "72081", "index": "0", "link": "http://195.96.200.202/images/3174/49216_Hotel_Punta_Arabi_Club_Es_Canar_z_.jpg" }, { "id": "56109", "index": "1", "link": "http://195.96.200.202/images/6944/93901_Residence_Villaggio_Turistico_Defensola Vieste_z_.jpg" }, { "id": "56109", "index": "0", "link": "http://195.96.200.202/images/6944/93902_Residence_Villaggio_Turistico_Defensola_Vieste_z_.jpg" } ]
		</response>
	</getImagesRS>

**Output:**
- **id:** identificativo della struttura
- **index:** può assumere i valori 1 o 0. Nel primo caso (1) indica l'immagine di riferimento (principale) della struttura, nel secondo (0) un immagine della galleria.
- **link:** indica la locazione in cui si trova l'immagine