**Descrizione:** 

Questa funzione usa i parametri reperiti con autenticazione SSO nel pannello Eden PAE.
Serve per verificare la reale disponibilità delle stanze, mostrando le diverse tipologie e caratteristiche delle stesse.

**Esempio Request:** Richiesta di una stanza per 2 adulti e una stanza per 2 adulti e 1 bambino di 5 anni. Il soggiorno inizia in data 11/12/2013 e termina in data 25/12/2013 presso la struttura Sharm Reef Resort di Scharm El Sheik (codice struttura 001MSS38120H)

**REST** 
```json

```
**SOAP** 
```xml
	
```
	
**Input:**
- **adv:** codice agenzia
- **as400pwd:** password
- **agentid:** codice banconista; facoltativo
- **agentname:** nome banconista
- **codice_struttura**: id della struttura della quale si vuole verificare l'effettiva disponibilità (codice ottenuto dalla funzione "getCacheData")
- **data_inizio**: formato YYYY-MM-DD (2012-07-10)
- **data_fine**: formato YYYY-MM-DD (2012-07-10)
- **rooms:** array di oggetti di tipo *room* (max 4 camere per chiamata). Ogni *room* contiene il numero di adulti (**adults**) e le età degli eventuali bambini (**childs**).
- **lang**


**Esempio Response:**

**REST**
```json

```
**SOAP**
```xml

```


**Output**
- **info:** contiene generalitù relative alla struttura ed i dati specifici che serviranno per verificare l'effettiva disponibilità della struttura (chiamata alla funzione *checkRooms*):
  - **key_hotel:** codice richiesto dalla funzione *bookingRooms* per effettuare la prenotazione
- **rooms:** array di *room* che contiene le generalità delle stanze richieste:
	- **codice_hid**: sequenza di caratteri che identifica la stanza ed è richiesto (obbligatorio) per effettuare una prenotazione
	- **codice_hid_ext**: descrizione estesa del **"codice_hid"**
	- **netto**: può assumere i valori 0 oppure 1 ed è riferito al **"prezzo"**
	- **commissioni**: indica il valore della commissione in percentuale;
	- **commissione_imp**: indica l'importo della commissione
	- **codice_trattamento**: sigla che definisce il trattamento applicato durante il soggiorno. Un elenco completo dei trattamenti si può ottenere mediante la funzione "getTratments"; questo valore deve essere usato in fase di prenotazione e/o richiesta preventivo
	- **codice_sistemazione**: codice che identifica la descrizione estesa della stanza; fare riferimento ai valori restituiti dalla funzione "getAccomodations" per le descrizioni esete
	- **prezzo**: indica l'importo totale per il soggiorno nel periodo richiesto con i trattamenti riportati; Nell'importo presentato è inclusa la quota assicurazione "prenota Sicuro Plus" e l'assicurazione obbligatoria;
	- **prezzoPsPlus**: importo dell'assicurazione facoltativa (Prenota Sicuro Plus) gia inclusa nel **prezzo** al punto sopra
	- **disponibilità**: n° di stanze ancora disponibili presso la struttura
	- **pax**: n° totale di persone (bambini inclusi)
	- **chd**: n° di bambini; il numero di adulti è dato dalla formula: pax - chd
	- **desc_sistemazione**: un ulteriore descrizione

**Esempio Request & Response Errati: credenziali SSO errate**

**REST**
```json
[  
   {  
      "auth":{  
         "adv_code":"24515",
         "as400pwd":"P4T26O"
      }
   },
   {  
      "core":{ 
      	 "agentid": "258517",
      	 "agentname": "A", 
         "codice_struttura":"001HMY79202H",
         "lang":"it",
         "data_inizio":"2016-10-09",
         "data_fine":"2016-10-16",
         "rooms":[  
            {  
               "adults":2,
               "childs":[  
                  5
               ]
            },
            {  
               "adults":2
            }
         ]
      }
   }
]


{
  "Error": "Banconista/agenzia non valido"
}
```

**SOAP**
```xml
	<0>
		<auth>
			<adv_code>24515</adv_code>
			<as400pwd>P4T26O</as400pwd>
		</auth>
	</0>
	<1>
		<core>
			<agentid>258517</agentid>
			<agentname>A</agentname>
			<codice_struttura>001HMY79202H</codice_struttura>
			<lang>it</lang>
			<data_inizio>2016-10-09</data_inizio>
			<data_fine>2016-10-16</data_fine>
			<rooms>
				<room>
					<adults>2</adults>
					<childs>3</childs>
				</room>
				<room>
					<adults>2</adults>
				</room>
			</rooms>
		</core>
	</1>
  

  <checkRoomsSSO>
    <response>
      { "Error": "Banconista/agenzia non valido" }
    </response>
  </checkRoomsSSO>
```