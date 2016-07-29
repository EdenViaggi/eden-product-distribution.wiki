**Descrizione:**

Permette di ottenere un dettaglio delle righe pratica nei preventivi volo + soggiorno. Nel flusso logico di prenotazione viene inserita dopo la chiamata checkRoomsAll, una volta individuata la sistemazione desiderata.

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
         "data_inizio":"2016-10-09",
         "data_fine":"2016-10-16",
         "key_hotel":"MSS82865",
         "rooms":[  
            {  
               "codice_hid":"C3 VA4",
               "codice_trattamento":"AI",
               "persons":[  
                  {  
                     "title":"Sig.",
                     "name":"prova",
                     "surname":"prova",
                     "born":"1975-12-05",
                     "phone":"",
                     "cf":""
                  },
                  {  
                     "title":"Sig.ra",
                     "name":"prova",
                     "surname":"prova",
                     "born":"1985-06-01",
                     "phone":"",
                     "cf":""
                  },
                  {  
                     "title":"Sig.ra",
                     "name":"prova",
                     "surname":"prova",
                     "born":"1985-06-01",
                     "phone":"",
                     "cf":""
                  }
               ]
            }
         ],
         "psplus":true,
         "key_volo_andata":"000627975",
         "classe_volo_1":"Y",
         "key_volo_ritorno":"000628377"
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
			<data_inizio>2016-10-09</data_inizio>
			<data_fine>2016-10-16</data_fine>
			<key_hotel>MSS82865</key_hotel>
			<rooms>
				<codice_hid>C3 VA4</codice_hid>
				<codice_trattamento>AI</codice_trattamento>
				<rooms>
					<person>
					<title>Sig.</title>
					<name>prova</name>
					<surname>prova</surname>
					<born>1975-12-05</born>
					<phone></phone>
					<cf></cf>
				</person>
				<person>
					<title>Sig.ra</title>
					<name>prova</name>
					<surname>prova</surname>
					<born>1985-06-01</born>
					<phone></phone>
					<cf></cf>
				</person>
				<person>
					<title>Sig.ra</title>
					<name>prova</name>
					<surname>prova</surname>
					<born>1985-06-01</born>
					<phone></phone>
					<cf></cf>
				</person>
				</rooms>
			</rooms>
			<psplus>true</psplus>
			<key_volo_andata>000627975</key_volo_andata>
			<classe_volo_1>Y</classe_volo_1>
			<key_volo_ritorno>000628377</key_volo_ritorno>
		</core>
	</1>
```

**Input:**
- **auth:**
	- **username/password:** username e password assegnati
- **core:**
	- **data_inizio/fine:** data di inizio/fine soggiorno richiesta; formato YYYY-MM-DD (2012-07-10)
	- **key_hotel:** codice identificativo della struttura presso la quale si desidera prenotare; è un valore associato ad ogni struttura; ottenuto dalla funzione "checkRoomsAll" (attributo key_hote)
	- **rooms:** array di room; contenenti informazioni sulle singole stanze ed i dati anagrafici degli ospiti (Persons).
		- **codice_hid**: codice della stanza (ricevuto dalla "checkRoomsAll")
		- **codice_trattamento**: codice del trattamento (ricevuto dalla "checkRoomsAll")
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
  "status": "OK",
  "idSessione": "160729929748000016375038",
  "numPreventivo": "3569391",
  "totalePreventivo": "1875,15",
  "righePreventivo": [
    {
      "tipo": "Volo Andata",
      "quantita": "  3",
      "importo": "",
      "segno": "",
      "descrizione": "Volo MILANO MALPENSA/SHARM EL SHEIKH ",
      "in": "09/10/16",
      "out": "10/10/16",
      "Commissionabile": "N"
    },
    {
      "tipo": "Descrizione",
      "quantita": "",
      "importo": "",
      "segno": "",
      "descrizione": "IG  7804 Y 21:05  2:10 ",
      "Commissionabile": "N"
    },
    {
      "tipo": "Descrizione",
      "quantita": "",
      "importo": "",
      "segno": "",
      "descrizione": "Trattasi di volo ITC ",
      "Commissionabile": "N"
    },
    {
      "tipo": "Voci varie",
      "quantita": "  3",
      "importo": "337,53",
      "segno": "+",
      "descrizione": "Oneri ADULTI ",
      "in": "09/10/16",
      "Commissionabile": "N"
    },
    {
      "tipo": "Transfert",
      "quantita": "  1",
      "importo": "",
      "segno": "=",
      "descrizione": "Transfer ",
      "in": "10/10/16",
      "Commissionabile": "N"
    },
    {
      "tipo": "Soggiorno",
      "quantita": "",
      "importo": "1395,00",
      "segno": "+",
      "descrizione": "82865 DREAMS VACATION RESORT tr. AI Loc. SHARM EL SHEIKH - Pag.    33 ",
      "in": "09/10/16",
      "out": "16/10/16",
      "cod_struttura": "82865",
      "nome_struttura": "DREAMS VACATION RESORT",
      "ind_struttura": "UM EL SID CLIFF",
      "loc_struttura": "SHARM EL SHEIKH",
      "naz_struttura": "EGY",
      "trattamento": "AI",
      "Commissionabile": "Y",
      "Perc_commissioni": 12
    },
    {
      "tipo": "Descrizione",
      "quantita": "  1",
      "importo": "",
      "segno": "",
      "descrizione": "  3 pax in Camera 3 persone          Camere Vacation 4 stelle ",
      "Commissionabile": "N"
    },
    {
      "tipo": "Sconto",
      "quantita": "  1",
      "importo": "42,00",
      "segno": "-",
      "descrizione": "RIDUZ. 3° ADULTO ",
      "Commissionabile": "Y",
      "Perc_commissioni": 13
    },
    {
      "tipo": "Sconto",
      "quantita": "  3",
      "importo": "84,00",
      "segno": "-",
      "descrizione": "RIDUZ. CAMERE VACATION ",
      "Commissionabile": "Y",
      "Perc_commissioni": 13
    },
    {
      "tipo": "Transfert",
      "quantita": "  1",
      "importo": "",
      "segno": "=",
      "descrizione": "Transfer ",
      "out": "16/10/16",
      "Commissionabile": "N"
    },
    {
      "tipo": "Volo Ritorno",
      "quantita": "  3",
      "importo": "",
      "segno": "",
      "descrizione": "Volo SHARM EL SHEIKH/MILANO MALPENSA ",
      "in": "17/10/16",
      "Commissionabile": "N"
    },
    {
      "tipo": "Descrizione",
      "quantita": "",
      "importo": "",
      "segno": "",
      "descrizione": "IG  7805 Y  0:30  4:05 ",
      "Commissionabile": "N"
    },
    {
      "tipo": "Descrizione",
      "quantita": "",
      "importo": "",
      "segno": "",
      "descrizione": "Trattasi di volo ITC ",
      "Commissionabile": "N"
    },
    {
      "tipo": "Assicurazione Obbligatoria",
      "quantita": "  3",
      "importo": "342,00",
      "segno": "+",
      "descrizione": "Prenota Sicuro ",
      "Commissionabile": "N"
    },
    {
      "tipo": "Assicurazione facoltativa",
      "quantita": "  3",
      "importo": "78,90",
      "segno": "+",
      "descrizione": "Prenota Sicuro PLUS (facoltativo) ",
      "Commissionabile": "N"
    },
    {
      "tipo": "Voci varie",
      "quantita": "  1",
      "importo": "152,28",
      "segno": "-",
      "descrizione": "RIDUZIONE Q.N. ",
      "Commissionabile": "N"
    }
  ],
  "commissioni": "0",
  "netto": "1"
}
```

**SOAP (esito positivo)**
```xml
	<?xml version="1.0" encoding="UTF-8" ?>
	<quoteRoomsAllRS>
		<response>
			{ "status": "OK", "idSessione": "160729929748000016375038", "numPreventivo": "3569391", "totalePreventivo": "1875,15", "righePreventivo": [ { "tipo": "Volo Andata", "quantita": " 3", "importo": "", "segno": "", "descrizione": "Volo MILANO MALPENSA/SHARM EL SHEIKH ", "in": "09/10/16", "out": "10/10/16", "Commissionabile": "N" }, { "tipo": "Descrizione", "quantita": "", "importo": "", "segno": "", "descrizione": "IG 7804 Y 21:05 2:10 ", "Commissionabile": "N" }, { "tipo": "Descrizione", "quantita": "", "importo": "", "segno": "", "descrizione": "Trattasi di volo ITC ", "Commissionabile": "N" }, { "tipo": "Voci varie", "quantita": " 3", "importo": "337,53", "segno": "+", "descrizione": "Oneri ADULTI ", "in": "09/10/16", "Commissionabile": "N" }, { "tipo": "Transfert", "quantita": " 1", "importo": "", "segno": "=", "descrizione": "Transfer ", "in": "10/10/16", "Commissionabile": "N" }, { "tipo": "Soggiorno", "quantita": "", "importo": "1395,00", "segno": "+", "descrizione": "82865 DREAMS VACATION RESORT tr. AI Loc. SHARM EL SHEIKH - Pag. 33 ", "in": "09/10/16", "out": "16/10/16", "cod_struttura": "82865", "nome_struttura": "DREAMS VACATION RESORT", "ind_struttura": "UM EL SID CLIFF", "loc_struttura": "SHARM EL SHEIKH", "naz_struttura": "EGY", "trattamento": "AI", "Commissionabile": "Y", "Perc_commissioni": 12 }, { "tipo": "Descrizione", "quantita": " 1", "importo": "", "segno": "", "descrizione": " 3 pax in Camera 3 persone Camere Vacation 4 stelle ", "Commissionabile": "N" }, { "tipo": "Sconto", "quantita": " 1", "importo": "42,00", "segno": "-", "descrizione": "RIDUZ. 3° ADULTO ", "Commissionabile": "Y", "Perc_commissioni": 13 }, { "tipo": "Sconto", "quantita": " 3", "importo": "84,00", "segno": "-", "descrizione": "RIDUZ. CAMERE VACATION ", "Commissionabile": "Y", "Perc_commissioni": 13 }, { "tipo": "Transfert", "quantita": " 1", "importo": "", "segno": "=", "descrizione": "Transfer ", "out": "16/10/16", "Commissionabile": "N" }, { "tipo": "Volo Ritorno", "quantita": " 3", "importo": "", "segno": "", "descrizione": "Volo SHARM EL SHEIKH/MILANO MALPENSA ", "in": "17/10/16", "Commissionabile": "N" }, { "tipo": "Descrizione", "quantita": "", "importo": "", "segno": "", "descrizione": "IG 7805 Y 0:30 4:05 ", "Commissionabile": "N" }, { "tipo": "Descrizione", "quantita": "", "importo": "", "segno": "", "descrizione": "Trattasi di volo ITC ", "Commissionabile": "N" }, { "tipo": "Assicurazione Obbligatoria", "quantita": " 3", "importo": "342,00", "segno": "+", "descrizione": "Prenota Sicuro ", "Commissionabile": "N" }, { "tipo": "Assicurazione facoltativa", "quantita": " 3", "importo": "78,90", "segno": "+", "descrizione": "Prenota Sicuro PLUS (facoltativo) ", "Commissionabile": "N" }, { "tipo": "Voci varie", "quantita": " 1", "importo": "152,28", "segno": "-", "descrizione": "RIDUZIONE Q.N. ", "Commissionabile": "N" } ], "commissioni": "0", "netto": "1" }
		</response>
	</quoteRoomsAllRS>
```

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


**Esempio con esito negativo:**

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
         "data_inizio":"2016-10-09",
         "data_fine":"2016-10-16",
         "key_hotel":"MSS82865",
         "rooms":[  
            {  
               "codice_hid":"qwer",
               "codice_trattamento":"AI",
               "persons":[  
                  {  
                     "title":"Sig.",
                     "name":"prova",
                     "surname":"prova",
                     "born":"1975-12-05",
                     "phone":"",
                     "cf":""
                  },
                  {  
                     "title":"Sig.ra",
                     "name":"prova",
                     "surname":"prova",
                     "born":"1985-06-01",
                     "phone":"",
                     "cf":""
                  },
                  {  
                     "title":"Sig.ra",
                     "name":"prova",
                     "surname":"prova",
                     "born":"1985-06-01",
                     "phone":"",
                     "cf":""
                  }
               ]
            }
         ],
         "psplus":true,
         "key_volo_andata":"000627975",
         "classe_volo_1":"Y",
         "key_volo_ritorno":"000628377"
      }
   }
]


{
  "Error": "DATI ERRATI NELLA 1 SISTEMAZIONE RICHIESTA"
}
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
			<data_inizio>2016-10-09</data_inizio>
			<data_fine>2016-10-16</data_fine>
			<key_hotel>MSS82865</key_hotel>
			<rooms>
				<codice_hid>qwer</codice_hid>
				<codice_trattamento>AI</codice_trattamento>
				<rooms>
					<person>
					<title>Sig.</title>
					<name>prova</name>
					<surname>prova</surname>
					<born>1975-12-05</born>
					<phone></phone>
					<cf></cf>
				</person>
				<person>
					<title>Sig.ra</title>
					<name>prova</name>
					<surname>prova</surname>
					<born>1985-06-01</born>
					<phone></phone>
					<cf></cf>
				</person>
				<person>
					<title>Sig.ra</title>
					<name>prova</name>
					<surname>prova</surname>
					<born>1985-06-01</born>
					<phone></phone>
					<cf></cf>
				</person>
				</rooms>
			</rooms>
			<psplus>true</psplus>
			<key_volo_andata>000627975</key_volo_andata>
			<classe_volo_1>Y</classe_volo_1>
			<key_volo_ritorno>000628377</key_volo_ritorno>
		</core>
	</1>


	<?xml version="1.0" encoding="UTF-8" ?>
	<quoteRoomsAllRS>
		<response>
			{ "Error": "DATI ERRATI NELLA 1 SISTEMAZIONE RICHIESTA" }
		</response>
	</quoteRoomsAllRS>
```