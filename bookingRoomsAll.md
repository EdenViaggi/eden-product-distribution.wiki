#bookingRoomsAll
Questa funzione serve ad effettuare l'acuisto di un pacchetto: in caso di prenotazione valida, vengono restituiti:
- **codice pratica**
- **prezzo totale**
- **commissioni**
- **se il prezzo è netto, l'eventuale costo dell'assicurazione facoltativa**
- **tutte le informazioni relative al viaggio aereo di andata e ritorno**
In caso di esito negativo viene generato un messsaggio di errore.

Sintassi:
soap bookingRoomsAll(string username, string password, date data_inizio, date data_fine, string key_hotel, Rooms rooms, boolean psplus, string key_volo_andata, string classe_volo_1, string key_volo_ritorno)

Parametri:
- username/password: username e password assegnati
- data_inizio/fine: data di inizio/fine soggiorno richiesta; formato YYYY-MM-DD (2012-07-10)
- key_hotel: codice identificativo della struttura presso la quale si desidera prenotare; valore associato ad ogni struttura; ottenuto dalla funzione "checkRoomsAll (attributo key_hotel)". 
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

	res = client.bookingRoomsAll("00100", "XXXXXX", "2013-11-11", "2013-12-01", "MML47746", rooms, true, "000247340", "Y", "000247373");

Risposta (esito positivo) JSON:

{
	"status": "OK",
	"cod_pratica": "1374956",
	"prezzo": "1.295,42",
	"prezzoPsPlus": 0,
	"commissioni": "42.45",
	"netto": 1,
	"andataCodVolo": "JN 2625 Y 19:10 23:30",
	"andataAerPartenza": "BLQ",
	"andataAerArrivo": "RMF",
	"andataCodOperatore": "JN",
	"andataClasseVolo": "Y",
	"andataDataPartenza": "2013-11-25 19:10",
	"andataDataArrivo": "2013-11-01 23:30",
	"ritornoCodVolo": "JN 2626 Y 13:20 17:50",
	"ritornoAerPartenza": "RMF",
	"ritornoAerArrivo": "BLQ",
	"ritornoCodOperatore": "JN",
	"ritornoClasseVolo": "Y",
	"ritornoDataPartenza": "2013-12-01 13:20",
	"ritornoDataArrivo": "2013-12-01 17:50"	
}

Risposta (esito positivo) XML:

	<status>OK</status>
	<cod_pratica>1374956</cod_pratica>
	<prezzo>1.295,42</prezzo>
	<prezzoPsPlus>0</prezzoPsPlus>
	<commissioni>42.45</commissioni>
	<netto>1</netto>
	<andataCodVolo>JN 2625 Y 19:10 23:30</andataCodVolo>
	<andataAerPartenza>BLQ</andataAerPartenza>
	<andataAerArrivo>RMF</andataAerArrivo>
	<andataCodOperatore>JN</andataCodOperatore>
	<andataClasseVolo>Y</andataClasseVolo>
	<andataDataPartenza>2013-11-25 19:10</andataDataPartenza>
	<andataDataArrivo>2013-11-01 23:30</andataDataArrivo>
	<ritornoCodVolo>JN 2626 Y 13:20 17:50</ritornoCodVolo>
	<ritornoAerPartenza>RMF</ritornoAerPartenza>
	<ritornoAerArrivo>BLQ</ritornoAerArrivo>
	<ritornoCodOperatore>JN</ritornoCodOperatore>
	<ritornoClasseVolo>Y</ritornoClasseVolo>
	<ritornoDataPartenza>2013-12-01 13:20</ritornoDataPartenza>
	<ritornoDataArrivo>2013-12-01 17:50</ritornoDataArrivo>

Descrizione campi:
- **status**: indica l'esito della registrazione della pratica
- **cod_pratica**: riferimento alla pratica appena registrata
- **prezzo**: totale pagato dall'acquirente (comprende l'eventuale Prenota Sicuro Plus incluso)
- **prezzoPsPlus**: importo del Prenota Sicuro Plus (se scelto)
- **commissioni**: indica l'importo delle commissioni legate all'agenzia richiedente
- **netto**: indica se il prezzo totale è netto o meno
- i restanti campi sono autoesplicativi e descrivono le informazioni associate ai voli

Risposta (esito negativo) JSON:

{
"error": "Impossibile generare un preventivo: PRV0021 - DATI ERRATI NELLA 1 SISTEMAZIONE RICHIESTA"
}

Risposta (esito negativo) XML:

	<error>
		Impossibile generare un preventivo: PRV0021 - DATI ERRATI NELLA 1 SISTEMAZIONE RICHIESTA
	</error>

Nella definizione delle stanze viene usato il parametro **codice_hid**, che indica il codice associato alla camera da riservare. Nell'esempio c'è una sola stanza doppia **DB**. Questi parametri sono restituiti dalla chiamata checkRoomsAll.