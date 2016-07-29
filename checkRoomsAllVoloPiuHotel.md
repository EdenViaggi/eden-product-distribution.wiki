**Descrizione:** Una volta identificato il pacchetto che si vuole acquistare, è necessario verificare la reale disponibilità delle stanze e dei posti aerei, controllando le diverse tipologie e caratteristiche delle stanze e le informazioni associate ai voli.

**Esempio Request:** 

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
         "codice_struttura":"001MSS82865H",
         "lang":"it",
         "data_inizio":"2016-10-09",
         "data_fine":"2016-10-16",
         "aeroporto": "MXP",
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
			<codice_struttura>001MSS82865H</codice_struttura>
			<lang>it</lang>
			<data_inizio>2016-10-09</data_inizio>
			<data_fine>2016-10-16</data_fine>
			<aeroporto>MXP</aeroporto>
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
- **codice_struttura**: id della struttura della quale si vuole verificare l'effettiva disponibilità (codice ottenuto dalla funzione "getCacheDataAll")
- **data_inizio**: formato YYYY-MM-DD (2012-07-10)
- **data_fine**: formato YYYY-MM-DD (2012-07-10)
- **aeroporto:** codice IATA dell'aeroporto
- **rooms:** array di oggetti di tipo *room* (max 4 camere per chiamata). Ogni *room* contiene il numero di adulti (**adults**) e le età degli eventuali bambini (**childs**).
- **lang**


**Esempio Response:**

**REST**
```json
{
  "info": {
    "key_hotel": "MSS82865",
    "flights": {
      "apt_partenza": "MXP",
      "apt_destino": "SSH",
      "volo_andata_data_partenza": "2016-10-09",
      "volo_andata_ora_partenza": "21:05",
      "volo_andata_data_arrivo": "2016-10-09",
      "volo_andata_ora_arrivo": "2:10",
      "volo_andata_sigla": "IG",
      "volo_andata_numero": "7804",
      "key_volo_andata": "000627975",
      "classe_volo_1": "Y",
      "dispo_volo": "20",
      "volo_ritorno_data_partenza": "2016-10-17",
      "volo_ritorno_ora_partenza": "0:30",
      "volo_ritorno_data_arrivo": "2016-10-17",
      "volo_ritorno_ora_arrivo": "4:05",
      "volo_ritorno_sigla": "IG",
      "volo_ritorno_numero": "7805",
      "key_volo_ritorno": "000628377",
      "prezzi_acc_adulti": "112,51",
      "prezzi_acc_child": "103,69",
      "prezzi_acc_infant": "0,00",
      "prezzi_acc_file": "0,00",
      "scali1": "",
      "scali2": ""
    }
  },
  "rooms": {
    "1": [
      {
        "codice_hid": "C3 VA4",
        "codice_hid_ext": "Camera 3 persone Camere Vacation 4 stelle",
        "netto": "0",
        "commissione": "15.00",
        "codice_trattamento": "AI",
        "codice_sistemazione": "C3 VA4",
        "prezzo": "1871.61",
        "prezzoPsPlus": "78.90",
        "commissione_imp": "168.30",
        "disponibilita": "5",
        "pax": "3",
        "chd": "1",
        "ad_valutari": "0.00",
        "ad_carburante": "0.00",
        "carbon_tax": "0.00",
        "prenota_sicuro": "342.00",
        "desc_sistemazione": "Camera 3 persone Camere Vacation 4 stelle",
        "quotaBase": "1122.00",
        "importoCommissionabile": "1122.00"
      },
      {
        "codice_hid": "C3 VA4",
        "codice_hid_ext": "Camera 3 persone Camere Vacation 4 stelle",
        "netto": "0",
        "commissione": "15.00",
        "codice_trattamento": "HAI",
        "codice_sistemazione": "C3 VA4",
        "prezzo": "1997.61",
        "prezzoPsPlus": "78.90",
        "commissione_imp": "187.20",
        "disponibilita": "5",
        "pax": "3",
        "chd": "1",
        "ad_valutari": "0.00",
        "ad_carburante": "0.00",
        "carbon_tax": "0.00",
        "prenota_sicuro": "342.00",
        "desc_sistemazione": "Camera 3 persone Camere Vacation 4 stelle",
        "quotaBase": "1248.00",
        "importoCommissionabile": "1248.00"
      }
    ],
    "2": [
      {
        "codice_hid": "DB VA4",
        "codice_hid_ext": "Camera doppia Camere Vacation 4 stelle",
        "netto": "0",
        "commissione": "15.00",
        "codice_trattamento": "AI",
        "codice_sistemazione": "DB VA4",
        "prezzo": "1379.62",
        "prezzoPsPlus": "52.60",
        "commissione_imp": "131.10",
        "disponibilita": "5",
        "pax": "2",
        "chd": "0",
        "ad_valutari": "0.00",
        "ad_carburante": "0.00",
        "carbon_tax": "0.00",
        "prenota_sicuro": "228.00",
        "desc_sistemazione": "Camera doppia Camere Vacation 4 stelle",
        "quotaBase": "874.00",
        "importoCommissionabile": "874.00"
      },
      {
        "codice_hid": "DB VA4",
        "codice_hid_ext": "Camera doppia Camere Vacation 4 stelle",
        "netto": "0",
        "commissione": "15.00",
        "codice_trattamento": "HAI",
        "codice_sistemazione": "DB VA4",
        "prezzo": "1463.62",
        "prezzoPsPlus": "52.60",
        "commissione_imp": "143.70",
        "disponibilita": "5",
        "pax": "2",
        "chd": "0",
        "ad_valutari": "0.00",
        "ad_carburante": "0.00",
        "carbon_tax": "0.00",
        "prenota_sicuro": "228.00",
        "desc_sistemazione": "Camera doppia Camere Vacation 4 stelle",
        "quotaBase": "958.00",
        "importoCommissionabile": "958.00"
      }
    ]
  }
}
```

**SOAP**
```xml
	<checkRoomsVoloPiuHotelRS>
		<response>
			{ "info": { "key_hotel": "MSS82865", "flights": { "apt_partenza": "MXP", "apt_destino": "SSH", "volo_andata_data_partenza": "2016-10-09", "volo_andata_ora_partenza": "21:05", "volo_andata_data_arrivo": "2016-10-09", "volo_andata_ora_arrivo": "2:10", "volo_andata_sigla": "IG", "volo_andata_numero": "7804", "key_volo_andata": "000627975", "classe_volo_1": "Y", "dispo_volo": "20", "volo_ritorno_data_partenza": "2016-10-17", "volo_ritorno_ora_partenza": "0:30", "volo_ritorno_data_arrivo": "2016-10-17", "volo_ritorno_ora_arrivo": "4:05", "volo_ritorno_sigla": "IG", "volo_ritorno_numero": "7805", "key_volo_ritorno": "000628377", "prezzi_acc_adulti": "112,51", "prezzi_acc_child": "103,69", "prezzi_acc_infant": "0,00", "prezzi_acc_file": "0,00", "scali1": "", "scali2": "" } }, "rooms": { "1": [ { "codice_hid": "C3 VA4", "codice_hid_ext": "Camera 3 persone Camere Vacation 4 stelle", "netto": "0", "commissione": "15.00", "codice_trattamento": "AI", "codice_sistemazione": "C3 VA4", "prezzo": "1871.61", "prezzoPsPlus": "78.90", "commissione_imp": "168.30", "disponibilita": "5", "pax": "3", "chd": "1", "ad_valutari": "0.00", "ad_carburante": "0.00", "carbon_tax": "0.00", "prenota_sicuro": "342.00", "desc_sistemazione": "Camera 3 persone Camere Vacation 4 stelle", "quotaBase": "1122.00", "importoCommissionabile": "1122.00" }, { "codice_hid": "C3 VA4", "codice_hid_ext": "Camera 3 persone Camere Vacation 4 stelle", "netto": "0", "commissione": "15.00", "codice_trattamento": "HAI", "codice_sistemazione": "C3 VA4", "prezzo": "1997.61", "prezzoPsPlus": "78.90", "commissione_imp": "187.20", "disponibilita": "5", "pax": "3", "chd": "1", "ad_valutari": "0.00", "ad_carburante": "0.00", "carbon_tax": "0.00", "prenota_sicuro": "342.00", "desc_sistemazione": "Camera 3 persone Camere Vacation 4 stelle", "quotaBase": "1248.00", "importoCommissionabile": "1248.00" } ], "2": [ { "codice_hid": "DB VA4", "codice_hid_ext": "Camera doppia Camere Vacation 4 stelle", "netto": "0", "commissione": "15.00", "codice_trattamento": "AI", "codice_sistemazione": "DB VA4", "prezzo": "1379.62", "prezzoPsPlus": "52.60", "commissione_imp": "131.10", "disponibilita": "5", "pax": "2", "chd": "0", "ad_valutari": "0.00", "ad_carburante": "0.00", "carbon_tax": "0.00", "prenota_sicuro": "228.00", "desc_sistemazione": "Camera doppia Camere Vacation 4 stelle", "quotaBase": "874.00", "importoCommissionabile": "874.00" }, { "codice_hid": "DB VA4", "codice_hid_ext": "Camera doppia Camere Vacation 4 stelle", "netto": "0", "commissione": "15.00", "codice_trattamento": "HAI", "codice_sistemazione": "DB VA4", "prezzo": "1463.62", "prezzoPsPlus": "52.60", "commissione_imp": "143.70", "disponibilita": "5", "pax": "2", "chd": "0", "ad_valutari": "0.00", "ad_carburante": "0.00", "carbon_tax": "0.00", "prenota_sicuro": "228.00", "desc_sistemazione": "Camera doppia Camere Vacation 4 stelle", "quotaBase": "958.00", "importoCommissionabile": "958.00" } ] } }
		</response>
	</checkRoomsVoloPiuHotelRS>
```

Note:
- i valori con prefisso "prezzi_acc_" si riferiscono ai prezzi accessori (oneri) legati al volo e sono già inclusi nel campo prezzo;
- i campi "key_volo_andata", "classe_volo_1", "key_volo_ritorno" sono obbligatori per concludere l'acquisto di una pratica mediante la funzione "bookingRoomsAll".

**Output:**

- **info**: contiene due elementi:
	- **key_hotel**: codice necessario per concludere l'acquisto di un pacchetto mediante la chimata a "bookingRoomsAll",
	- **fllights**: contiene le informazioni associate al/ai volo/i
	- **rooms**: informazioni sulle stanze
- **rooms**:
	- **codice_hid**: sequenza di caratteri che identifica la stanza ed è obbligatorio per effettuare una prenotazione (vedere bookingRoomsAll)
	- **codice_hid_ext**: descrizione estesa del codice_hid
	- **netto**: può assumere i valori 0 oppure 1 ed è riferito al prezzo
	- **commissioni**: indica il valore della commissione in percentuale
	- **commissione_imp**: indica l'importo della commissione
	- **codice_trattamento**: sigla che definisce il trattamento applicato durante il soggiorno; si può ottenere un elenco completo dei trattamenti mediante la funzione "getTratments". Questo valore è richiesto in fase di acquisto del pacchetto
	- **codice_sistemazione**: codice che identifica la descrizione estesa della stanza; fare riferimento ai valori restituiti dalla funzione "getAccomodations" per le descrizioni estese
	- **prezzo**: indica l'importo totale per il soggiorno nel periodo richiesto con i trattamenti riportati. Nell'importo presentato è inclusa la quota assicurazione Prenota Sicuro Plus, l'aaicurazione obbligatoria e gli oneri del volo (prefisso "prezzi_acc_")
	- **prezzoPsPlus**: importo dell'assicurazione facoltativa (Prenota Sicuro Plus) già inclusa nel prezzo al punto sopra
	- **disponibilità**: n° di stanze ancora disponibili presso la struttura
	- **pax**: n° totale di persone (bambini inclusi)
	- **chd**: n° di bambini; il n° di adulti può essere ricavato dalla formula (pax - chd)
	- **desc_sistemazione**: descrizione aggiuntiva

**NB:** nel caso in cui i posti sul volo siano disponibili solo su richiesta, il campo *dispo_volo* conterrà il valore **RQ**.

**Parametri obbligatori**:
- key_hotel
- key_volo_andata
- classe_volo_1
- key_volo_ritorno
- codice_hid (per ogni stanza)
- codice_trattamento (per ogni stanza)

**NOTA BENE**: si possono verificare situazioni "anomale", quando i posti sul volo sono "on request" e quindi momentaneamente non prenotabili; in tal caso il campo "dispo_volo" conterrà la dicitura "RQ" e non la reale disponibilità del volo: non è possibile acquistare questo tipo di pacchetto.


**Esempio Request & Response Errati: codice struttura errato**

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
         "codice_struttura":"asdf",
         "lang":"it",
         "data_inizio":"2016-10-09",
         "data_fine":"2016-10-16",
         "aeroporto": "MXP",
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
  "Error": "Room typology not available"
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
      <codice_struttura>asdf</codice_struttura>
      <lang>it</lang>
      <data_inizio>2016-10-09</data_inizio>
      <data_fine>2016-10-16</data_fine>
      <aeroporto>MXP</aeroporto>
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
  

  <checkRoomsAllRS>
    <response>
      { "Error": "Room typology not available" }
    </response>
  </checkRoomsAllRS>
```