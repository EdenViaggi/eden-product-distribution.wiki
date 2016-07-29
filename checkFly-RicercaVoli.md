#checkFly - Ricerca Voli

**Descrizione:** La ricerca dei voli nel database avviene con la chiamata alla funzione checkFly.

**Esempio Request:** Viene cercato un volo (solo andata) da Mila Malpensa (MXP) a Sharm El Sheik (SSH) con data di partenza il 24-11-2013 e rientro il 31-11-2013. I viaggiatori sono 2 adulti.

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
         "apt_from":"MXP",
         "apt_to":"RMF",
         "data_partenza":"2016-10-02",
         "data_rientro":"2016-10-09",
         "classe":"Y",
         "adulti":2,
         "children":1,
         "infant":0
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
			<apt_from>MXP</apt_from>
			<apt_to>RMF</apt_to>
			<data_partenza>2016-10-02</data_partenza>
			<data_rientro>2016-10-09</data_rientro>
			<classe>Y</classe>
			<adulti>2</adulti>
			<children>1</children>
			<infant>0</infant>
		</core>
	</1>
```
	

**Input:**:
- **username/password:** username e password assegnate
- **apt_from:** codice IATA dell'aeroporto di partenza
- **apt_to:** codice IATA dell'aeroport di destinazione
- **data_partenza:** data di partenza richiesta; formato YYYY-MM-DD (2012-07-10)
- **data_rientro:** può essere sia una string vuota che un data in formato YYYY-MM-DD; in quest'ultimo caso viene cercata all'interno della base dati di Eden Viaggi una soluzione che abbia come data di partenza il valore specificato in data_partenza e come data di rientro la data specificato in data_rientro. Generalmente i risultati ottenuti sono i voli a/r legati ai pacchetti vacanza
- **classe:** indica la classe in cui si desidera viaggiare; volori possibili: Y, J, C
- **adulti:** n° di passeggeri adulti; massimo 4
- **children:** n° di bambini; massimo 4
- **infant:** n° di neonati; massimo 4

**Esempio Response:**

**REST (esito positivo)**
```json

```

**REST (esito negativo)**
```json

```

**SOAP (esito positivo)**
```xml

```

SOAP (esito negativo) XML:
```xml

```

**NB**: il risultato contiene i campi necessari per terminare la prenotazione di un volo: i campi da "ricordare" sono **key_pacchetto** e **a_dt_partenza**.

**Output:**
- **key_pacchetto**: codice identificativo del/i volo/i, necessario per acquistare un volo
- **prezzo_adulto**: perzzo totale degli adulti
- **prezzo_child**: prezzo totale dei bambini
- **prezzo_infant**: prezzo totale dei neonati
- **commissioni**: se vale Y indica che sono state applicate delle commissioni
- **perc_commissioni**: percentaule delle commissioni
- **a_**: tutti i parametri che hanno questi due caratteri come prefisso, appartengono al volo di andata
- **r_**: tutti i parametri che hanno questi due caratteri come prefisso, appartengono al volo di ritorno