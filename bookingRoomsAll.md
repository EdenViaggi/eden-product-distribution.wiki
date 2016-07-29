**Descrizione:**

Questa funzione serve ad effettuare l'acuisto di un pacchetto volo più soggiorno: in caso di prenotazione valida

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
               "codice_hid":"DB VA4",
               "codice_trattamento":"HAI",
               "persons":[  
                  {  
                     "title":"Sig.",
                     "name":"prova",
                     "surname":"prova",
                     "born":"1975-01-06",
                     "phone":"+383382742333",
                     "cf":""
                  },
                  {
                    "title": "Sig.ra",
                    "name": "prova",
                    "surname": "prova",
                    "born": "1976-08-26",
                    "phone": "",
                    "cf": ""
                  }
               ]
            }
         ],
         "psplus":true,
         "key_volo_andata": "000627975",
         "classe_volo_1": "Y",
         "key_volo_ritorno": "000628377"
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
				<codice_hid>DB VA4</codice_hid>
				<codice_trattamento>HAI</codice_trattamento>
				<persons>
					<person>
						<title>Sig.</title>
						<name>prova</name>
						<surname>prova</surname>
						<born>1975-01-06</born>
						<phone>+383382742333</phone>
						<cf></cf>
					</person>
					<person>
						<title>Sig.ra</title>
						<name>prova</name>
						<surname>prova</surname>
						<born>1976-08-26</born>
						<phone></phone>
						<cf></cf>
					</person>
				</persons>
			</rooms>
			<psplus>true</psplus>
			<key_volo_andata>000627975</key_volo_andata>
			<classe_volo_1>Y</classe_volo_1>
			<key_volo_ritorno>000628377</key_volo_ritorno>
		</core>
	</1>
```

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
  "status": "OK",
  "cod_pratica": "3248964",
  "prezzo": "1.348,66",
  "prezzoPsPlus": "52,60",
  "andataCodVolo": "IG  7804 Y 21:05  2:10",
  "andataAerPartenza": "MXP",
  "andataAerArrivo": "SSH",
  "andataCodOperatore": "IG  7804 Y 21:05  2:10",
  "andataClasseVolo": "Y",
  "andataDataPartenza": "2016-10-09 09:05",
  "andataDataArrivo": "2016-10-10 02:10",
  "ritornoCodVolo": "IG  7805 Y  0:30  4:05",
  "ritornoAerPartenza": "SSH",
  "ritornoAerArrivo": "MXP",
  "ritornoCodOperatore": "IG  7805 Y  0:30  4:05",
  "ritornoClasseVolo": "Y",
  "ritornoDataPartenza": "2016-10-17 12:30",
  "ritornoDataArrivo": "2016-10-17 04:05",
  "commissioni": "",
  "netto": "1"
}
```

**SOAP (esito positivo)**
```xml
	<?xml version="1.0" encoding="UTF-8" ?>
	<bookingRoomsAllRS>
		<response>
			{ "status": "OK", "cod_pratica": "3248964", "prezzo": "1.348,66", "prezzoPsPlus": "52,60", "andataCodVolo": "IG 7804 Y 21:05 2:10", "andataAerPartenza": "MXP", "andataAerArrivo": "SSH", "andataCodOperatore": "IG 7804 Y 21:05 2:10", "andataClasseVolo": "Y", "andataDataPartenza": "2016-10-09 09:05", "andataDataArrivo": "2016-10-10 02:10", "ritornoCodVolo": "IG 7805 Y 0:30 4:05", "ritornoAerPartenza": "SSH", "ritornoAerArrivo": "MXP", "ritornoCodOperatore": "IG 7805 Y 0:30 4:05", "ritornoClasseVolo": "Y", "ritornoDataPartenza": "2016-10-17 12:30", "ritornoDataArrivo": "2016-10-17 04:05", "commissioni": "", "netto": "1" }
		</response>
	</bookingRoomsAllRS>
```

**Output**:

Descrizione campi:
- **status**: indica l'esito della registrazione della pratica
- **cod_pratica**: riferimento alla pratica appena registrata
- **prezzo**: totale pagato dall'acquirente (comprende l'eventuale Prenota Sicuro Plus incluso)
- **prezzoPsPlus**: importo del Prenota Sicuro Plus (se scelto)
- **commissioni**: indica l'importo delle commissioni legate all'agenzia richiedente
- **netto**: indica se il prezzo totale è netto o meno
- i restanti campi sono autoesplicativi e descrivono le informazioni associate ai voli

**NB:** Il prezzo potrebbe differire da quello restituito da *checkRoomsAll* nel momento in cui fossero presenti degli sconti.

**Esempio Request & Response esito negativo: codice_hid errato**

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
         "data_fine":"2016-10-10",
         "key_hotel":"MSS82865",
         "rooms":[  
            {  
               "codice_hid":"DB VA4",
               "codice_trattamento":"HAI",
               "persons":[  
                  {  
                     "title":"Sig.",
                     "name":"prova",
                     "surname":"prova",
                     "born":"1975-01-06",
                     "phone":"+383382742333",
                     "cf":""
                  },
                  {
                    "title": "Sig.ra",
                    "name": "prova",
                    "surname": "prova",
                    "born": "1976-08-26",
                    "phone": "",
                    "cf": ""
                  }
               ]
            }
         ],
         "psplus":true,
         "key_volo_andata": "000627975",
         "classe_volo_1": "Y",
         "key_volo_ritorno": "000628377"
      }
   }
]

{
  "Error": "Volo richiesto non disponibile"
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
			<data_fine>2016-10-10</data_fine>
			<key_hotel>MSS82865</key_hotel>
			<rooms>
				<codice_hid>DB VA4</codice_hid>
				<codice_trattamento>HAI</codice_trattamento>
				<persons>
					<person>
						<title>Sig.</title>
						<name>prova</name>
						<surname>prova</surname>
						<born>1975-01-06</born>
						<phone>+383382742333</phone>
						<cf></cf>
					</person>
					<person>
						<title>Sig.ra</title>
						<name>prova</name>
						<surname>prova</surname>
						<born>1976-08-26</born>
						<phone></phone>
						<cf></cf>
					</person>
				</persons>
			</rooms>
			<psplus>true</psplus>
			<key_volo_andata>000627975</key_volo_andata>
			<classe_volo_1>Y</classe_volo_1>
			<key_volo_ritorno>000628377</key_volo_ritorno>
		</core>
	</1>

	<?xml version="1.0" encoding="UTF-8" ?>
	<bookingRoomsAllRS>
		<response>
			{ "Error": "Volo richiesto non disponibile" }
		</response>
	</bookingRoomsAllRS>
```