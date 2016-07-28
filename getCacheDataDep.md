**Descrizione:**

Permette di richiedere tutte le partenze dei pacchetti (7-14) data una località (o un insieme di località) e un range di date partenza. Data la molte di dati è possibile che i tempi di risposta possano essere lunghi. Non è possibile indicare un range di date superiore ai 7 giorni.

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
         "codice_localita":[  
            655
         ],
         "data_inizio":"2016-10-02",
         "data_fine":"2016-10-09",
         "rooms":[  
            {  
               "adults":2
            }
         ],
         "aeroporto": "MXP",
         "lang": "it"
      }
   }
]
```

**SOAP**
```xml
  <0>
    <auth>
      <username>24515</username>
      <password>P4T26O</password>
    </auth>
  </0>
  <1>
    <core>
      <codice_localita>655</codice_localita>
      <data_inizio>2016-10-02</data_inizio>
      <data_fine>2016-10-09</data_fine>
      <rooms>
        <room>
          <adults>2</adults>
        </room>
      </rooms>
      <aeroporto>MXP</aeroporto>
      <lang>it</lang>
    </core>
  </1>
```

**Input:**
- **username:** username 
- **password:** password
- **codice_localita:** sequenza di valori interi (da 1 a n). Gli elementi **devono** essere compresi tra parentesi quadre. I valori sono separati da virgola ed identificano le località nelle quali ricercare le strutture che hanno disponibilità. Tali codici si ottengono dalla funzione *getPlaces()*
- **lang:** lingua in cui si vogliono ottenere i risultati
- **aeroporto:** codice IATA dell'aeroporto da cui si vuole partire
- **data_inizio/fine:** data di inizio/fine soggiorno; formato YYYY-MM-DD (2016/07/28)
- **rooms:** array di oggetti di tipo *room* (max 4 camere per chiamata). Ogni *room* contiene il numero di adulti (**adults**) e le età degli eventuali bambini (**childs, array di elementi child**).

**Esempio Response:**

**REST (esito positivo)**
```json
{
  "0": [
    {
      "info": {
        "codice_struttura": "001SHV58172H",
        "model": "Eden Village Premium",
        "denominazione": "Tamra Beach",
        "localita": "SHARM EL SHEIKH",
        "regione": "Sharm El Sheikh",
        "nazione": "EGITTO",
        "numero_notti": "7",
        "prezzi_acc_adulti": "112.51",
        "prezzi_acc_child": "103.69",
        "apt_partenza": "MXP",
        "apt_destino": "SSH",
        "volo_andata_data_partenza": "2016-10-06",
        "volo_andata_ora_partenza": "9:00",
        "volo_andata_ora_arrivo": "14:05",
        "volo_andata_data_arrivo": "2016-10-06",
        "volo_andata_sigla": "IG",
        "volo_andata_numero": "7804",
        "volo_ritorno_data_partenza": "2016-10-13",
        "volo_ritorno_ora_partenza": "14:50",
        "volo_ritorno_data_arrivo": "2016-10-13",
        "volo_ritorno_ora_arrivo": "18:10",
        "volo_ritorno_sigla": "IG",
        "volo_ritorno_numero": "7805",
        "key_volo_andata": "642905",
        "key_volo_ritorno": "642932",
        "scali1": "",
        "scali2": "",
        "classe_volo_1": "Y",
        "data_inizio": "2016-10-06",
        "data_fine": "2016-10-13",
        "linea": "E"
      }
    },
    {
      "rooms": [
        {
          "cod_trattamento": "HAI",
          "cd_sistemazione": "DB ELI",
          "pax": "2",
          "chd": "0",
          "best_price": "834.0",
          "totalePratica": "1339.62",
          "importoCommissionabile": "834.0",
          "importoCommissioni": "25.02",
          "prenotaSicuro": "228.0",
          "prenotaSicuroPlus": "52.6",
          "ad_valutari": "0.0",
          "ad_carburante": "0.0",
          "carbon_tax": "0.0"
        }
      ]
    }
  ],
  ...
}
```

**SOAP (esito positivo)**
```xml
  <getCacheDataRS>
    <response>
      { "0": [ { "info": { "codice_struttura": "001SHV58172H", "model": "Eden Village Premium", "denominazione": "Tamra Beach", "localita": "SHARM EL SHEIKH", "regione": "Sharm El Sheikh", "nazione": "EGITTO", "numero_notti": "7", "prezzi_acc_adulti": "112.51", "prezzi_acc_child": "103.69", "apt_partenza": "MXP", "apt_destino": "SSH", "volo_andata_data_partenza": "2016-10-06", "volo_andata_ora_partenza": "9:00", "volo_andata_ora_arrivo": "14:05", "volo_andata_data_arrivo": "2016-10-06", "volo_andata_sigla": "IG", "volo_andata_numero": "7804", "volo_ritorno_data_partenza": "2016-10-13", "volo_ritorno_ora_partenza": "14:50", "volo_ritorno_data_arrivo": "2016-10-13", "volo_ritorno_ora_arrivo": "18:10", "volo_ritorno_sigla": "IG", "volo_ritorno_numero": "7805", "key_volo_andata": "642905", "key_volo_ritorno": "642932", "scali1": "", "scali2": "", "classe_volo_1": "Y", "data_inizio": "2016-10-06", "data_fine": "2016-10-13", "linea": "E" } }, { "rooms": [ { "cod_trattamento": "HAI", "cd_sistemazione": "DB ELI", "pax": "2", "chd": "0", "best_price": "834.0", "totalePratica": "1339.62", "importoCommissionabile": "834.0", "importoCommissioni": "25.02", "prenotaSicuro": "228.0", "prenotaSicuroPlus": "52.6", "ad_valutari": "0.0", "ad_carburante": "0.0", "carbon_tax": "0.0" } ] } ], ... }
    </response>
  </getCacheDataRS>
```

**Output**
- **info:** contiene generalitù relative alla struttura ed i dati specifici che serviranno per verificare l'effettiva disponibilità della struttura (chiamata alla funzione *checkRooms*):
  - **codice_struttura:** codice identificativo della struttura
  - **model:** indica l'eventuale tipologia di struttura
  - **denominazione**
  - **localita**
  - **regione**
  - **nazione**
  - **prezzi_acc_adulti**
  - **prezzi_acc_child**
  - **linea**
- **rooms:** array di *room* che contiene le generalità delle stanze richieste:
  - **cod_trattamento:** indica il trattamento associato alla stanza
  - **cd_sistemazione:** codice identificativo della stanza
  - **chd:** numero di bambini
  - **best_price:** prezzo totale trovato (*N.B.: prezzo commissionabile*)
  - **totalePratica:** totale commissionabile della pratica (rappresenta il prezzo base + gli eventuali oner, Prenota Sicuro e Prenota Sicuro Plus)
  - **importoCommissionabile:** importo della base per il calcolo delle commissioni
  - **prenotaSicuro:** importo relativo al *Prenota Sicuro*
  - **prenotaSicuroPlus:** importo relativo al *Prenota Sicuro Plus*
  - **ad_valutari:** adeguamenti valutari
  - **ad_carburante:** adeguamento carburante
  - **carbon_tax:** importo relativo alla *carbon tax*

  **Esempio Request & Response Errati: codice_località errato**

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
         "codice_localita":[  
            65
         ],
         "data_inizio":"2016-10-02",
         "data_fine":"2016-10-09",
         "rooms":[  
            {  
               "adults":2
            }
         ],
         "aeroporto": "MXP",
         "lang": "it"
      }
   }
]


{
  "error": "No structures found"
}
```

**SOAP**
```xml
  <0>
    <auth>
      <username>24515</username>
      <password>P4T26O</password>
    </auth>
  </0>
  <1>
    <core>
      <codice_localita>655</codice_localita>
      <data_inizio>2016-10-02</data_inizio>
      <data_fine>2016-10-09</data_fine>
      <rooms>
        <room>
          <adults>2</adults>
        </room>
      </rooms>
      <aeroporto>MXP</aeroporto>
      <lang>it</lang>
    </core>
  </1>

  <getCacheDataDepRS>
    <response>
      { "error": "No structures found" }
    </response>
  </getCacheDataDepRS>
```