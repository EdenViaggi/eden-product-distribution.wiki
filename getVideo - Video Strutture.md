#getVideo - Video Strutture

**Descrizione:** Restituisce i video relativi alle strutture di Eden Viaggi: viene restituito l'elenco dei link video (e una serie di informazioni aggiuntive) relativi alle strutture.

**Esempio Request:** 

**REST** 
```json
{
	"username": "00100",
	"password": "XXXXXX",
	"ids": "55077,80026"
}
```

**SOAP**

	<getVideoRQ>
		<username>00100</username>
		<password>XXXXXX</password>
		<ids>55077,80026</ids>
	</getVideoRQ>

**Input:**:
- **username/password:** username e password assegnati
- **ids:** facoltativo; se NON presente, la procedura restituisce l'elenco dei link alle immagini di tutte le strutture. Se PRESENTE, deve essere una stringa dai valori (separati da virgola) corrispondenti agli ID delle strutture di Eden Viaggi

**Esempio Response:** 

**REST (ricerca per due strutture)** 
```json
[
	{
		"id":"55077",
		"titolo":"Hotel Playa Esmeralda - Costa Calma, Spagna",
		"descrizione":"L'Hotel Playa Esmeralda si trova in Costa Calma all'inizio della spiaggia di Sotavento...",
		"durata":"76",
		"link":"http://www.youtube.com/watch?v=wJwyyXHzeN8",
		"thumb":"http://i1.ytimg.com/vi/wJwyyXHzeN8/hqdefault.jpg"
	},
	{
		"id":"80026",
		"titolo":"Hotel Marianna - Mykonos Town, Grecia",
		"descrizione":"La struttura Hotel Marianna si trova a Mykonos Town, Isola di Mykonos, Isole Cicladi, Grecia...",
		"durata":"89",
		"link":"http://www.youtube.com/watch?v=ZyFF28B985E",
		"thumb":"http://i1.ytimg.com/vi/ZyFF28B985E/hqdefault.jpg
	}
]
```

**SOAP (ricerca per due strutture)**

	<?xml version="1.0" encoding="UTF-8" ?>
	<getVideoRS>
		<response>
			[ { "id":"55077", "titolo":"Hotel Playa Esmeralda - Costa Calma, Spagna", "descrizione":"L'Hotel Playa Esmeralda si trova in Costa Calma all'inizio della spiaggia di Sotavento...", "durata":"76", "link":"http://www.youtube.com/watch?v=wJwyyXHzeN8", "thumb":"http://i1.ytimg.com/vi/wJwyyXHzeN8/hqdefault.jpg" }, { "id":"80026", "titolo":"Hotel Marianna - Mykonos Town, Grecia", "descrizione":"La struttura Hotel Marianna si trova a Mykonos Town, Isola di Mykonos, Isole Cicladi, Grecia...", "durata":"89", "link":"http://www.youtube.com/watch?v=ZyFF28B985E", "thumb":"http://i1.ytimg.com/vi/ZyFF28B985E/hqdefault.jpg } ]
		</response>
	</getVideoRS>

**Output:**
- **id**: identificativo della struttura
- **titolo**: titolo del video
- **descrizione**: breve descrizione del video
- **durata**: durata del video in secondi
- **link**: link al video
- **thumb**: url completo dove reperire l'immagine del video