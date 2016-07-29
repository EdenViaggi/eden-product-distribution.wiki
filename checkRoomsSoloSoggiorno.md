**Descrizione:** 

usata per verificare la reale disponibilità delle stanze, mostrando le diverse tipologie e caratteristiche delle stesse.

**Esempio Request:** Richiesta di una stanza per 2 adulti e una stanza per 2 adulti e 1 bambino di 5 anni. Il soggiorno inizia in data 11/12/2013 e termina in data 25/12/2013 presso la struttura Sharm Reef Resort di Scharm El Sheik (codice struttura 001MSS38120H)

**REST** 
```json
[  
   {  
      "auth":{  
         "username":"46062",
         "password":"GZGSUO"
      }
   },
   {  
      "core":{  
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
	<0>
		<auth>
			<username>46062</username>
			<password>GZGSUO</password>
		</auth>
	</0>
	<1>
		<core>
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
- **username**
- **password**
- **codice_struttura**: id della struttura della quale si vuole verificare l'effettiva disponibilità (codice ottenuto dalla funzione "getCacheData")
- **data_inizio**: formato YYYY-MM-DD (2012-07-10)
- **data_fine**: formato YYYY-MM-DD (2012-07-10)
- **rooms:** array di oggetti di tipo *room* (max 4 camere per chiamata). Ogni *room* contiene il numero di adulti (**adults**) e le età degli eventuali bambini (**childs**).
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
        "commissione_imp": "54.59",
        "disponibilita": "5",
        "pax": "3",
        "chd": "1",
        "desc_sistemazione": "Camera doppia con 3°letto vista pineta",
        "prenota_sicuro": "76.00",
        "ad_valutari": "0.00",
        "ad_carburante": "0.00",
        "carbon_tax": "0.00",
        "quotaBase": "444.00",
        "importoCommissionabile": "363.93"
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
        "commissione_imp": "63.44",
        "disponibilita": "5",
        "pax": "3",
        "chd": "1",
        "desc_sistemazione": "Camera doppia con 3°letto vista mare",
        "prenota_sicuro": "76.00",
        "ad_valutari": "0.00",
        "ad_carburante": "0.00",
        "carbon_tax": "0.00",
        "quotaBase": "516.00",
        "importoCommissionabile": "422.95"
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
        "commissione_imp": "73.77",
        "disponibilita": "5",
        "pax": "3",
        "chd": "1",
        "desc_sistemazione": "Camera doppia con 3°letto vista pineta",
        "prenota_sicuro": "76.00",
        "ad_valutari": "0.00",
        "ad_carburante": "0.00",
        "carbon_tax": "0.00",
        "quotaBase": "600.00",
        "importoCommissionabile": "491.80"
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
        "commissione_imp": "82.62",
        "disponibilita": "5",
        "pax": "3",
        "chd": "1",
        "desc_sistemazione": "Camera doppia con 3°letto vista mare",
        "prenota_sicuro": "76.00",
        "ad_valutari": "0.00",
        "ad_carburante": "0.00",
        "carbon_tax": "0.00",
        "quotaBase": "672.00",
        "importoCommissionabile": "550.82"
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
        "commissione_imp": "95.90",
        "disponibilita": "5",
        "pax": "3",
        "chd": "1",
        "desc_sistemazione": "Camera doppia con 3°letto vista pineta",
        "prenota_sicuro": "76.00",
        "ad_valutari": "0.00",
        "ad_carburante": "0.00",
        "carbon_tax": "0.00",
        "quotaBase": "780.00",
        "importoCommissionabile": "639.34"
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
        "commissione_imp": "104.75",
        "disponibilita": "5",
        "pax": "3",
        "chd": "1",
        "desc_sistemazione": "Camera doppia con 3°letto vista mare",
        "prenota_sicuro": "76.00",
        "ad_valutari": "0.00",
        "ad_carburante": "0.00",
        "carbon_tax": "0.00",
        "quotaBase": "852.00",
        "importoCommissionabile": "698.36"
      }
    ],
    ...
  }
}
```
**SOAP**
```xml
	<?xml version="1.0" encoding="UTF-8" ?>
	<checkRoomsSoloSoggiornoRS>
		<response>
			{ "info": { "key_hotel": "HMY79202" }, "rooms": { "1": [ { "codice_hid": "TB PIN", "codice_hid_ext": "Camera doppia con 3°letto vista pineta", "netto": "0", "commissione": "15.00", "codice_trattamento": "BB", "codice_sistemazione": "TB PIN", "prezzo": "561.10", "prezzoPsPlus": "41.10", "commissione_imp": "54.59", "disponibilita": "5", "pax": "3", "chd": "1", "desc_sistemazione": "Camera doppia con 3°letto vista pineta", "prenota_sicuro": "76.00", "ad_valutari": "0.00", "ad_carburante": "0.00", "carbon_tax": "0.00", "quotaBase": "444.00", "importoCommissionabile": "363.93" }, { "codice_hid": "TB VM", "codice_hid_ext": "Camera doppia con 3°letto vista mare", "netto": "0", "commissione": "15.00", "codice_trattamento": "BB", "codice_sistemazione": "TB VM", "prezzo": "633.10", "prezzoPsPlus": "41.10", "commissione_imp": "63.44", "disponibilita": "5", "pax": "3", "chd": "1", "desc_sistemazione": "Camera doppia con 3°letto vista mare", "prenota_sicuro": "76.00", "ad_valutari": "0.00", "ad_carburante": "0.00", "carbon_tax": "0.00", "quotaBase": "516.00", "importoCommissionabile": "422.95" }, { "codice_hid": "TB PIN", "codice_hid_ext": "Camera doppia con 3°letto vista pineta", "netto": "0", "commissione": "15.00", "codice_trattamento": "HB", "codice_sistemazione": "TB PIN", "prezzo": "717.10", "prezzoPsPlus": "41.10", "commissione_imp": "73.77", "disponibilita": "5", "pax": "3", "chd": "1", "desc_sistemazione": "Camera doppia con 3°letto vista pineta", "prenota_sicuro": "76.00", "ad_valutari": "0.00", "ad_carburante": "0.00", "carbon_tax": "0.00", "quotaBase": "600.00", "importoCommissionabile": "491.80" }, { "codice_hid": "TB VM", "codice_hid_ext": "Camera doppia con 3°letto vista mare", "netto": "0", "commissione": "15.00", "codice_trattamento": "HB", "codice_sistemazione": "TB VM", "prezzo": "789.10", "prezzoPsPlus": "41.10", "commissione_imp": "82.62", "disponibilita": "5", "pax": "3", "chd": "1", "desc_sistemazione": "Camera doppia con 3°letto vista mare", "prenota_sicuro": "76.00", "ad_valutari": "0.00", "ad_carburante": "0.00", "carbon_tax": "0.00", "quotaBase": "672.00", "importoCommissionabile": "550.82" }, { "codice_hid": "TB PIN", "codice_hid_ext": "Camera doppia con 3°letto vista pineta", "netto": "0", "commissione": "15.00", "codice_trattamento": "FB", "codice_sistemazione": "TB PIN", "prezzo": "897.10", "prezzoPsPlus": "41.10", "commissione_imp": "95.90", "disponibilita": "5", "pax": "3", "chd": "1", "desc_sistemazione": "Camera doppia con 3°letto vista pineta", "prenota_sicuro": "76.00", "ad_valutari": "0.00", "ad_carburante": "0.00", "carbon_tax": "0.00", "quotaBase": "780.00", "importoCommissionabile": "639.34" }, { "codice_hid": "TB VM", "codice_hid_ext": "Camera doppia con 3°letto vista mare", "netto": "0", "commissione": "15.00", "codice_trattamento": "FB", "codice_sistemazione": "TB VM", "prezzo": "969.10", "prezzoPsPlus": "41.10", "commissione_imp": "104.75", "disponibilita": "5", "pax": "3", "chd": "1", "desc_sistemazione": "Camera doppia con 3°letto vista mare", "prenota_sicuro": "76.00", "ad_valutari": "0.00", "ad_carburante": "0.00", "carbon_tax": "0.00", "quotaBase": "852.00", "importoCommissionabile": "698.36" } ], ... } }
		</response>
	</checkRoomsSoloSoggiornoRS>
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

**Esempio Request & Response Errati: data_inizio errata**

**REST**
```json
[  
   {  
      "auth":{  
         "username":"46062",
         "password":"GZGSUO"
      }
   },
   {  
      "core":{  
         "codice_struttura":"001HMY79202H",
         "lang":"it",
         "data_inizio":"2016-10-17",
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
  "error": "data_inizio cannot be greater than data_fine"
}
```

**SOAP**
```xml
  <0>
    <auth>
      <username>46062</username>
      <password>GZGSUO</password>
    </auth>
  </0>
  <1>
    <core>
      <codice_struttura>001HMY79202H</codice_struttura>
      <lang>it</lang>
      <data_inizio>2016-10-17</data_inizio>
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

  <checkRoomsSoloSoggiornoRS>
    <response>
      { "error": "data_inizio cannot be greater than data_fine"
} }
    </response>
  </checkRoomsSoloSoggiornoRS>
```