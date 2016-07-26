#bookingRooms

**Descrizione:** La prenotazione avviene con la chiamata alla funzione "bookingRooms": in caso di prenotazione valida, vengono restituiti il **codice pratica**, il **prezzo total**, le **commissioni** e **se il prezzo è netto l'eventuale costo dell'assicurazione facoltativo**, altrimenti viene comunicato un messaggio di errore.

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
	"keyTransfertA": "1130703ASSHHSSMMTA03000000001000000000",
	"keyTransfertR": "1130715ASSHHSSMMTB01000000001000000000"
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
		<keyTransfertA>1130703ASSHHSSMMTA03000000001000000000</keyTransfertA>
		<keyTransfertR>1130715ASSHHSSMMTB01000000001000000000</keyTransfertR>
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
	"cod_pratica": "1326925",
	"prezzo": "544,50",
	"prezzoPsPlus": "123,50",
	"commissioni": "17.30",
	"netto": 1
}
```

**REST (esito negativo)**

{
"error": "Impossibile generare un riepilogo di prenotazione: Non prevista o non disponibile la sistemazione"
}


**SOAP (esito positivo)**

	<?xml version="1.0" encoding="UTF-8" ?>
	<bookingRoomsRS>
		<response>
			{ "status": "OK", "cod_pratica": "1326925", "prezzo": "544,50", "prezzoPsPlus": "123,50", "commissioni": "17.30", "netto": 1 }
		</response>
	</bookingRoomsRS>


**SOAP (esito negativo)**

	<?xml version="1.0" encoding="UTF-8" ?>
	<bookingRoomsRS>
		<response>
			{ "error": "Impossibile generare un riepilogo di prenotazione: Non prevista o non disponibile la sistemazione" }
		</response>
	</bookingRoomsRS>

**Output**:
- **status**: indica l'esito della registrazione della pratica
- **cod_pratica**: riferimento alla pratica appena registrata
- **prezzo**: totale pagato dall'acquirente (comprende l'eventuale Prenota Sicuro Plus incluso e l'eventuale costo dei transferts)
- **prezzopsPlus**: importo del Prenota Sicuro Plus (se scelto)
- **commissioni**: indica l'importo delle commissioni legate all'agenzia richiedente
- **netto**: indica se il prezzo totale è netto o meno

**N.B.:**: il prezzo potrebbe differire da quello restituito da checkRooms nel momento in cui siano presenti degli sconti (come in questo caso). Nell'esempio il valore di prezzo è pari a 544,50 €, mentre se sommiamo i totali delle due stanze ottenute da "checkRooms" abbiamo 553,10 €. La differenza è da imputarsi ad uno sconto di circa 9,00€ (sconto under 30). Stesso discorso dicasi per le commissioni: non saranno più 17,75€ (sommando i due campi di checkRooms commissione_imp) ma sarà 17,30€: questo valore si ottiene sottraendo a 17,75€ il 5% (la percentuale delle commissioni) allo sconto applicato (in questo caso 9,00€).

Nella definizione delle stanze viene utilizzato il parametro **codice_hid**, che indica il codice associato alla camera da riservare. nell'esempio ci sono una doppia **DB** e una traipla **C3**. Questi parametri sono restituiti dalla chiamata checkRooms.