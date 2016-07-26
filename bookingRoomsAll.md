#bookingRoomsAll

**Descrizione:** Questa funzione serve ad effettuare l'acuisto di un pacchetto: in caso di prenotazione valida

**Esempio Request:** 

**REST** 
```json
{
	"username": "00100",
	"password": "XXXXXX",
	"codice_struttura": "001MSS72047H",
	"data_inizio": "2013-12-11",
	"data_fine": "2013-12-25",
	"key_hotel": "MAI78706",
	"rooms": [
		{
			"codice_hid": "DB",
			"codice_trattamento": "AI",
			"persons": [
				{
					"title": "Mr",
					"name": "Test1",
					"surname": "TestSurname",
					"born": "1976-08-26",
					"phone": "",
					"cf": ""
				},
				{
					"title": "Ms",
					"name": "Test2",
					"surname": "Test2Surname",
					"born": "1974-08-26",
					"phone": "",
					"cf": ""
				}
			]
		},
		{
			"codice_hid": "AI",
			"codice_trattamento": "C3",
			"persons": [
				{
					"title": "Mr",
					"name": "Test1",
					"surname": "TestSurname",
					"born": "1976-08-26",
					"phone": "",
					"cf": ""
				}
			]
		}
	],
	"psplus": true,
	"key_volo_andata": "000247340",
	"classe_volo_1": "Y",
	"key_volo_ritorno": "000247373"
}
```

**SOAP** 

	<bookingRoomsRQ>
		<username>00100</username>
		<password>XXXXXX</password>
		<codice_struttura>001MSS72047H</codice_struttura>
		<data_inizio>2013-12-11</data_inizio>
		<data_fine>2013-12-25</data_fine>
		<rooms>
			<room>
				<codice_hid>DB</codice_hid>
				<codice_trattamento>AI</codice_trattamento>
				<persons>
					<person>
						<title>Mr</title>
						<name>Test1</name>
						<surname>TestSurname</surname>
						<born>1976-08-26</born>
						<phone></phone>
						<cf></cf>
					</person>
					<person>
						<title>Ms</title>
						<name>Test2</name>
						<surname>Test2Surname</surname>
						<born>1974-08-26</born>
						<phone></phone>
						<cf></cf>
					</person>
				</persons>
			</room>
			<room>
				<codice_hid>AI</codice_hid>
				<codice_trattamento>C3</codice_trattamento>
				<persons>
					<person>
						<title>Mr</title>
						<name>Test1</name>
						<surname>TestSurname</surname>
						<born>1976-08-26</born>
						<phone></phone>
						<cf></cf>
					</person>
				</persons>
			</room>
		</rooms>
		<psplus>true</psplus>
		<key_volo_andata>000247340</key_volo_andata>
		<classe_volo_1>Y</classe_volo_1>
		<key_volo_ritorno>000247373</key_volo_ritorno>
	</bookingRoomsRQ> 

**Input:**
- **username/password:** username e password assegnati
- **data_inizio/fine:** data di inizio/fine soggiorno richiesta; formato YYYY-MM-DD (2012-07-10)
- **key_hotel:** codice identificativo della struttura presso la quale si desidera prenotare; è un valore associato ad ogni struttura; ottenuto dalla funzione "checkRooms" (attributo key_hote)
- **rooms:** array di room; contenenti informazioni sulle singole stanze ed i dati anagrafici degli ospiti (Persons).
	- **codice_hid**: codice della stanza (ricevuto dalla "checkRooms")
	- **codice_trattamento**: codice del trattamento (ricevuto dalla "checkRooms")
	- **persons**: contiene i dettagli anagrafici degli ospiti e sarà necessario creare una classe Persons per ogni stanza, ognuna di queste conterrà tante classi Person quanti sono gli ospiti per cui viene effettuato il booking. Nell'esempio che segue si richiedono due stanze rispettivamente con due e una persona:
		- **title**: identifica il titolo dell'ospite e deve essere uno dei seguenti valori: MR, MS, Sig.ra, Sig. Può essere vuoto se l'ospite in questione è un bambino (meno di 12 anni), altrimenti è sempre obbligatorio
		- **name**: nome dell'ospite; obbligatorio
		- **surname**: il cognome dell'ospite; obbligatorio
		- **born**: data di nascita dell'ospite nel formato YYYY-MM-DD; obbligatorio;
		- **phone**: numero di telefono dell'ospite; può essere vuoto, ma deve essere sempre dichiarato;
		- **cf**: codice fiscale dell'ospite; può essere vuoto, ma deve essere sempre dichiarato
- **psplus**: facoltativo; se non settato il sistema imposta il suo valore a true; serve per considerare o meno l'importo per l'assicurazione facoltativa (Prenota Sicuro Plus)
- **keyTransfertA**: facoltativo; indica l'eventuale codice del transfert dall'aeroporto alla struttura alberghiera; corrisponde al codice keyvendita restituito dalla funzione getTransfert
- **keyTransfertR**: facoltativo; indica l'eventuale codice del transfert dalla struttura alberghiera all'aeroporto; corrisponde al codice keyvendita restituito dalla funzione getTransfert.


**Esempio Response:**

**REST (esito positivo)**
```json
{
	"status": "OK",
	"cod_pratica": "1374956",
	"prezzo": "1.295,42",
	"prezzoPsPlus": 0,
	"commissioni": "42.45",
	"netto": 1,
	"andataCodVolo": "JN 2625 Y 19:10 23:30",
	"andataAerPartenza": "BLQ",
	"andataAerArrivo": "RMF",
	"andataCodOperatore": "JN",
	"andataClasseVolo": "Y",
	"andataDataPartenza": "2013-11-25 19:10",
	"andataDataArrivo": "2013-11-01 23:30",
	"ritornoCodVolo": "JN 2626 Y 13:20 17:50",
	"ritornoAerPartenza": "RMF",
	"ritornoAerArrivo": "BLQ",
	"ritornoCodOperatore": "JN",
	"ritornoClasseVolo": "Y",
	"ritornoDataPartenza": "2013-12-01 13:20",
	"ritornoDataArrivo": "2013-12-01 17:50"	
}
```

**REST (esito negativo)**
```json
{
	"error": "Impossibile generare un preventivo: PRV0021 - DATI ERRATI NELLA 1 SISTEMAZIONE RICHIESTA"
}
```

**SOAP (esito positivo)**

	<?xml version="1.0" encoding="UTF-8" ?>
	<bookingRoomsAllRS>
		<response>
			{ "status": "OK", "cod_pratica": "1374956", "prezzo": "1.295,42", "prezzoPsPlus": 0, "commissioni": "42.45", "netto": 1, "andataCodVolo": "JN 2625 Y 19:10 23:30", "andataAerPartenza": "BLQ", "andataAerArrivo": "RMF", "andataCodOperatore": "JN", "andataClasseVolo": "Y", "andataDataPartenza": "2013-11-25 19:10", "andataDataArrivo": "2013-11-01 23:30", "ritornoCodVolo": "JN 2626 Y 13:20 17:50", "ritornoAerPartenza": "RMF", "ritornoAerArrivo": "BLQ", "ritornoCodOperatore": "JN", "ritornoClasseVolo": "Y", "ritornoDataPartenza": "2013-12-01 13:20", "ritornoDataArrivo": "2013-12-01 17:50" }
		</response>
	</bookingRoomsAllRS>


**SOAP (esito negativo)**

	<?xml version="1.0" encoding="UTF-8" ?>
	<bookingRoomsAllRS>
		<response>
			{ "error": "Impossibile generare un preventivo: PRV0021 - DATI ERRATI NELLA 1 SISTEMAZIONE RICHIESTA" }
		</response>
	</bookingRoomsAllRS>

**Output**:

Descrizione campi:
- **status**: indica l'esito della registrazione della pratica
- **cod_pratica**: riferimento alla pratica appena registrata
- **prezzo**: totale pagato dall'acquirente (comprende l'eventuale Prenota Sicuro Plus incluso)
- **prezzoPsPlus**: importo del Prenota Sicuro Plus (se scelto)
- **commissioni**: indica l'importo delle commissioni legate all'agenzia richiedente
- **netto**: indica se il prezzo totale è netto o meno
- i restanti campi sono autoesplicativi e descrivono le informazioni associate ai voli

Nella definizione delle stanze viene usato il parametro **codice_hid**, che indica il codice associato alla camera da riservare. Nell'esempio c'è una sola stanza doppia **DB**. Questi parametri sono restituiti dalla chiamata checkRoomsAll.