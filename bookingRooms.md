**Descrizione:**

La prenotazione di un soggiorno avviene con la chiamata alla funzione "bookingRooms": in caso di prenotazione valida, vengono restituiti il **codice pratica**, il **prezzo total**, le **commissioni** e **se il prezzo è netto l'eventuale costo dell'assicurazione facoltativo**, altrimenti viene comunicato un messaggio di errore.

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
         "data_inizio":"2016-10-02",
         "data_fine":"2016-10-09",
         "key_hotel":"HMY79202",
         "rooms":[  
            {  
               "codice_hid":"TB PIN",
               "codice_trattamento":"BB",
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
         "keyTransfertA":"1130703ASSHHSSMMTA03000000001000000000",
         "keyTransfertR":"1130715ASSHHSSMMTB01000000001000000000"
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
			<data_inizio>2016-10-02</data_inizio>
			<data_fine>2016-10-09</data_fine>
			<key_hotel>HMY79202</key_hotel>
			<rooms>
				<codice_hid>TB PIN</codice_hid>
				<codice_trattamento>BB</codice_trattamento>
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
			<keyTransfertA>1130703ASSHHSSMMTA03000000001000000000</keyTransfertA>
			<keyTransfertR>1130715ASSHHSSMMTB01000000001000000000</keyTransfertR>
		</core>
	</1>
	

```
	
**Input:**
- **auth:**
	- **username/password:** username e password assegnati
- **core:**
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
  "cod_pratica": "3248962",
  "prezzo": "676,58",
  "prezzoPsPlus": "41,10",
  "commissioni": "",
  "netto": 1
}
```

**SOAP (esito positivo)**
```xml
	<?xml version="1.0" encoding="UTF-8" ?>
	<bookingRoomsRS>
		<response>
			{ "status": "OK", "cod_pratica": "3248962", "prezzo": "676,58", "prezzoPsPlus": "41,10", "commissioni": "", "netto": 1 }
		</response>
	</bookingRoomsRS>
```

**Output**:
- **status**: indica l'esito della registrazione della pratica
- **cod_pratica**: riferimento alla pratica appena registrata
- **prezzo**: totale pagato dall'acquirente (comprende l'eventuale Prenota Sicuro Plus incluso e l'eventuale costo dei transferts)
- **prezzopsPlus**: importo del Prenota Sicuro Plus (se scelto)
- **commissioni**: indica l'importo delle commissioni legate all'agenzia richiedente
- **netto**: indica se il prezzo totale è netto o meno

**N.B.:**: il prezzo potrebbe differire da quello restituito da checkRooms nel momento in cui siano presenti degli sconti (come in questo caso). Nell'esempio il valore di prezzo è pari a 544,50 €, mentre se sommiamo i totali delle due stanze ottenute da "checkRooms" abbiamo 553,10 €. La differenza è da imputarsi ad uno sconto di circa 9,00€ (sconto under 30). Stesso discorso dicasi per le commissioni: non saranno più 17,75€ (sommando i due campi di checkRooms commissione_imp) ma sarà 17,30€: questo valore si ottiene sottraendo a 17,75€ il 5% (la percentuale delle commissioni) allo sconto applicato (in questo caso 9,00€).

**Esempio Request & Response esito negativo: codice_hid errato**

**REST (esito positivo)**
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
         "data_inizio":"2016-10-02",
         "data_fine":"2016-10-09",
         "key_hotel":"HMY79202",
         "rooms":[  
            {  
               "codice_hid":"asdf",
               "codice_trattamento":"BB",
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
         "keyTransfertA":"1130703ASSHHSSMMTA03000000001000000000",
         "keyTransfertR":"1130715ASSHHSSMMTB01000000001000000000"
      }
   }
]

{
  "Error": "DATI ERRATI NELLA 1 SISTEMAZIONE RICHIESTA"
}
```

**SOAP (esito positivo)**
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
			<data_inizio>2016-10-02</data_inizio>
			<data_fine>2016-10-09</data_fine>
			<key_hotel>HMY79202</key_hotel>
			<rooms>
				<codice_hid>asdf</codice_hid>
				<codice_trattamento>BB</codice_trattamento>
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
			<keyTransfertA>1130703ASSHHSSMMTA03000000001000000000</keyTransfertA>
			<keyTransfertR>1130715ASSHHSSMMTB01000000001000000000</keyTransfertR>
		</core>
	</1>

	<?xml version="1.0" encoding="UTF-8" ?>
	<bookingRoomsRS>
		<response>
			{ "Error": "DATI ERRATI NELLA 1 SISTEMAZIONE RICHIESTA" }
		</response>
	</bookingRoomsRS>
```