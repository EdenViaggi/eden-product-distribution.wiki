#getAccomodations - Sistemazioni

**Descrizione:** Permette di ottenere tutte le tipologie di sistemazione.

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

	<getAccomodationsRQ>
		<username>00100</username>
		<password>XXXXXX</password>
		<lang>it</lang>
	</getAccomodationsRQ>

**Input:**:
- **username/password:** username e password assegnati
- **lang:** facoltativo; la lingua in ciu si vogliono prelevare le informazioni

**Esempio Response:** 

**REST** 
```json
{
	"0": {
		"id": "DB*STD",
		"txt": "Camera doppia standard"
	},
	"1": {
		"id": "SB*STD",
		"txt": "Camera singola standard"
	},
	"2": {
		"id": "C3*STD",
		"txt": "Camera 3 persone standard"
	},
	"3": {
		"id": "DB****",
		"txt": "Camera doppia"
	},
	"4": {
		"id": "SB****",
		"txt": "Camera singola"
	},....,
	"lang": "it"
}
```

**SOAP**

	<?xml version="1.0" encoding="UTF-8" ?>
	<getAccomodationsRS>
		<response>
			{ "0": { "id": "DB*STD", "txt": "Camera doppia standard" }, "1": { "id": "SB*STD", "txt": "Camera singola standard" }, "2": { "id": "C3*STD", "txt": "Camera 3 persone standard" }, "3": { "id": "DB****", "txt": "Camera doppia" }, "4": { "id": "SB****", "txt": "Camera singola" },...., "lang": "it" }
		</response>
	</getAccomodationsRS>