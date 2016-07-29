**Descrizione:**

In base ai parametri richiesti (luogo di destinazione, data inizio e fine soggiorno, adulti, età dei bambini, numero di stanze), è possibile interrogare la base dati di Eden Viaggi e mostrare tutte le strutture presenti. Per ciascuna struttura viene restituito il best price, che corrisponde alla combinazione più economica fra sistemazione e trattamento per ciascuna stanza richiesta.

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
         "codice_localita":[  
            72
         ],
         "lang":"it",
         "data_inizio":"2016-08-01",
         "data_fine":"2016-08-08",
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
      <codice_localita>72</codice_localita>
      <lang>it</lang>
      <data_inizio>2016-08-01</data_inizio>
      <data_fine>2016-08-08</data_fine>
      <rooms>
        <room>
          <adults>2</adults>
          <childs>
            <child>
              3
            </child>
          </childs>
        </room>
      </rooms>
    </core>
  </1>
```

**Input:**
- **auth:**
  - **username:** username 
  - **password:** password
- **core:**
  - **codice_localita:** sequenza di valori interi (da 1 a n). Gli elementi **devono** essere compresi tra parentesi quadre. I valori sono separati da virgola ed identificano le località nelle quali ricercare le strutture che hanno disponibilità. Tali codici si ottengono dalla funzione *getPlaces()*
  - **lang:** lingua in cui si vogliono ottenere i risultati
  - **data_inizio/fine:** data di inizio/fine soggiorno; formato YYYY-MM-DD (2016/07/28)
  - **rooms:** array di oggetti di tipo *room* (max 4 camere per chiamata). Ogni *room* contiene il numero di adulti (**adults**) e le età degli eventuali bambini (**childs**).

**Esempio Response:**

**REST**
```json
{
  "0": [
    {
      "info": {
        "codice_struttura": "001HMY79202H",
        "model": "Family Club",
        "denominazione": "Hotel Marina Club",
        "localita": "BAIA DOMIZIA",
        "regione": "Campania",
        "nazione": "ITALIA",
        "prezzi_acc_adulti": "0.00",
        "prezzi_acc_child": "0.00",
        "linea": "E"
      }
    },
    {
      "rooms": [
        {
          "cod_trattamento": "BB ",
          "cd_sistemazione": "TB PIN",
          "pax": "3",
          "chd": "1",
          "best_price": "760.66",
          "totalePratica": "1109.10",
          "importoCommissionabile": "760.66",
          "importoCommissioni": "22.82",
          "prenotaSicuro": "140.00",
          "prenotaSicuroPlus": "41.10",
          "ad_valutari": "0.00",
          "ad_carburante": "0.00",
          "carbon_tax": "0.00"
        }
      ]
    }
  ],
  "lang": "it"
}
```

**SOAP**
```xml
  <getCacheDataRS>
    <response>
      { "0": [ { "info": { "codice_struttura": "001HMY79202H", "model": "Family Club", "denominazione": "Hotel Marina Club", "localita": "BAIA DOMIZIA", "regione": "Campania", "nazione": "ITALIA", "prezzi_acc_adulti": "0.00", "prezzi_acc_child": "0.00", "linea": "E" } }, { "rooms": [ { "cod_trattamento": "BB ", "cd_sistemazione": "DB PIN", "pax": "2", "chd": "0", "best_price": "760.66", "totalePratica": "1059.40", "importoCommissionabile": "760.66", "importoCommissioni": "22.82", "prenotaSicuro": "104.00", "prenotaSicuroPlus": "27.40", "ad_valutari": "0.00", "ad_carburante": "0.00", "carbon_tax": "0.00" }, { "cod_trattamento": "BB ", "cd_sistemazione": "TB PIN", "pax": "3", "chd": "1", "best_price": "760.66", "totalePratica": "1109.10", "importoCommissionabile": "760.66", "importoCommissioni": "22.82", "prenotaSicuro": "140.00", "prenotaSicuroPlus": "41.10", "ad_valutari": "0.00", "ad_carburante": "0.00", "carbon_tax": "0.00" } ] } ], "lang": "it" }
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
            1
         ],
         "lang":"it",
         "data_inizio":"2016-08-01",
         "data_fine":"2016-08-08",
         "rooms":[  
            {  
               "adults":2,
               "childs":[  
                  3
               ]
            }
         ]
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
      <codice_localita>1</codice_localita>
      <lang>it</lang>
      <data_inizio>2016-08-01</data_inizio>
      <data_fine>2016-08-08</data_fine>
      <rooms>
        <room>
          <adults>2</adults>
          <childs>
            <child>
              3
            </child>
          </childs>
        </room>
      </rooms>
    </core>
  </1>


  <getCacheDataAllRS>
    <response>
      { "error": "No structures found" }
    </response>
  </getCacheDataAllRS>
```