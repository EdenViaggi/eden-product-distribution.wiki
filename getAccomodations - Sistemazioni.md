**Descrizione:**

Permette di ottenere tutte le tipologie di sistemazione.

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
- **auth:**
	- **username/password:** username e password assegnati
- **core:**
	- **lang:** facoltativo; lingua in cui si vogliono prelevare le informazioni


**Esempio Response:** 

**REST**

```json
{
  "0": {
    "id": "DB STD",
    "txt": "Camera doppia Standard"
  },
  "1": {
    "id": "SB FEE",
    "txt": "Camera singola Gratis"
  },
  "2": {
    "id": "C3 STD",
    "txt": "Camera 3 persone Standard"
  },
  ...
}
```

**SOAP**

```xml
	<?xml version="1.0" encoding="UTF-8" ?>
	<getVideoRS>
		<response>
			{ "0": { "id": "DB STD", "txt": "Camera doppia Standard" }, "1": { "id": "SB FEE", "txt": "Camera singola Gratis" }, "2": { "id": "C3 STD", "txt": "Camera 3 persone Standard" }, ... }
		</response>
	</getVideoRS>
```