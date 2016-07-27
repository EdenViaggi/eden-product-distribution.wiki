#bookEdenFly - Prenotazione Volo

**Descrizione:** La prenotazione di un volo avviene tramite la chiamata alla funzione bookFly. Alcuni parametri sono ottenuti dalla funzione precendente (checkFly), in particolare: **key_pacchetto** e **a_dt_partenza**.

**Esempio Request:** prenotazione di un volo in data 24/11/2013 da Milano Malpensa a Sharm El Sheik con ritorno per due adulti.

**REST** 
```json
{
	"username": "00100",
	"password": "XXXXXX",
	"key_pacchetto": "2316",
	"a_dt_partenza": "2013-11-24",
	"adulti": 2,
	"bambini": 0,
	"infanti": 0,
	"passeggeri": [
		{
			"title": "Mr",
			"name": "Test1",
			"surname": "TestSurname",
			"born": "1976-08-26",
			"phone": "",
			"cf": ""
		},
		{
			"title": "Mrs",
			"name": "Test2",
			"surname": "Test2Surname",
			"born": "1974-08-26",
			"phone": "",
			"cf": ""
		}
	]
}
```

**SOAP**
	
	<bookEdenFlyRQ>
		<username>00100</username>
		<password>XXXXXX</password>
		<key_pacchetto>2316</key_pacchetto>
		<a_dt_partenza>2013-11-24</a_dt_partenza>
		<adulti>2</adulti>
		<bambini>0</bambini>
		<infanti>0</infanti>
		<passeggeri>
			<passeggero>
				<title>Mr</title>
				<name>Test1</name>
				<surname>TestSurname</surname>
				<born>1976-08-26</born>
				<phone></phone>
				<cf></cf>
			</passeggero>
			<passeggero>
				<title>Mrs</title>
				<name>Test2</name>
				<surname>Test2Surname</surname>
				<born>1974-08-26</born>
				<phone></phone>
				<cf></cf>
			</passeggero>
		</passeggeri>	
	</bookEdenFlyRQ>

**Input:**:
- **username/password:** username e password assegnati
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
	"status": "OK",
	"cod_pratica": "2188096",
	"prezzo": "1.001,00",
	"commissioni": "15,00",
	"netto": 1,
	"righePreventivo": [
		{
			"tipo": "Volo Andata",
			"quantita": " 2",
			"importo": "300,00",
			"segno": "+",
			"descrizione": "Volo MILANO MALPENSA/SHARM EL SHEIKH",
			"in": "24/11/13",
			"out": "",
			"aer_partenza": "MXP",
			"aer_arrivo": "SSH",
			"cod_volo": "BV 744 Y 7:00 12:10",
			"operatore_volo": "BV",
			"classe_volo": "Y",
			"extra": ""
		},
		{
			"tipo": "Descrizione",
			"quantita": "",
			"importo": "",
			"segno": "",
			"descrizione": "BV 744 Y 7:00 12:10 Pax: 2Ad.- 1Ch."
		},
		{
			"tipo": "Voci varie",
			"quantita": " 1",
			"importo": "66,18",
			"segno": "+",
			"descrizione": "Adeguamento carburante"
		},
		{
			"tipo": "Voci varie",
			"quantita": " 2",
			"importo": "188,34",
			"segno": "+",
			"descrizione": "Oneri ADULTI"
		},
		{
			"tipo": "Voci varie",
			"quantita": " 1",
			"importo": "90,38",
			"segno": "+",
			"descrizione": "Oneri CHILD"
		},
		{
			"tipo": "Volo Ritorno",
			"quantita": " 2",
			"importo": "",
			"segno": "",
			"descrizione": "Volo SHARM EL SHEIKH/MILANO MALPENSA",
			"in": "31/11/13",
			"out": "31/11/13",
			"aer_partenza": "SSH",
			"aer_arrivo": "MXP",
			"cod_volo": "BV 745 Y 22:10 2:40",
			"operatore_volo": "BV",
			"classe_volo": "Y",
			"extra": ""
		},
		{
			"tipo": "Descrizione",
			"quantita": "",
			"importo": "",
			"segno": "",
			"descrizione": "BV 745 Y 22:10 2:40 Pax:2Ad.-1Ch."
		},
		{
			"tipo": "Assicurazione Obbligatoria",
			"quantita": " 2",
			"importo": "282,00",
			"segno": "+",
			"descrizione": "Prenota Sicuro"
		},
		{
			"tipo": "Assicurazione facoltativa",
			"quantita": " 2",
			"importo": "74,10",
			"segno": "+",
			"descrizione": "Prenota Sicuro PLUS (facoltativo)"
		}
	]
}
```

**REST (esito negativo)**

	[
		{
			"status": "KO"
		},
		{
			"message": "Impossibile generare un preventivo"
		}
	]

**SOAP (esito positivo)**

	<?xml version="1.0" encoding="UTF-8" ?>
	<bookEdenFlyRS>
		<response>
			{ "status": "OK", "cod_pratica": "2188096", "prezzo": "1.001,00", "commissioni": "15,00", "netto": 1, "righePreventivo": [ { "tipo": "Volo Andata", "quantita": " 2", "importo": "300,00", "segno": "+", "descrizione": "Volo MILANO MALPENSA/SHARM EL SHEIKH", "in": "24/11/13", "out": "", "aer_partenza": "MXP", "aer_arrivo": "SSH", "cod_volo": "BV 744 Y 7:00 12:10", "operatore_volo": "BV", "classe_volo": "Y", "extra": "" }, { "tipo": "Descrizione", "quantita": "", "importo": "", "segno": "", "descrizione": "BV 744 Y 7:00 12:10 Pax: 2Ad.- 1Ch." }, { "tipo": "Voci varie", "quantita": " 1", "importo": "66,18", "segno": "+", "descrizione": "Adeguamento carburante" }, { "tipo": "Voci varie", "quantita": " 2", "importo": "188,34", "segno": "+", "descrizione": "Oneri ADULTI" }, { "tipo": "Voci varie", "quantita": " 1", "importo": "90,38", "segno": "+", "descrizione": "Oneri CHILD" }, { "tipo": "Volo Ritorno", "quantita": " 2", "importo": "", "segno": "", "descrizione": "Volo SHARM EL SHEIKH/MILANO MALPENSA", "in": "31/11/13", "out": "31/11/13", "aer_partenza": "SSH", "aer_arrivo": "MXP", "cod_volo": "BV 745 Y 22:10 2:40", "operatore_volo": "BV", "classe_volo": "Y", "extra": "" }, { "tipo": "Descrizione", "quantita": "", "importo": "", "segno": "", "descrizione": "BV 745 Y 22:10 2:40 Pax:2Ad.-1Ch." }, { "tipo": "Assicurazione Obbligatoria", "quantita": " 2", "importo": "282,00", "segno": "+", "descrizione": "Prenota Sicuro" }, { "tipo": "Assicurazione facoltativa", "quantita": " 2", "importo": "74,10", "segno": "+", "descrizione": "Prenota Sicuro PLUS (facoltativo)" } ] }
		</response>
	</bookEdenFlyRS>

**SOAP (esito negativo)**

	<bookEdenFlyRS>
		<response>
			[ { "status": "KO" }, { "message": "Impossibile generare un preventivo" } ]
		</response>
	</bookEdenFlyRS>

Questo è lo stesso esempio della funzione checkFly ma con un prezzo molto maggiore. Queto è dovuto al fatto che checkFly non considera l'adeguamento carburante, le età dei bambini ed eventuali assicurazioni. In questo caso il solo volo di a/r per i tre passeggeri è costato 300,00€ mentre gli importi che hanno fatto la differenza sono stati:
- **adeguamento carbunte**: 66,18€
- **oneri adulti**: 188,34€
- **oneri child**: 90, 38€
- **assicurazione obbligatoria**: 282,00€
- **assicurazione facoltativa**: 74,10€

Sommando tutti questi valori alla 300,00€ del viaggio, si ha il totale di 1.001,00€.