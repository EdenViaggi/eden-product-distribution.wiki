**Descrizione:**
La prenotazione di un volo avviene tramite la chiamata alla funzione bookFly. Alcuni parametri sono ottenuti dalla funzione precendente (checkFly), in particolare: **key_pacchetto** e **a_dt_partenza**.

**Esempio Request:** prenotazione di un volo in data 24/11/2013 da Milano Malpensa a Sharm El Sheik con ritorno per due adulti.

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
         "key_pacchetto":"2316",
         "a_dt_partenza":"2013-03-24",
         "adulti":"2",
         "bambini":"1",
         "infanti":"0",
         "passeggeri":[  
            {  
               "title":"Sig.",
               "name":"prova",
               "surname":"prova",
               "born":"1975-01-06",
               "phone":"+383382742333",
               "cf":""
            },
            {  
               "title":"Sig.ra",
               "name":"prova",
               "surname":"prova",
               "born":"1976-08-26",
               "phone":"",
               "cf":""
            },
            {  
               "title":"",
               "name":"prova",
               "surname":"prova",
               "born":"2010-03-01",
               "phone":"",
               "cf":""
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
			<username>24515</username>
			<password>P4T26O</password>
		</auth>
	</0>
	<1>
		<core>
			<key_pacchetto>2316</key_pacchetto>
			<a_dt_partenza>2013-03-24</a_dt_partenza>
			<adulti>2</adulti>
			<bambini>1</bambini>
			<infanti>0</infanti>
			<passeggeri>
				<passeggero>
					<title>Sig.</title>
					<name>prova</name>
					<surname>prova</surname>
					<born>1975-01-06</born>
					<phone>+383382742333</phone>
					<cf></cf>
				</passeggero>
				<passeggero>
					<title>Sig.ra</title>
					<name>prova</name>
					<surname>prova</surname>
					<born>1976-08-26</born>
					<phone></phone>
					<cf></cf>
				</passeggero>
				<passeggero>
					<title></title>
					<name>prova</name>
					<surname>prova</surname>
					<born>2010-03-01</born>
					<phone></phone>
					<cf></cf>
				</passeggero>
			</passeggeri>		
		</core>
	</1>
```

**Input:**:
- **auth:**
   - **usernae/password:** username e password assegnati
- **key_pacchetto:** codice associato al volo richiesto, ossia il parametro **key_pacchetto** restituito dalla funzione **checkFly**
- **a_dt_partenza:** data di partenza in formato YYYY-MM-DD, ossia il parametro **a_dt_partenza** restituito dalla funzione **checkFly**
- **adulti:** n° adulti (più di 12 anni) che viaggeranno; massimo 4
- **bambini:** n° bambini (da 2 a 12 anni) che viaggeranno; massimo 4
- **infanti:** n° di neonati (fino a 2 anni non compiuti) che viaggeranno; massimo 4
- **passegger:** array di Person che comunico a Eden Viaggi i dati dei passeggeri; tanti Person quanti sono i passeggeri; massimo 12.
	- **title:** identifica il titolo dell'ospite e deve essere uno dei seguenti valori: MR, MS, Sig.ra, Sig. Può essere vuoto se l'ospite in questione è un bambino (meno di 12 anni), altrimenti è sempre obbligatorio
	- **name:** nome dell'ospite; obbligatorio
	- **surname:** il cognome dell'ospite; obbligatorio
	- **born:** data di nascita dell'ospite nel formato YYYY-MM-DD; obbligatorio;
	- **phone:** numero di telefono dell'ospite; può essere vuoto, ma deve essere sempre dichiarato;
	- **cf:** codice fiscale dell'ospite; può essere vuoto, ma deve essere sempre dichiarato

**Esempio Response:** 

**REST (esito positivo)** 
```json
{
  "cod_pratica": "3569396",
  "prezzo": {
    "totalDescriptionReference": "Totale pratica",
    "totalAmount": "              149,31"
  },
  "netto": "",
  "righePreventivo": [
    {
      "tipo": "Volo Andata",
      "quantita": "  3",
      "importo": "           150,00",
      "segno": "+",
      "descrizione": "Volo MILANO MALPENSA/SHARM EL SHEIKH",
      "in": "24/03/13  7:00",
      "out": "24/03/13 12:10",
      "aer_partenza": "MXP",
      "aer_arrivo": "SSH",
      "cod_volo": "BV  744 Y  7:00 12:10",
      "operatore_volo": "BV",
      "classe_volo": "Y"
    },
    {
      "descrizione": "BV  744 Y  7:00 12:10 Pax:  2Ad.-  1Ch."
    },
    {
      "descrizione": "Trattasi di volo ITC"
    },
    {
      "tipo": "Voci varie",
      "quantita": "  1",
      "importo": "             6,81",
      "segno": "+",
      "descrizione": "ETS (CARBON TAX)"
    },
    {
      "tipo": "Volo Ritorno",
      "quantita": "  3",
      "descrizione": "Volo SHARM EL SHEIKH/MILANO MALPENSA",
      "in": "31/03/13 22:10",
      "out": "01/04/13  2:40",
      "aer_partenza": "SSH",
      "aer_arrivo": "MXP",
      "cod_volo": "BV  745 Y 22:10  2:40",
      "operatore_volo": "BV",
      "classe_volo": "Y"
    },
    {
      "descrizione": "BV  745 Y 22:10  2:40 Pax:  2Ad.-  1Ch."
    },
    {
      "descrizione": "Trattasi di volo ITC"
    },
    {
      "tipo": "Voci varie",
      "quantita": "  1",
      "importo": "             7,50",
      "segno": "-",
      "descrizione": "Sconto incondizionato Agenzia"
    }
  ]
}
```

**SOAP (esito positivo)**
```xml
	<?xml version="1.0" encoding="UTF-8" ?>
	<bookEdenFlyRS>
		<response>
			{ "cod_pratica": "3569396", "prezzo": { "totalDescriptionReference": "Totale pratica", "totalAmount": " 149,31" }, "netto": "", "righePreventivo": [ { "tipo": "Volo Andata", "quantita": " 3", "importo": " 150,00", "segno": "+", "descrizione": "Volo MILANO MALPENSA/SHARM EL SHEIKH", "in": "24/03/13 7:00", "out": "24/03/13 12:10", "aer_partenza": "MXP", "aer_arrivo": "SSH", "cod_volo": "BV 744 Y 7:00 12:10", "operatore_volo": "BV", "classe_volo": "Y" }, { "descrizione": "BV 744 Y 7:00 12:10 Pax: 2Ad.- 1Ch." }, { "descrizione": "Trattasi di volo ITC" }, { "tipo": "Voci varie", "quantita": " 1", "importo": " 6,81", "segno": "+", "descrizione": "ETS (CARBON TAX)" }, { "tipo": "Volo Ritorno", "quantita": " 3", "descrizione": "Volo SHARM EL SHEIKH/MILANO MALPENSA", "in": "31/03/13 22:10", "out": "01/04/13 2:40", "aer_partenza": "SSH", "aer_arrivo": "MXP", "cod_volo": "BV 745 Y 22:10 2:40", "operatore_volo": "BV", "classe_volo": "Y" }, { "descrizione": "BV 745 Y 22:10 2:40 Pax: 2Ad.- 1Ch." }, { "descrizione": "Trattasi di volo ITC" }, { "tipo": "Voci varie", "quantita": " 1", "importo": " 7,50", "segno": "-", "descrizione": "Sconto incondizionato Agenzia" } ] }
		</response>
	</bookEdenFlyRS>
```

Nel caso il prezzo totale ottenuto dalla bookEdenFly sia maggiore rispetto a quello ottenuto dalla checkFly, la motivazione sta nel fatto che checkFly non considera l'adeguamento carburante, le età dei bambini ed eventuali assicurazioni. In questo caso il solo volo di a/r per i tre passeggeri è costato 300,00€ mentre gli importi che hanno fatto la differenza sono stati:
- **adeguamento carbunte**: 66,18€
- **oneri adulti**: 188,34€
- **oneri child**: 90, 38€
- **assicurazione obbligatoria**: 282,00€
- **assicurazione facoltativa**: 74,10€

Sommando tutti questi valori alla 300,00€ del viaggio, si ha il totale di 1.001,00€.


**Esempio negativo:** key_pacchetto errato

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
         "key_pacchetto":"1234",
         "a_dt_partenza":"2013-03-24",
         "adulti":"2",
         "bambini":"1",
         "infanti":"0",
         "passeggeri":[  
            {  
               "title":"Sig.",
               "name":"prova",
               "surname":"prova",
               "born":"1975-01-06",
               "phone":"+383382742333",
               "cf":""
            },
            {  
               "title":"Sig.ra",
               "name":"prova",
               "surname":"prova",
               "born":"1976-08-26",
               "phone":"",
               "cf":""
            },
            {  
               "title":"",
               "name":"prova",
               "surname":"prova",
               "born":"2010-03-01",
               "phone":"",
               "cf":""
            }
         ]
      }
   }
]


{
  "Error": "Posti disponibili non sufficienti"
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
			<key_pacchetto>2316</key_pacchetto>
			<a_dt_partenza>2013-03-24</a_dt_partenza>
			<adulti>2</adulti>
			<bambini>1</bambini>
			<infanti>0</infanti>
			<passeggeri>
				<passeggero>
					<title>Sig.</title>
					<name>prova</name>
					<surname>prova</surname>
					<born>1975-01-06</born>
					<phone>+383382742333</phone>
					<cf></cf>
				</passeggero>
				<passeggero>
					<title>Sig.ra</title>
					<name>prova</name>
					<surname>prova</surname>
					<born>1976-08-26</born>
					<phone></phone>
					<cf></cf>
				</passeggero>
				<passeggero>
					<title></title>
					<name>prova</name>
					<surname>prova</surname>
					<born>2010-03-01</born>
					<phone></phone>
					<cf></cf>
				</passeggero>
			</passeggeri>		
		</core>
	</1>


	<?xml version="1.0" encoding="UTF-8" ?>
	<bookEdenFlyRS>
		<response>
			{ "Error": "Posti disponibili non sufficienti" }
		</response>
	</bookEdenFlyRS>
```