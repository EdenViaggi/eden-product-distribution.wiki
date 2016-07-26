#CheckRoomsAll: Volo + Hotel

**Descrizione:** Una volta identificato il pacchetto che si vuole acquistare, è necessario verificare la reale disponibilità delle stanze e dei voli, controllando le diverse tipologie e caratteristiche delle stanze e le informazioni associate ai voli.

**Esempio Request:** Richiesta di una stanza per 2 adulti; data inizio soggiorno 25/11/2013, data fine soggiorno 01/12/2013, presso la struttura Abo Nawas Beach Resort di Marsa Alam (codice struttura 001MLL47746H), partenza dall'aeroporto di Bologna.

**REST**
```json
{
	"username": "00100",
	"password": "XXXXXX",
	"codice_struttura": "001MML47746H",
	"data_inizio": "2013-11-25",
	"data_fine": "2013-12-01",
	"rooms": [
		{
			"adults": 2
		}
	]
}
```
**SOAP**

	<checkRoomsVoloPiuHotelRQ>
		<username>00100</username>
		<password>XXXXXX</password>
		<codice_struttura>001MSS72047H</codice_struttura>
		<data_inizio>2013-11-25</data_inizio>
		<data_fine>2013-12-01</data_fine>
		<rooms>
			<room>
				<adults>2</adults>
			</room>
		</rooms>
	</checkRoomsVoloPiuHotelRQ> 

**Input:**
- **username**
- **password**
- **codice_struttura:** identificativo della struttura presso la quale il cliente vuole soggiornare; **obbligatorio**; ogni struttura restituita dalla funzione "getCacheDataAll" ha associato questo valore
- **data_inizio/fine:** data di inizio/fine soggiorno richiesta; formato YYY-MM-DD (2012-07-10)
- **rooms:** **obbligatorio**; identico al parametro rooms della funzione "getCacheDataAll"
- **aeroporto:** **obbligatorio**; codice IATA dell'aeroport di partenza
- **lang:** inidica la lingua in cui si vuole ricevere i risultati

**Esempio Response:**

**REST**
```json
{
	"info": {
		"key_hotel": "MML47746",
		"flights": {
			"apt_partenza": "BLQ",
			"apt_destino": "RMF",
			"volo_andata_data_partenza": "2013-11-25",
			"volo_andata_ora_partenza": "19:10",
			"volo_andata_ora_arrivo": "23:30",
			"volo_andata_data_arrivo": "2013-12-01",
			"volo_andata_sigla": "JN",
			"volo_andata_numero": "2625",
			"volo_ritorno_data_partenza": "2013-11-25",
			"volo_ritorno_ora_partenza": "13:20",
			"volo_ritorno_ora_arrivo": "17:50",
			"volo_ritorno_data_arrivo": "2013-12-01",
			"volo_ritorno_sigla": "JN",
			"volo_ritorno_numero": "2626",
			"prezzi_acc_adulti": "",
			"prezzi_acc_child": "",
			"prezzi_acc_infant": "138.90",
			"prezzi_acc_file": "",
			"key_volo_andata": "000247340",
			"key_volo_ritorno": "000247373",
			"scali1": "",
			"scali2": "",
			"classe_volo_1": "Y",
			"dispo_volo": "20"
		}
	},
	"rooms": {
		"1": [
			{
				"codice_hid": "DB",
				"codice_hid_ext": "Camera doppia",
				"netto": "0",
				"commissione": "15.00",
				"codice_trattamento": "AI",
				"codice_sistemazione": "DB",
				"prezzo": "1279.30",
				"prezzoPsPlus": "49.40",
				"commissione_imp": "130.50",
				"disponibilita": "5",
				"pax": "2",
				"chd": "0",
				"desc_sistemazione": "Camera doppia"
			},
			{
				"codice_hid": "DB",
				"codice_hid_ext": "Camera doppia",
				"netto": "0",
				"commissione": "15.00",
				"codice_trattamento": "HAI",
				"codice_sistemazione": "DB",
				"prezzo": "1335.30",
				"prezzoPsPlus": "49.40",
				"commissione_imp": "138.90",
				"disponibilita": "5",
				"pax": "2",
				"chd": "0",
				"desc_sistemazione": "Camera doppia"	
			}
		]
	}
}
```

**SOAP**

	<checkRoomsSoloSoggiornoRS>
		<response>
			{ "info": { "key_hotel": "MML47746", "flights": { "apt_partenza": "BLQ", "apt_destino": "RMF", "volo_andata_data_partenza": "2013-11-25", "volo_andata_ora_partenza": "19:10", "volo_andata_ora_arrivo": "23:30", "volo_andata_data_arrivo": "2013-12-01", "volo_andata_sigla": "JN", "volo_andata_numero": "2625", "volo_ritorno_data_partenza": "2013-11-25", "volo_ritorno_ora_partenza": "13:20", "volo_ritorno_ora_arrivo": "17:50", "volo_ritorno_data_arrivo": "2013-12-01", "volo_ritorno_sigla": "JN", "volo_ritorno_numero": "2626", "prezzi_acc_adulti": "", "prezzi_acc_child": "", "prezzi_acc_infant": "138.90", "prezzi_acc_file": "", "key_volo_andata": "000247340", "key_volo_ritorno": "000247373", "scali1": "", "scali2": "", "classe_volo_1": "Y", "dispo_volo": "20" } }, "rooms": { "1": [ { "codice_hid": "DB", "codice_hid_ext": "Camera doppia", "netto": "0", "commissione": "15.00", "codice_trattamento": "AI", "codice_sistemazione": "DB", "prezzo": "1279.30", "prezzoPsPlus": "49.40", "commissione_imp": "130.50", "disponibilita": "5", "pax": "2", "chd": "0", "desc_sistemazione": "Camera doppia" }, { "codice_hid": "DB", "codice_hid_ext": "Camera doppia", "netto": "0", "commissione": "15.00", "codice_trattamento": "HAI", "codice_sistemazione": "DB", "prezzo": "1335.30", "prezzoPsPlus": "49.40", "commissione_imp": "138.90", "disponibilita": "5", "pax": "2", "chd": "0", "desc_sistemazione": "Camera doppia" } ] } }
		</response>
	</checkRoomsSoloSoggiornoRS>

Per questa struttura la risposta mostra una sola tipologia di stanza. Ci possono essere strutture che offrono diverse tipologie di stanze: doppia standard (come questo caso), doppia superior, doppia vista mare, ecc.

Si noti che la struttura ha due tipologie di stanza doppia, le quali rendono differente il prezzo totale del pacchetto. Questa differenza è da attribuirse al trattamento: AI o HAI.

Note:
- i valori con prefisso "prezzi_acc_" si riferiscono ai prezzi accessori (oneri) legati al volo e sono già inclusi nel campo prezzo;
- i campi "key_volo_andata", "classe_volo_1", "key_volo_ritorno" sono obbligatori per concludere l'acquisto di una pratica mediante la funzione "bookingRoomsAll".

**Output:**
**info**: contiene due elementi:
	-**key_hotel**: codice necessario per concludere l'acquisto di un pacchetto mediante la chimata a "bookingRoomsAll",
	-**fllights**: contiene le informazioni associate al/ai volo/i
	-**rooms**: informazioni sulle stanze

Descrizione campi contenuti in "rooms":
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

Parametri obbligatori per portare a termine una prenotazione (bookingRoomsAll) di un pacchetto:
- key_hotel
- key_volo_andata
- classe_volo_1
- key_volo_ritorno
- codice_hid (per ogni stanza)
- codice_trattamento (per ogni stanza)

**NOTA BENE**: si possono verificare situazioni "anomale", quando i posti sul volo sono "on request" e quindi momentaneamente non prenotabili; in tal caso il campo "dispo_volo" conterrà la dicitura "RQ" e non la reale disponibilità del volo: non è possibile acquistare questo tipo di pacchetto.