#quoteRoomsAll: richiesta preventivo volo + soggiorno

**Descrizione:** La presente chiamata permette di ottenere un dettaglio delle righe pratica nei preventivi volo + soggiorno. Nel flusso logico di prenotazione viene inserita dopo la chiamata checkRoomsAll, una volta individuata la sistemazione desiderata.

**Esempio Request:** 

**REST** 
```json
{
	"username": "00100",
	"password": "XXXXXX",
	"data_inizio": "2014-04-20",
	"data_fine": "2014-04-27",
	"key_hotel": "MML47746",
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
				},
				{
					"title": "Ms",
					"name": "Test2",
					"surname": "Test2Surname",
					"born": "1974-08-26",
					"phone": "",
					"cf": ""
				},
				{
					"title": "",
					"name": "TestChild",
					"surname": "TestSurnameChild",
					"born": "2008-07-03",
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

	<quoteRoomsAllRQ>
		<username>00100</username>
		<password>XXXXXX</password>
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
					<person>
						<title>Ms</title>
						<name>Test2</name>
						<surname>Test2Surname</surname>
						<born>1974-08-26</born>
						<phone></phone>
						<cf></cf>
					</person>
					<person>
						<title></title>
						<name>TestChild</name>
						<surname>TestSurnameChild</surname>
						<born>2008-07-03</born>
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
	</quoteRoomsAllRQ> 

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
- **key_volo_andata**: codice identificativo del volo di andata; si ottiene dalla funzione checkRoomsAll
- **classe_volo_1**: codice identificatiivo della classe dela volo; si ottiene dalla funizone checkRoomsAll
- **key_volo_ritorno**: codice identificativo del volo di ritorno; si ottiene dalla funzione checkRoomsAll


**Esempio Response:**

**REST (esito positivo)**
```json
{
	"status":"OK",
	"idSessione":"140217707542000005601830",
	"numPreventivo":"6804773",
	"totalePreventivo":"554,25",
	"righePreventivo": [
		{
			"tipo":"Volo Andata",
			"quantita":" 3",
			"importo":"174,00",
			"segno":"+",
			"descrizione":"Volo BOLOGNA/CAGLIARI"
		},
		{
			"tipo":"Descrizione",
			"quantita":"",
			"importo":"",
			"segno":"",
			"descrizione":"ISS 1656 Y 14:20 15:40"
		},
		{
			"tipo":"Descrizione",
			"quantita":"",
			"importo":"",
			"segno":"",
			"descrizione":"Trattasi di volo di Linea"
		},
		{
			"tipo":"Soggiorno",
			"quantita":"",
			"importo":"210,00",
			"segno":"+",
			"descrizione":"18960 IL BORGO DI PUNTA MARANA tr. NN",
			"in":"20/04/14",
			"out":"27/04/14",
			"cod_struttura":"18960",
			"nome_struttura":"IL BORGO DI PUNTA MARANA",
			"ind_struttura":"LOCALITA' PUNTA MARANA",
			"loc_struttura":"GOLFO DI MARINELLA",
			"naz_struttura":"I","trattamento":"NN"
		},
		{
			"tipo":"Descrizione",
			"quantita":" 1",
			"importo":"",
			"segno":"",
			"descrizione":" 3 pax in Monolocale 3 letti"
		},
		{
			"tipo":"Sconto","quantita":" 1",
			"importo":"21,00",
			"segno":"-",
			"descrizione":"Prenota prima fino al 31/03"
		},
		{
			"tipo":"Voci varie","quantita":" 3",
			"importo":"53,64",
			"segno":"+","descrizione":"Tasse ADULTI"
		},
		{
			"tipo":"Volo Ritorno",
			"quantita":" 3",
			"importo":"",
			"segno":"=",
			"descrizione":"Volo CAGLIARI/BOLOGNA"
		},
		{
			"tipo":"Descrizione",
			"quantita":"",
			"importo":"",
			"segno":"",
			"descrizione":"ISS 1653 Y 16:30 17:50"
		},
		{
			"tipo":"Descrizione",
			"quantita":"",
			"importo":"",
			"segno":"",
			"descrizione":"Trattasi di volo di Linea"
		},
		{
			"tipo":"Voci varie",
			"quantita":" 3",
			"importo":"38,61",
			"segno":"+",
			"descrizione":"Tasse ADULTI"
		},
		{
			"tipo":"Assicurazione Obbligatoria",
			"quantita":" 3",
			"importo":"99,00",
			"segno":"+",
			"descrizione":"Prenota Sicuro"
		}
	],
	"commissioni":0.00,
	"netto":1
}
```

**SOAP (esito positivo)**

	<?xml version="1.0" encoding="UTF-8" ?>
	<quoteRoomsAllRS>
		<response>
			{ "status":"OK", "idSessione":"140217707542000005601830", "numPreventivo":"6804773", "totalePreventivo":"554,25", "righePreventivo": [ { "tipo":"Volo Andata", "quantita":" 3", "importo":"174,00", "segno":"+", "descrizione":"Volo BOLOGNA/CAGLIARI" }, { "tipo":"Descrizione", "quantita":"", "importo":"", "segno":"", "descrizione":"ISS 1656 Y 14:20 15:40" }, { "tipo":"Descrizione", "quantita":"", "importo":"", "segno":"", "descrizione":"Trattasi di volo di Linea" }, { "tipo":"Soggiorno", "quantita":"", "importo":"210,00", "segno":"+", "descrizione":"18960 IL BORGO DI PUNTA MARANA tr. NN", "in":"20/04/14", "out":"27/04/14", "cod_struttura":"18960", "nome_struttura":"IL BORGO DI PUNTA MARANA", "ind_struttura":"LOCALITA' PUNTA MARANA", "loc_struttura":"GOLFO DI MARINELLA", "naz_struttura":"I","trattamento":"NN" }, { "tipo":"Descrizione", "quantita":" 1", "importo":"", "segno":"", "descrizione":" 3 pax in Monolocale 3 letti" }, { "tipo":"Sconto","quantita":" 1", "importo":"21,00", "segno":"-", "descrizione":"Prenota prima fino al 31/03" }, { "tipo":"Voci varie","quantita":" 3", "importo":"53,64", "segno":"+","descrizione":"Tasse ADULTI" }, { "tipo":"Volo Ritorno", "quantita":" 3", "importo":"", "segno":"=", "descrizione":"Volo CAGLIARI/BOLOGNA" }, { "tipo":"Descrizione", "quantita":"", "importo":"", "segno":"", "descrizione":"ISS 1653 Y 16:30 17:50" }, { "tipo":"Descrizione", "quantita":"", "importo":"", "segno":"", "descrizione":"Trattasi di volo di Linea" }, { "tipo":"Voci varie", "quantita":" 3", "importo":"38,61", "segno":"+", "descrizione":"Tasse ADULTI" }, { "tipo":"Assicurazione Obbligatoria", "quantita":" 3", "importo":"99,00", "segno":"+", "descrizione":"Prenota Sicuro" } ], "commissioni":0.00, "netto":1 }
		</response>
	</quoteRoomsAllRS>


**Output:**
- **status**: rappresenta l'esito della richiesta: se diverso da OK significa che la richiesta non è andata a buon fine
- **idSessione e numPreventivo**: sono i valori necessari per concludere l'acquisto di un preventivo mediante la funzione buyQuoteNr
- **totale_preventivo**: importo totale
- **righe_preventivo**: array di RighePreventivo:
	- **tipo**: definisce il contenuto stesso
	- **quantità**
	- **importo**
	- **segno dell'importo**
	- **descrizione estesa del blocco**
	Se vengono sommati gli importi contenuti nei vari blocchi(rispettando il segno) si otterrà l'importo contenuto in totale_preventivo
- **netto**: può assumere i valori 0 oppure 1, ed è riferito al prezzo
- **commissioni**: indica il valore della commissione in euro