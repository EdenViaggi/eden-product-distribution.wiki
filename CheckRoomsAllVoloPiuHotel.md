#CheckRoomsAll: Volo + Hotel
Una volta identificato il pacchetto che si vuole acquistare, è necessario verificare la reale disponibilità delle stanze e dei voli, contraollando le diverse tipologie e caratteristiche delle stanze e le informazioni associate ai voli.
In questa fase sono necessari 3 parametri:
- **codice_struttura**: ottenuto dalla funzione "getCacheDataAll"
- Avrooms: lo stesso usato nella funzione "getCacheDataAll"
- l'aeroporto di partenza: codice IATA dell'aerporto da cui si desidera partire

Sintassi:
soap checkRoomsAll(string username, string password, string codice_struttura, date data_inizio, date data_fine, Avrooms rooms, string aeroporto, string lang)

Parametri:
username/password: username e password assegnati
codice_struttura: identificativo della struttura presso la quale il cliente vuole soggiornare; ogni struttura restituita dalla funzione "getCacheDataAll" ha associato questo valore
data_inizio/fine: data di inizio/fine soggiorno richiesta; formato YYY-MM-DD (2012-07-10)
rooms: identico al parametro rooms della funzione "getCacheDataAll"
aeroporto: codice IATA dell'aeroport di partenza
lang: inidica la lingua in cui si vuole ricevere i risultati

Esempio:
Richiesta di una stanza per 2 adulti; data inizio soggiorno 25/11/2013, data fine soggiorno 01/12/2013, presso la struttura Abo Nawas Beach Resort di Marsa Alam (codice struttura 001MLL47746H), partenza dall'aeroporto di Bologna.

	client = new SoapClient("http://195.96.200.202/webservice/ws/service");
    List<Avroom> rooms = new ArrayList<>();
    Avroom avroom_1 = new Avroom();
    avroom_1.setAdults(2);
    rooms.add(avroom_1);
    res = client.checkRoomsAll("00100", "XXXXXX", "001MML47746H", "2013-11-25", "2013-12-01", rooms, "BLQ", "it");

Response JSON:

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


Response XML:

	<info>
		<key_hotel>MML47746</key_hotel>
		<flights>
			<apt_partenza>BLQ</apt_partenza>
			<apt_destino>RMF</apt_destino>
			<volo_andata_data_partenza>2013-11-25</volo_andata_data_partenza>
			<volo_andata_ora_partenza>19:10</volo_andata_ora_partenza>
			<volo_andata_ora_arrivo>23:30</volo_andata_ora_arrivo>
			<volo_andata_data_arrivo>2013-12-01</volo_andata_data_arrivo>
			<volo_andata_sigla>JN</volo_andata_sigla>
			<volo_andata_numero>2625</volo_andata_numero>
			<volo_ritorno_data_partenza>2013-11-25</volo_ritorno_data_partenza>
			<volo_ritorno_ora_partenza>13:20</volo_ritorno_ora_partenza>
			<volo_ritorno_ora_arrivo>17:50</volo_ritorno_ora_arrivo>
			<volo_ritorno_data_arrivo>2013-12-01</volo_ritorno_data_arrivo>
			<volo_ritorno_sigla>JN</volo_ritorno_sigla>
			<volo_ritorno_numero>2626</volo_ritorno_numero>
			<prezzi_acc_adulti></prezzi_acc_adulti>
			<prezzi_acc_child></prezzi_acc_child>
			<prezzi_acc_infant>138.90</prezzi_acc_infant>
			<prezzi_acc_file></prezzi_acc_file>
			<key_volo_andata>000247340</key_volo_andata>
			<key_volo_ritorno>000247373</key_volo_ritorno>
			<scali1></scali1>
			<scali2></scali2>
			<classe_volo_1>Y</classe_volo_1>
			<dispo_volo>20</dispo_volo>
		</flights>
	</info>
	<rooms>
		<1>
			<codice_hid>DB</codice_hid>
			<codice_hid_ext>Camera doppia</codice_hid_ext>
			<netto>0</netto>
			<commissione>15.00</commissione>
			<codice_trattamento>AI</codice_trattamento>
			<codice_sistemazione>DB</codice_sistemazione>
			<prezzo>1279.30</prezzo>
			<prezzoPsPlus>49.40</prezzoPsPlus>
			<commissione_imp>130.50</commissione_imp>
			<disponibilita>5</disponibilita>
			<pax>2</pax>
			<chd>0</chd>
			<desc_sistemazione>Camera doppia</desc_sistemazione>
		</1>
		<1>
			<codice_hid>DB</codice_hid>
			<codice_hid_ext>Camera doppia</codice_hid_ext>
			<netto>0</netto>
			<commissione>15.00</commissione>
			<codice_trattamento>HAI</codice_trattamento>
			<codice_sistemazione>DB</codice_sistemazione>
			<prezzo>1335.30</prezzo>
			<prezzoPsPlus>49.40</prezzoPsPlus>
			<commissione_imp>138.90</commissione_imp>
			<disponibilita>5</disponibilita>
			<pax>2</pax>
			<chd>0</chd>
			<desc_sistemazione>Camera doppia</desc_sistemazione>
		</1>
	</rooms>

Per questa struttura la risposta mostra una sola tipologia di stanza. Ci possono essere strutture che oggrono diverse tipologie di stanze: doppia standard (come questo caso), doppia superior, doppia vista mare, ecc.

Si noti che la struttura ha due tipologie di stanza doppia, le quali rendono differente il prezzo totale del pacchetto. Questa differenza è da attribuirse al trattamento: AI o HAI.

Descrizione dei campi:
**info**: contiene due elementi:
	-**key_hotel**: codice necessario per concludere l'acquisto di un pacchetto mediante la chimata a "bookingRoomsAll",
	-**fllights**: contiene le informazioni associate al/ai volo/i

Note:
- i valori con prefisso "prezzi_acc_" si riferiscono ai prezzi accessori (oneri) legati al volo e sono già inclusi nel campo prezzo;
- i campi "key_volo_andata", "classe_volo_1", "key_volo_ritorno" sono obbligatori per concludere l'acquisto di una pratica mediante la funzione "bookingRoomsAll".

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