#buyQuoteNR - Acquisto Preventivo

**Descrizione:** Tramite questa funzione è possibile acquistare un preventivo precedentemente generato dalla funzione getQuoteSSO senza registrare le tratte aeree. Questa funzione è identica alla precedente se non per l'assenza dell'array routes. 


**Esempio Request:** Si supponga di aver generato in precedenza un preventivo con id_session 130315934959000005169574 e id_quote 2113970

**REST** 
```json
{
	"idSessione": "130315934959000005169574",
	"idQuote": "2113970"
}
```

**SOAP**
	
	<buyQuoteNrRQ>
		<idSessione>130315934959000005169574</idSessione>
		<idQuote>2113970</idQuote>		
	</buyQuoteNrRQ>

**Input:**:
- id_session: identificativo della sessione; è il valore idSessione restituito dalla funzione getQuoteSS; obbligatorio
- id_quote: identificativo del preventivo; è il valore numPreventivo restituito dalla funzione getQuoteSSO; obbligatorio


**Esempio Response:**

**REST (esito positivo)**
```json
{
	"status": "OK",
	"cod_pratica": "1328484",
	"prezzo": "553,50",
	"prezzoPsPlus": "123,50",
	"commissioni": "0",
	"netto": 0
}
```

**REST (esito negativo)**
```json
{
	"status": "KO",
	"message": "Impossibile confermare un preventivo: CNF0002 - PRATICA NON TROVATA"
}
```

**SOAP (esito positivo)**

	<?xml version="1.0" encoding="UTF-8" ?>
	<buyQuoteNrRS>
		<response>
			{ "status": "OK", "cod_pratica": "1328484", "prezzo": "553,50", "prezzoPsPlus": "123,50", "commissioni": "0", "netto": 0 }
		</response>
	</buyQuoteNrRS>


Parametri:
- **status**: identifica l'esito dell'operazione
- **cod_pratica**: indica l'identificativo della pratica
- **prezzo**: importo totale
- **prezzoPsPlus**: importo dell'assicurazione Prenota Sicuro Plus
- **commissioni**
- **netto**

**SOAP (esito negativo)**

	<?xml version="1.0" encoding="UTF-8" ?>
	<buyQuoteNrRS>
		<response>
			{ "status": "KO", "message": "Impossibile confermare un preventivo: CNF0002 - PRATICA NON TROVATA" }
		</response>
	</buyQuoteNrRS>