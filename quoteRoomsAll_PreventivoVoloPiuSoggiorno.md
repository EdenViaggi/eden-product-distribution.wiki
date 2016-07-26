#quoteRoomsAll: richiesta preventivo volo + soggiorno
La presente chiamata permette di ottenere un dettaglio delle righe pratica nei preventivi volo + soggiorno.
Nel flusso logico di prenotazione viene inserita dopo la chiamata checkRoomsAll, una volta individuata la sistemazione desiderata.

URL: http://195.96.200.202/webservice/ws2/service

Sintassi:
soap quoteRoomsAll(String username, String password, date data_inizio, date data_fine, String key_hotel, Rooms rooms, Boolean psplus, String key_volo_andata, String classe_volo_1, String key_volo_ritorno)

Parametri:
- seruname/password: username e password assegnati
- data_inizio/fine: data di inizio/fine soggiorno richiesta; formato YYYY-MM-DD (2012-07-10)
- kay_hotel: codice identificativo della struttura presso la quale si desidera prenotare. Valore associato ad ogni struttura. Ottenuto dalla funzione chekcRoomsAll (attributo key_hotel).
- rooms: array di elementi Room, contenenti i dettagli sulle stanze ed i dati anagrafici degli ospiti (Persons).

	Dettaglio:
	List<Room> rooms = new ArrayList<>();
	Room room_1 = new Room();
	room_1.setCodice_hid("DB");
	room_1.setCodice_trattamento("AI");
	rooms.add(room_1);
	Room room_2 = new Room();
	room_2.setCodice_hid("AI");
	room_2.setCodice_trattamento("C3");
	rooms.add(room_2);

	- **codice_hid**: codice della stanza (ricevuto dalla "checkRooms")
	- **codice_trattamento**: codice del trattamento (ricevuto dalla "checkRooms")
	- **persons**: contiene i dettagli anagrafici degli ospiti e sarà necessario creare una classe Persons per ogni stanza, ognuna di queste conterrà tante classi Person quanti sono gli ospiti per cui viene effettuato il booking. Nell'esempio che segue si richiedono due stanze rispettivamente con due e una persona:

	List<Person> persons = new ArrayList<>();
	Person person_1 = new Person();
	person_1.setTitle("Mr");
	person_1.setName("Test1");
	person_1.setSurname("TestSurname");
	person_1.setBorn("1976-08-26");
	person_1.setPhone("");
	person_1.setCf("");
	persons.add(person_1);
	Person person_2 = new Person();
	person_2.setTitle("Ms");
	person_2.setName("Test2");
	person_2.setSurname("Test2Surname");
	person_2.setBorn("1974-08-26");
	person_2.setPhone("");
	person_2.setCf("");
	persons.add(person_2);
	Person person_3 = new Person();
	person_3.setTitle("Mr");
	person_3.setName("Test1");
	person_3.setSurname("TestSurname");
	person_3.setBorn("1976-08-26");
	person_3.setPhone("");
	person_3.setCf("");
	persons.add(person_3);

		- title: identifica il titolo dell'ospite e deve essere uno dei seguenti valori: MR, MS, Sig.ra, Sig. Può essere vuoto se l'ospite in questione è un bambino (meno di 12 anni), altrimenti è sempre obbligatorio
		- name: nome dell'ospite; obbligatorio
		- surname: il cognome dell'ospite; obbligatorio
		- born: data di nascita dell'ospite nel formato YYYY-MM-DD; obbligatorio;
		- phone: numero di telefono dell'ospite; può essere vuoto, ma deve essere sempre dichiarato;
		- cf: codice fiscale dell'ospite; può essere vuoto, ma deve essere sempre dichiarato
- psplus: facoltativo; se non settato il sistema imposta il suo valore a true; serve per considerare o meno l'importo per l'assicurazione facoltativa (Prenota Sicuro Plus)
- key_volo_andata: codice identificativo del volo  di andata: si ottiene dalla funzione checkRoomsAll
- classe_volo_1: codice identificativo della classe del volo: si ottiene dalla funzione checkRoomsAll
- key_volo_ritorno: codice dientificativo del volo di ritorno: si ottiene dalla funzione checkRoomsAll

Esempio:

	client = new SoapClient("http://195.96.200.202/webservice/ws/service");

	List<Room> rooms = new ArrayList<>();

	Room room_1 = new Room();
	room_1.setCodice_hid("DB");
	room_1.setCodice_trattamento("AI");

	List<person> persons = new ArrayList<>();
	Person person_1 = new Person();
	person_1.setTitle("Mr");
	person_1.setName("Test1");
	person_1.setSurname("TestSurname");
	person_1.setBorn("1976-08-26");
	person_1.setPhone("");
	person_1.setCf("");
	persons.add(person_1);
	Person person_2 = new Person();
	person_2.setTitle("Ms");
	person_2.setName("Test2");
	person_2.setSurname("Test2Surname");
	person_2.setBorn("1974-08-26");
	person_2.setPhone("");
	person_2.setCf("");
	persons.add(person_2);

	room_1.setPersons(persons);

	rooms.add(room_1);

	Room room_2 = new Room();
	room_2.setCodice_hid("AI");
	room_2.setCodice_trattamento("C3");

	List<person> persons = new ArrayList<>();
	Person person_1 = new Person();
	person_1.setTitle("Mr");
	person_1.setName("Test1");
	person_1.setSurname("TestSurname");
	person_1.setBorn("1976-08-26");
	person_1.setPhone("");
	person_1.setCf("");
	persons.add(person_1);
	Person person_2 = new Person();
	person_2.setTitle("Ms");
	person_2.setName("Test2");
	person_2.setSurname("Test2Surname");
	person_2.setBorn("1974-08-26");
	person_2.setPhone("");
	person_2.setCf("");
	persons.add(person_2);

	room_2.setPersons(persons);

	rooms.add(room_2);

	res = client.quoteRoomsAll("45149", "XXXXXX", "2014-04-20", "2014-04-20", "MML47746", rooms, true, "000247340", "Y", "000247373");

Risposta (esito positivo) JSON:

{
	"status":"OK",
	"idSessione":"140217707542000005601830",
	"numPreventivo":"6804773",
	"totalePreventivo":"554,25",
	"righePreventivo": [
		{
			"tipo":"Volo Andata",
			"quantita":" 3",
			"importo":"174,00",
			"segno":"+",
			"descrizione":"Volo BOLOGNA/CAGLIARI"
		},
		{
			"tipo":"Descrizione",
			"quantita":"",
			"importo":"",
			"segno":"",
			"descrizione":"ISS 1656 Y 14:20 15:40"
		},
		{
			"tipo":"Descrizione",
			"quantita":"",
			"importo":"",
			"segno":"",
			"descrizione":"Trattasi di volo di Linea"
		},
		{
			"tipo":"Soggiorno",
			"quantita":"",
			"importo":"210,00",
			"segno":"+",
			"descrizione":"18960 IL BORGO DI PUNTA MARANA tr. NN",
			"in":"20/04/14",
			"out":"27/04/14",
			"cod_struttura":"18960",
			"nome_struttura":"IL BORGO DI PUNTA MARANA",
			"ind_struttura":"LOCALITA' PUNTA MARANA",
			"loc_struttura":"GOLFO DI MARINELLA",
			"naz_struttura":"I","trattamento":"NN"
		},
		{
			"tipo":"Descrizione",
			"quantita":" 1",
			"importo":"",
			"segno":"",
			"descrizione":" 3 pax in Monolocale 3 letti"
		},
		{
			"tipo":"Sconto","quantita":" 1",
			"importo":"21,00",
			"segno":"-",
			"descrizione":"Prenota prima fino al 31/03"
		},
		{
			"tipo":"Voci varie","quantita":" 3",
			"importo":"53,64",
			"segno":"+","descrizione":"Tasse ADULTI"
		},
		{
			"tipo":"Volo Ritorno",
			"quantita":" 3",
			"importo":"",
			"segno":"=",
			"descrizione":"Volo CAGLIARI/BOLOGNA"
		},
		{
			"tipo":"Descrizione",
			"quantita":"",
			"importo":"",
			"segno":"",
			"descrizione":"ISS 1653 Y 16:30 17:50"
		},
		{
			"tipo":"Descrizione",
			"quantita":"",
			"importo":"",
			"segno":"",
			"descrizione":"Trattasi di volo di Linea"
		},
		{
			"tipo":"Voci varie",
			"quantita":" 3",
			"importo":"38,61",
			"segno":"+",
			"descrizione":"Tasse ADULTI"
		},
		{
			"tipo":"Assicurazione Obbligatoria",
			"quantita":" 3",
			"importo":"99,00",
			"segno":"+",
			"descrizione":"Prenota Sicuro"
		}
	],
	"commissioni":0.00,
	"netto":1
}

Risposta (esito positivo) XML:

	<status>OK</status>
	<idSessione>140217707542000005601830</idSessione>
	<numPreventivo>6804773</numPreventivo>
	<totalePreventivo>554,25</totalePreventivo>
	<righePreventivo>
		<tipo>Volo Andata</tipo>
		<quantita> 3</quantita>
		<importo>174,00</importo>
		<segno>+</segno>
		<descrizione>Volo BOLOGNA/CAGLIARI</descrizione>
	</righePreventivo>
	<righePreventivo>
		<tipo>Descrizione</tipo>
		<quantita></quantita>
		<importo></importo>
		<segno></segno>
		<descrizione>ISS 1656 Y 14:20 15:40</descrizione>
	</righePreventivo>
	<righePreventivo>
		<tipo>Descrizione</tipo>
		<quantita></quantita>
		<importo></importo>
		<segno></segno>
		<descrizione>Trattasi di volo di Linea</descrizione>
	</righePreventivo>
	<righePreventivo>
		<tipo>Soggiorno</tipo>
		<quantita></quantita>
		<importo>210,00</importo>
		<segno>+</segno>
		<descrizione>18960 IL BORGO DI PUNTA MARANA tr. NN</descrizione>
		<in>20/04/14</in>
		<out>27/04/14</out>
		<cod_struttura>18960</cod_struttura>
		<nome_struttura>IL BORGO DI PUNTA MARANA</nome_struttura>
		<ind_struttura>LOCALITA' PUNTA MARANA</ind_struttura>
		<loc_struttura>GOLFO DI MARINELLA</loc_struttura>
		<naz_struttura>I</naz_struttura>
		<trattamento>NN</trattamento>
	</righePreventivo>
	<righePreventivo>
		<tipo>Descrizione</tipo>
		<quantita> 1</quantita>
		<importo></importo>
		<segno></segno>
		<descrizione> 3 pax in Monolocale 3 letti</descrizione>
	</righePreventivo>
	<righePreventivo>
		<tipo>Sconto</tipo>
		<quantita> 1</quantita>
		<importo>21,00</importo>
		<segno>-</segno>
		<descrizione>Prenota prima fino al 31/03</descrizione>
	</righePreventivo>
	<righePreventivo>
		<tipo>Voci varie</tipo>
		<quantita> 3</quantita>
		<importo>53,64</importo>
		<segno>+</segno>
		<descrizione>Tasse ADULTI</descrizione>
	</righePreventivo>
	<righePreventivo>
		<tipo>Volo Ritorno</tipo>
		<quantita> 3</quantita>
		<importo></importo>
		<segno>=</segno>
		<descrizione>Volo CAGLIARI/BOLOGNA</descrizione>
	</righePreventivo>
	<righePreventivo>
		<tipo>Descrizione</tipo>
		<quantita></quantita>
		<importo></importo>
		<segno></segno>
		<descrizione>ISS 1653 Y 16:30 17:50</descrizione>
	</righePreventivo>
	<righePreventivo>
		<tipo>Descrizione</tipo>
		<quantita></quantita>
		<importo></importo>
		<segno></segno>
		<descrizione>Trattasi di volo di Linea</descrizione>
	</righePreventivo>
	<righePreventivo>
		<tipo>Voci varie</tipo>
		<quantita> 3</quantita>
		<importo>38,61</importo>
		<segno>+</segno>
		<descrizione>Tasse ADULTI</descrizione>
	</righePreventivo>
	<righePreventivo>
		<tipo>Assicurazione Obbligatoria</tipo>
		<quantita> 3</quantita>
		<importo>99,00</importo>
		<segno>+</segno>
		<descrizione>Prenota Sicuro</descrizione>
	</righePreventivo>
	<commissioni>0</commissioni>
	<netto>1</netto>

Descrizione parametri:
- **status**: rappresenta l'esito della richiesta: se diverso da OK significa che la richiesta non è andata a buon fine
- **idSessione e numPreventivo**: sono i valori necessari per concludere l'acquisto di un preventivo mediante la funzione buyQuoteNr
- **totale_preventivo**: importo totale
- **righe_preventivo**: array di RighePreventivo:
	- **tipo**: definisce il contenuto stesso
	- **quantità**
	- **importo**
	- **segno dell'importo**
	- **descrizione estesa del blocco**
	Se vengono sommati gli importi contenuti nei vari blocchi(rispettando il segno) si otterrà l'importo contenuto in totale_preventivo
- **netto**: può assumere i valori 0 oppure 1, ed è riferito al prezzo
- **commissioni**: indica il valore della commissione in euro