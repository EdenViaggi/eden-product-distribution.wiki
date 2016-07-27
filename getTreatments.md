#getTratments - Trattamenti

**Descrizione:** Permette di ottenere tutte le tipologie di trattamento.

**Esempio Request:** 

**REST** 
```json
{
	"username": "00100",
	"password": "XXXXXX",
	"lang": "it"
}
```

**SOAP**

	<getVideoRQ>
		<username>00100</username>
		<password>XXXXXX</password>
		<lang>it</lang>
	</getVideoRQ>

**Input:**:
- username/password: username e password assegnati
- lang: facoltativo; lingua in cui si vogliono prelevare le informazioni


**Esempio Response:** 

**REST** 
```json
{
	"0": {
		"id": "BB ",
		"txt": "PERNOTTAMENTO E 1a COLAZ."
	},
	"1": {
		"id": "PE ",
		"txt": "SOLO PERNOTTAMENTO"
	},
	....,
	"lang": "it"
}
```

**SOAP**

	<?xml version="1.0" encoding="UTF-8" ?>
	<getTreatmentsRS>
		<response>
			{ "0": { "id": "BB ", "txt": "PERNOTTAMENTO E 1a COLAZ." }, "1": { "id": "PE ", "txt": "SOLO PERNOTTAMENTO" }, ...., "lang": "it" }
		</response>
	</getTreatmentsRS>