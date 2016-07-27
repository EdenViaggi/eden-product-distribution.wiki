#getHotels - Anagrafica Strutture

**Descrizione:** Permette di ottenere tutte le informazioni anagrafiche sulle strutture di Eden Viaggi.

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

	<getHotelsRQ>
		<username>00100</username>
		<password>XXXXXX</password>
		<lang>it</lang>
	</getHotelsRQ>

**Input:**:
- username/password: username e password assegnati
- lang: facoltativo; lingua in cui si vogliono prelevare le informazioni


**Esempio Response:** 

**REST (esito positivo)** 
```json
{
	"0": {
		"id": "72145",
		"program": "MKR",
		"name": "Pensione Esperida",
		"type": "Aparthotel",
		"publication_name": "MARGO' GRECIA 2013",
		"publication_type": "margo_greciaturchia",
		"table_name": "",
		"category": "Chiavi 2 ",
		"indirizzo": ".",
		"zip_code": "",
		"latitude": "35.4748670",
		"longitude": "27.1908570",
		"phone": "",
		"fax": "",
		"number_of_rooms": "0",
		"currency": "EUR",
		"credit_card_accepted": "",
		"checkin_time": "",
		"checkout_time": "",
		"min_price": "",
		"max_price": "",
		"id_loc": "311"
	},
	...
}
```

**SOAP (esito positivo)**

	<?xml version="1.0" encoding="UTF-8" ?>
	<bookEdenFlyRS>
		<response>
			{ "0": { "id": "72145", "program": "MKR", "name": "Pensione Esperida", "type": "Aparthotel", "publication_name": "MARGO' GRECIA 2013", "publication_type": "margo_greciaturchia", "table_name": "", "category": "Chiavi 2 ", "indirizzo": ".", "zip_code": "", "latitude": "35.4748670", "longitude": "27.1908570", "phone": "", "fax": "", "number_of_rooms": "0", "currency": "EUR", "credit_card_accepted": "", "checkin_time": "", "checkout_time": "", "min_price": "", "max_price": "", "id_loc": "311" }, ... }
		</response>
	</bookEdenFlyRS>

Ogni blocco rappresenta una struttura con le proprie generalità. 

Il capo **id_loc** corrisponde alla località di appartenenza della struttura, per identificare esplicitamente il nome della località si faccia riferimento al campo **id** restituito dalla funzione **getPlaces**.