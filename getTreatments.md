**Descrizione:**

Permette di ottenere tutte le tipologie di trattamento.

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
    "id": "AI ",
    "txt": "ALL INCLUSIVE"
  },
  "1": {
    "id": "BB ",
    "txt": "PERNOTTAMENTO E 1a COLAZ."
  },
  "2": {
    "id": "HB ",
    "txt": "MEZZA PENSIONE"
  },
  "3": {
    "id": "FB ",
    "txt": "PENSIONE COMPLETA"
  },
  ...
}
```

**SOAP**

```xml
	<?xml version="1.0" encoding="UTF-8" ?>
	<getVideoRS>
		<response>
			{ "0": { "id": "AI ", "txt": "ALL INCLUSIVE" }, "1": { "id": "BB ", "txt": "PERNOTTAMENTO E 1a COLAZ." }, "2": { "id": "HB ", "txt": "MEZZA PENSIONE" }, "3": { "id": "FB ", "txt": "PENSIONE COMPLETA" }, ... }
		</response>
	</getVideoRS>
```