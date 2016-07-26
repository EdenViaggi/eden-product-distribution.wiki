#bookingRooms
La prenotazione avviene con la chiamata alla funzione "bookingRooms": in caso di prenotazione valida, vengono restituiti il **codice pratica**, il **prezzo total**, le **commissioni** e **se il prezzo è netto l'eventuale costo dell'assicurazione facoltativo**, altrimenti viene comunicato un messaggio di errore.

Sintassi:
soap bookingRooms(string username, string password, date data_inizio, date data_fine, string key_hotel, Rooms rooms, boolean psplus, string keyTransfertA, string keyTransfertR)

Parametri:
- username/password: username e password assegnati
- data_inizio/fine: data di inizio/fine soggiorno richiesta; formato YYYY-MM-DD (2012-07-10)
- key_hotel: codice identificativo della struttura presso la quale si desidera prenotare; è un valore associato ad ogni struttura; ottenuto dalla funzione "checkRooms" (attributo key_hote)
- rooms: array di room; contenenti informazioni sulle singole stanze ed i dati anagrafici degli ospiti (Persons). Per il dettaglio si veda il paragrafo "2 Il WSDL e le relative classi". Sarà necessario istanziare e inviare al ws tanti classi Room quante sono le stanze per cui si effettua il booking (il numero massimo di stanze prenotabili è 4).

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
- keyTransfertA: facoltativo; indica l'eventuale codice del transfert dall'aeroporto alla struttura alberghiera; corrisponde al codice keyvendita restituito dalla funzione getTransfert
- keyTransfertR: facoltativo; indica l'eventuale codice del transfert dalla struttura alberghiera all'aeroporto; corrisponde al codice keyvendita restituito dalla funzione getTransfert.

Esempio:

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

	client = new SoapClient("http://195.96.200.202/webservice/Ws/service");
	res = client.bookingRooms("00100", "XXXXXX", "2013-12-11", "2013-12-25", "MAI78706", rooms, true, "1130703ASSHHSSMMTA03000000001000000000", "1130715ASSHHSSMMTB01000000001000000000");

Risposta (esito positivo) JSON:

{
	"status": "OK",
	"cod_pratica": "1326925",
	"prezzo": "544,50",
	"prezzoPsPlus": "123,50",
	"commissioni": "17.30",
	"netto": 1
}

Risposta (esito positivo) XML:

	<status>OK</status>
	<cod_pratica>1326925</cod_pratica>
	<prezzo>544,50</prezzo>
	<prezzoPsPlus>123,50</prezzoPsPlus>
	<commissioni>17.30</commissioni>
	<netto>1</netto>

Descrizione campi:
- **status**: indica l'esito della registrazione della pratica
- **cod_pratica**: riferimento alla pratica appena registrata
- **prezzo**: totale pagato dall'acquirente (comprende l'eventuale Prenota Sicuro Plus incluso e l'eventuale costo dei transferts)
- **prezzopsPlus**: importo del Prenota Sicuro Plus (se scelto)
- **commissioni**: indica l'importo delle commissioni legate all'agenzia richiedente
- **netto**: indica se il prezzo totale è netto o meno

**N.B.:**: il prezzo potrebbe differire da quello restituito da checkRooms nel momento in cui siano presenti degli sconti (come in questo caso). Nell'esempio il valore di prezzo è pari a 544,50 €, mentre se sommiamo i totali delle due stanze ottenute da "checkRooms" abbiamo 553,10 €. La differenza è da imputarsi ad uno sconto di circa 9,00€ (sconto under 30). Stesso discorso dicasi per le commissioni: non saranno più 17,75€ (sommando i due campi di checkRooms commissione_imp) ma sarà 17,30€: questo valore si ottiene sottraendo a 17,75€ il 5% (la percentuale delle commissioni) allo sconto applicato (in questo caso 9,00€).

Risposta (esito negativo) JSON:

{
"error": "Impossibile generare un riepilogo di prenotazione: Non prevista o non disponibile la sistemazione"
}

Risposta (esito negativo) XML:

	<error>
		Impossibile generare un riepilogo di prenotazione: Non prevista o non disponibile la sistemazione
	</error>

Nella definizione delle stanze viene utilizzato il parametro **codice_hid**, che indica il codice associato alla camera da riservare. nell'esempio ci sono una doppia **DB** e una traipla **C3**. Questi parametri sono restituiti dalla chiamata checkRooms.