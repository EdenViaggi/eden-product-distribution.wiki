**Descrizione:** 

Questa funzione usa i parametri reperiti con autenticazione SSO nel pannello Eden PAE.
Serve per verificare la reale disponibilità delle stanze, mostrando le diverse tipologie e caratteristiche delle stesse.

**Esempio Request:**

**REST** 
```json
[  
   {  
      "auth":{  
         "adv_code":"46062",
         "as400pwd":"GZGSUO"
      }
   },
   {  
      "core":{ 
      	 "agentid": "330745",
      	 "agentname": "Antonio", 
         "codice_struttura":"001HMY79202H",
         "lang":"it",
         "data_inizio":"2016-10-09",
         "data_fine":"2016-10-16",
         "rooms":[  
            {  
               "adults":2,
               "childs":[  
                  3
               ]
            },
            {  
               "adults":2
            }
         ]
      }
   }
]
```
**SOAP** 
```xml
	<?xml version="1.0" encoding="UTF-8" ?>
	<0>
		<auth>
			<adv_code>46062</adv_code>
			<as400pwd>GZGSUO</as400pwd>
		</auth>
	</0>
	<1>
		<core>
			<agentid>330745</agentid>
			<agentname>Antonio</agentname>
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
```
	
**Input:**
- **auth:**
	- **adv:** codice agenzia
	- **as400pwd:** password agenzia
- **core:**
	- **agentid:** codice banconista
	- **agentname:** nome banconista
	- **codice_struttura**: id della struttura della quale si vuole verificare l'effettiva disponibilità (codice ottenuto dalla funzione *getCacheData*)
	- **data_inizio**: formato YYYY-MM-DD (2012-07-10)
	- **data_fine**: formato YYYY-MM-DD (2012-07-10)
	- **rooms:** array di oggetti di tipo *room* (max 4 camere per chiamata). Ogni *room* contiene il numero di adulti (**adults**) e le età degli eventuali bambini (**childs**); l'elemento rooms deve corrispondere all'elemento rooms della funzione *getCacheData*
	- **lang**


**Esempio Response:**

**REST**
```json
{
  "info": {
    "key_hotel": "HMY79202"
  },
  "rooms": {
    "1": [
      {
        "codice_hid": "TB PIN",
        "codice_hid_ext": "Camera doppia con 3°letto vista pineta",
        "netto": "0",
        "commissione": "15.00",
        "codice_trattamento": "BB",
        "codice_sistemazione": "TB PIN",
        "prezzo": "561.10",
        "prezzoPsPlus": "41.10",
        "commissione_imp": "66.60",
        "disponibilita": "5",
        "pax": "3",
        "chd": "1",
        "desc_sistemazione": "Camera doppia con 3°letto vista pineta",
        "prenota_sicuro": "76.00",
        "ad_valutari": "0.00",
        "ad_carburante": "0.00",
        "carbon_tax": "0.00",
        "psFacoltativo": "N",
        "quotaBase": "444.00",
        "importoCommissionabile": "444.00"
      },
      {
        "codice_hid": "TB VM",
        "codice_hid_ext": "Camera doppia con 3°letto vista mare",
        "netto": "0",
        "commissione": "15.00",
        "codice_trattamento": "BB",
        "codice_sistemazione": "TB VM",
        "prezzo": "633.10",
        "prezzoPsPlus": "41.10",
        "commissione_imp": "77.40",
        "disponibilita": "5",
        "pax": "3",
        "chd": "1",
        "desc_sistemazione": "Camera doppia con 3°letto vista mare",
        "prenota_sicuro": "76.00",
        "ad_valutari": "0.00",
        "ad_carburante": "0.00",
        "carbon_tax": "0.00",
        "psFacoltativo": "N",
        "quotaBase": "516.00",
        "importoCommissionabile": "516.00"
      },
      {
        "codice_hid": "TB PIN",
        "codice_hid_ext": "Camera doppia con 3°letto vista pineta",
        "netto": "0",
        "commissione": "15.00",
        "codice_trattamento": "HB",
        "codice_sistemazione": "TB PIN",
        "prezzo": "717.10",
        "prezzoPsPlus": "41.10",
        "commissione_imp": "90.00",
        "disponibilita": "5",
        "pax": "3",
        "chd": "1",
        "desc_sistemazione": "Camera doppia con 3°letto vista pineta",
        "prenota_sicuro": "76.00",
        "ad_valutari": "0.00",
        "ad_carburante": "0.00",
        "carbon_tax": "0.00",
        "psFacoltativo": "N",
        "quotaBase": "600.00",
        "importoCommissionabile": "600.00"
      },
      {
        "codice_hid": "TB VM",
        "codice_hid_ext": "Camera doppia con 3°letto vista mare",
        "netto": "0",
        "commissione": "15.00",
        "codice_trattamento": "HB",
        "codice_sistemazione": "TB VM",
        "prezzo": "789.10",
        "prezzoPsPlus": "41.10",
        "commissione_imp": "100.80",
        "disponibilita": "5",
        "pax": "3",
        "chd": "1",
        "desc_sistemazione": "Camera doppia con 3°letto vista mare",
        "prenota_sicuro": "76.00",
        "ad_valutari": "0.00",
        "ad_carburante": "0.00",
        "carbon_tax": "0.00",
        "psFacoltativo": "N",
        "quotaBase": "672.00",
        "importoCommissionabile": "672.00"
      },
      {
        "codice_hid": "TB PIN",
        "codice_hid_ext": "Camera doppia con 3°letto vista pineta",
        "netto": "0",
        "commissione": "15.00",
        "codice_trattamento": "FB",
        "codice_sistemazione": "TB PIN",
        "prezzo": "897.10",
        "prezzoPsPlus": "41.10",
        "commissione_imp": "117.00",
        "disponibilita": "5",
        "pax": "3",
        "chd": "1",
        "desc_sistemazione": "Camera doppia con 3°letto vista pineta",
        "prenota_sicuro": "76.00",
        "ad_valutari": "0.00",
        "ad_carburante": "0.00",
        "carbon_tax": "0.00",
        "psFacoltativo": "N",
        "quotaBase": "780.00",
        "importoCommissionabile": "780.00"
      },
      {
        "codice_hid": "TB VM",
        "codice_hid_ext": "Camera doppia con 3°letto vista mare",
        "netto": "0",
        "commissione": "15.00",
        "codice_trattamento": "FB",
        "codice_sistemazione": "TB VM",
        "prezzo": "969.10",
        "prezzoPsPlus": "41.10",
        "commissione_imp": "127.80",
        "disponibilita": "5",
        "pax": "3",
        "chd": "1",
        "desc_sistemazione": "Camera doppia con 3°letto vista mare",
        "prenota_sicuro": "76.00",
        "ad_valutari": "0.00",
        "ad_carburante": "0.00",
        "carbon_tax": "0.00",
        "psFacoltativo": "N",
        "quotaBase": "852.00",
        "importoCommissionabile": "852.00"
      }
    ],
    "2": [
      {
        "codice_hid": "DB PIN",
        "codice_hid_ext": "Camera doppia vista pineta",
        "netto": "0",
        "commissione": "15.00",
        "codice_trattamento": "BB",
        "codice_sistemazione": "DB PIN",
        "prezzo": "547.40",
        "prezzoPsPlus": "27.40",
        "commissione_imp": "66.60",
        "disponibilita": "5",
        "pax": "2",
        "chd": "0",
        "desc_sistemazione": "Camera doppia vista pineta",
        "prenota_sicuro": "76.00",
        "ad_valutari": "0.00",
        "ad_carburante": "0.00",
        "carbon_tax": "0.00",
        "psFacoltativo": "N",
        "quotaBase": "444.00",
        "importoCommissionabile": "444.00"
      },
      {
        "codice_hid": "DB VM",
        "codice_hid_ext": "Camera doppia vista mare",
        "netto": "0",
        "commissione": "15.00",
        "codice_trattamento": "BB",
        "codice_sistemazione": "DB VM",
        "prezzo": "619.40",
        "prezzoPsPlus": "27.40",
        "commissione_imp": "77.40",
        "disponibilita": "5",
        "pax": "2",
        "chd": "0",
        "desc_sistemazione": "Camera doppia vista mare",
        "prenota_sicuro": "76.00",
        "ad_valutari": "0.00",
        "ad_carburante": "0.00",
        "carbon_tax": "0.00",
        "psFacoltativo": "N",
        "quotaBase": "516.00",
        "importoCommissionabile": "516.00"
      },
      {
        "codice_hid": "DB PIN",
        "codice_hid_ext": "Camera doppia vista pineta",
        "netto": "0",
        "commissione": "15.00",
        "codice_trattamento": "HB",
        "codice_sistemazione": "DB PIN",
        "prezzo": "703.40",
        "prezzoPsPlus": "27.40",
        "commissione_imp": "90.00",
        "disponibilita": "5",
        "pax": "2",
        "chd": "0",
        "desc_sistemazione": "Camera doppia vista pineta",
        "prenota_sicuro": "76.00",
        "ad_valutari": "0.00",
        "ad_carburante": "0.00",
        "carbon_tax": "0.00",
        "psFacoltativo": "N",
        "quotaBase": "600.00",
        "importoCommissionabile": "600.00"
      },
      {
        "codice_hid": "DB VM",
        "codice_hid_ext": "Camera doppia vista mare",
        "netto": "0",
        "commissione": "15.00",
        "codice_trattamento": "HB",
        "codice_sistemazione": "DB VM",
        "prezzo": "775.40",
        "prezzoPsPlus": "27.40",
        "commissione_imp": "100.80",
        "disponibilita": "5",
        "pax": "2",
        "chd": "0",
        "desc_sistemazione": "Camera doppia vista mare",
        "prenota_sicuro": "76.00",
        "ad_valutari": "0.00",
        "ad_carburante": "0.00",
        "carbon_tax": "0.00",
        "psFacoltativo": "N",
        "quotaBase": "672.00",
        "importoCommissionabile": "672.00"
      },
      {
        "codice_hid": "DB PIN",
        "codice_hid_ext": "Camera doppia vista pineta",
        "netto": "0",
        "commissione": "15.00",
        "codice_trattamento": "FB",
        "codice_sistemazione": "DB PIN",
        "prezzo": "883.40",
        "prezzoPsPlus": "27.40",
        "commissione_imp": "117.00",
        "disponibilita": "5",
        "pax": "2",
        "chd": "0",
        "desc_sistemazione": "Camera doppia vista pineta",
        "prenota_sicuro": "76.00",
        "ad_valutari": "0.00",
        "ad_carburante": "0.00",
        "carbon_tax": "0.00",
        "psFacoltativo": "N",
        "quotaBase": "780.00",
        "importoCommissionabile": "780.00"
      },
      {
        "codice_hid": "DB VM",
        "codice_hid_ext": "Camera doppia vista mare",
        "netto": "0",
        "commissione": "15.00",
        "codice_trattamento": "FB",
        "codice_sistemazione": "DB VM",
        "prezzo": "955.40",
        "prezzoPsPlus": "27.40",
        "commissione_imp": "127.80",
        "disponibilita": "5",
        "pax": "2",
        "chd": "0",
        "desc_sistemazione": "Camera doppia vista mare",
        "prenota_sicuro": "76.00",
        "ad_valutari": "0.00",
        "ad_carburante": "0.00",
        "carbon_tax": "0.00",
        "psFacoltativo": "N",
        "quotaBase": "852.00",
        "importoCommissionabile": "852.00"
      }
    ]
  }
}
```

**SOAP**
```xml
	<checkRoomsSSORS>
    <response>
      { "info": { "key_hotel": "HMY79202" }, "rooms": { "1": [ { "codice_hid": "TB PIN", "codice_hid_ext": "Camera doppia con 3°letto vista pineta", "netto": "0", "commissione": "15.00", "codice_trattamento": "BB", "codice_sistemazione": "TB PIN", "prezzo": "561.10", "prezzoPsPlus": "41.10", "commissione_imp": "66.60", "disponibilita": "5", "pax": "3", "chd": "1", "desc_sistemazione": "Camera doppia con 3°letto vista pineta", "prenota_sicuro": "76.00", "ad_valutari": "0.00", "ad_carburante": "0.00", "carbon_tax": "0.00", "psFacoltativo": "N", "quotaBase": "444.00", "importoCommissionabile": "444.00" }, { "codice_hid": "TB VM", "codice_hid_ext": "Camera doppia con 3°letto vista mare", "netto": "0", "commissione": "15.00", "codice_trattamento": "BB", "codice_sistemazione": "TB VM", "prezzo": "633.10", "prezzoPsPlus": "41.10", "commissione_imp": "77.40", "disponibilita": "5", "pax": "3", "chd": "1", "desc_sistemazione": "Camera doppia con 3°letto vista mare", "prenota_sicuro": "76.00", "ad_valutari": "0.00", "ad_carburante": "0.00", "carbon_tax": "0.00", "psFacoltativo": "N", "quotaBase": "516.00", "importoCommissionabile": "516.00" }, { "codice_hid": "TB PIN", "codice_hid_ext": "Camera doppia con 3°letto vista pineta", "netto": "0", "commissione": "15.00", "codice_trattamento": "HB", "codice_sistemazione": "TB PIN", "prezzo": "717.10", "prezzoPsPlus": "41.10", "commissione_imp": "90.00", "disponibilita": "5", "pax": "3", "chd": "1", "desc_sistemazione": "Camera doppia con 3°letto vista pineta", "prenota_sicuro": "76.00", "ad_valutari": "0.00", "ad_carburante": "0.00", "carbon_tax": "0.00", "psFacoltativo": "N", "quotaBase": "600.00", "importoCommissionabile": "600.00" }, { "codice_hid": "TB VM", "codice_hid_ext": "Camera doppia con 3°letto vista mare", "netto": "0", "commissione": "15.00", "codice_trattamento": "HB", "codice_sistemazione": "TB VM", "prezzo": "789.10", "prezzoPsPlus": "41.10", "commissione_imp": "100.80", "disponibilita": "5", "pax": "3", "chd": "1", "desc_sistemazione": "Camera doppia con 3°letto vista mare", "prenota_sicuro": "76.00", "ad_valutari": "0.00", "ad_carburante": "0.00", "carbon_tax": "0.00", "psFacoltativo": "N", "quotaBase": "672.00", "importoCommissionabile": "672.00" }, { "codice_hid": "TB PIN", "codice_hid_ext": "Camera doppia con 3°letto vista pineta", "netto": "0", "commissione": "15.00", "codice_trattamento": "FB", "codice_sistemazione": "TB PIN", "prezzo": "897.10", "prezzoPsPlus": "41.10", "commissione_imp": "117.00", "disponibilita": "5", "pax": "3", "chd": "1", "desc_sistemazione": "Camera doppia con 3°letto vista pineta", "prenota_sicuro": "76.00", "ad_valutari": "0.00", "ad_carburante": "0.00", "carbon_tax": "0.00", "psFacoltativo": "N", "quotaBase": "780.00", "importoCommissionabile": "780.00" }, { "codice_hid": "TB VM", "codice_hid_ext": "Camera doppia con 3°letto vista mare", "netto": "0", "commissione": "15.00", "codice_trattamento": "FB", "codice_sistemazione": "TB VM", "prezzo": "969.10", "prezzoPsPlus": "41.10", "commissione_imp": "127.80", "disponibilita": "5", "pax": "3", "chd": "1", "desc_sistemazione": "Camera doppia con 3°letto vista mare", "prenota_sicuro": "76.00", "ad_valutari": "0.00", "ad_carburante": "0.00", "carbon_tax": "0.00", "psFacoltativo": "N", "quotaBase": "852.00", "importoCommissionabile": "852.00" } ], "2": [ { "codice_hid": "DB PIN", "codice_hid_ext": "Camera doppia vista pineta", "netto": "0", "commissione": "15.00", "codice_trattamento": "BB", "codice_sistemazione": "DB PIN", "prezzo": "547.40", "prezzoPsPlus": "27.40", "commissione_imp": "66.60", "disponibilita": "5", "pax": "2", "chd": "0", "desc_sistemazione": "Camera doppia vista pineta", "prenota_sicuro": "76.00", "ad_valutari": "0.00", "ad_carburante": "0.00", "carbon_tax": "0.00", "psFacoltativo": "N", "quotaBase": "444.00", "importoCommissionabile": "444.00" }, { "codice_hid": "DB VM", "codice_hid_ext": "Camera doppia vista mare", "netto": "0", "commissione": "15.00", "codice_trattamento": "BB", "codice_sistemazione": "DB VM", "prezzo": "619.40", "prezzoPsPlus": "27.40", "commissione_imp": "77.40", "disponibilita": "5", "pax": "2", "chd": "0", "desc_sistemazione": "Camera doppia vista mare", "prenota_sicuro": "76.00", "ad_valutari": "0.00", "ad_carburante": "0.00", "carbon_tax": "0.00", "psFacoltativo": "N", "quotaBase": "516.00", "importoCommissionabile": "516.00" }, { "codice_hid": "DB PIN", "codice_hid_ext": "Camera doppia vista pineta", "netto": "0", "commissione": "15.00", "codice_trattamento": "HB", "codice_sistemazione": "DB PIN", "prezzo": "703.40", "prezzoPsPlus": "27.40", "commissione_imp": "90.00", "disponibilita": "5", "pax": "2", "chd": "0", "desc_sistemazione": "Camera doppia vista pineta", "prenota_sicuro": "76.00", "ad_valutari": "0.00", "ad_carburante": "0.00", "carbon_tax": "0.00", "psFacoltativo": "N", "quotaBase": "600.00", "importoCommissionabile": "600.00" }, { "codice_hid": "DB VM", "codice_hid_ext": "Camera doppia vista mare", "netto": "0", "commissione": "15.00", "codice_trattamento": "HB", "codice_sistemazione": "DB VM", "prezzo": "775.40", "prezzoPsPlus": "27.40", "commissione_imp": "100.80", "disponibilita": "5", "pax": "2", "chd": "0", "desc_sistemazione": "Camera doppia vista mare", "prenota_sicuro": "76.00", "ad_valutari": "0.00", "ad_carburante": "0.00", "carbon_tax": "0.00", "psFacoltativo": "N", "quotaBase": "672.00", "importoCommissionabile": "672.00" }, { "codice_hid": "DB PIN", "codice_hid_ext": "Camera doppia vista pineta", "netto": "0", "commissione": "15.00", "codice_trattamento": "FB", "codice_sistemazione": "DB PIN", "prezzo": "883.40", "prezzoPsPlus": "27.40", "commissione_imp": "117.00", "disponibilita": "5", "pax": "2", "chd": "0", "desc_sistemazione": "Camera doppia vista pineta", "prenota_sicuro": "76.00", "ad_valutari": "0.00", "ad_carburante": "0.00", "carbon_tax": "0.00", "psFacoltativo": "N", "quotaBase": "780.00", "importoCommissionabile": "780.00" }, { "codice_hid": "DB VM", "codice_hid_ext": "Camera doppia vista mare", "netto": "0", "commissione": "15.00", "codice_trattamento": "FB", "codice_sistemazione": "DB VM", "prezzo": "955.40", "prezzoPsPlus": "27.40", "commissione_imp": "127.80", "disponibilita": "5", "pax": "2", "chd": "0", "desc_sistemazione": "Camera doppia vista mare", "prenota_sicuro": "76.00", "ad_valutari": "0.00", "ad_carburante": "0.00", "carbon_tax": "0.00", "psFacoltativo": "N", "quotaBase": "852.00", "importoCommissionabile": "852.00" } ] } }
    </response>
  </checkRoomsSSORS>
```

**Output**
- **info:** contiene generalità relative alla struttura ed i dati specifici che serviranno per verificare l'effettiva disponibilità della struttura (chiamata alla funzione *checkRooms*):
  - **key_hotel:** id della struttura; fondamentale per portare a termine l'acquisto di una pratica; viene richiesto dalla funzione *getQuoteSSO*
- **rooms:** oggetto complesso; ogni oggetto al suo interno è un array di oggetti contenenti le seguenti informazioni:
	- **codice_hid:** sequenza di caratteri che identifica la stanza; richiesto per effettuare una prenotazione (getQuoteSSO)
	- **codice_hid_ext:** descrizione estesa del codice_hid
	- **netto:** può assumere i valori 0 oppure 1; è riferito al prezzo
	- **commissioni:** indica il valore della commissione in percentuale
	- **commissione_imp:** indica l'importo della commissione
	- **codice_trattamento:** sigla che definisce il trattamento applicato durante il soggiorno; necessario per la richiesta/prenotazione del preventivo
	- **codice_sistemazione:** codice che identifica la descrizione estesa della stanza; fare riferimento ai valori restituiti dalla funzione *getAccomodations* per le descrizioni
	- **prezzo:** importo totale per il soggiorno nel periodo richiesto con i trattamenti riportati; è inclusa la quota assicurazione Prenota Sicuro Pllus e l'assicurazione obbligatoria
	- **prezzoPsPlus:** importo dell'assicurazione facoltativo (prenota Sicuro Plus) già inclusa nel prezzo al punto sopra
	- **disponibilità:** numero di stanze ancora disponibili presso la struttura
	- **pax:** numero totale di persone (bambini inclusi)
	- **chd:** numero di bambini; Il numero di adulti è dato *pax - chd*
	- **desc_sistemazione:** descrizione aggiuntiva


**Esempio Request & Response Errati: agentid errato**

**REST**
```json
[  
   {  
      "auth":{  
         "adv_code":"46062",
         "as400pwd":"GZGSUO"
      }
   },
   {  
      "core":{ 
      	 "agentid": "adsf",
      	 "agentname": "Antonio", 
         "codice_struttura":"001HMY79202H",
         "lang":"it",
         "data_inizio":"2016-10-09",
         "data_fine":"2016-10-16",
         "rooms":[  
            {  
               "adults":2,
               "childs":[  
                  3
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
  "Error": "Si e' verificato un errore"
}
```

**SOAP** 
```xml
	<?xml version="1.0" encoding="UTF-8" ?>
	<0>
		<auth>
			<adv_code>46062</adv_code>
			<as400pwd>GZGSUO</as400pwd>
		</auth>
	</0>
	<1>
		<core>
			<agentid>330745</agentid>
			<agentname>Antonio</agentname>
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
      { "Error": "Si e' verificato un errore" }
    </response>
  </checkRoomsSSO>
```