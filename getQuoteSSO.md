**Descrizione:**

Serve ad effettuare la richiesta di un preventivo; i valori restituiti sono quelli correlati alla pratica in caso di successiva prenotazione (**codice pratica, prezzo totale, commissioni, prezzo netto e assicurazione), altrimenti viene comunicato un messaggio di errore.

Con la versione 1.3 sono stati aggiunti due parametri facoltativi relativi ai codici dei transfert dall'aeroporto alla struttura alberghiera e viceversa (**keyTransfertA e keyTransfertR**, valori ottenibili tramite la funzione *getTransfertSSO (keyvendita)*).

**Esempio Request:** 

**REST** 
```json

```

**SOAP**
```xml

```

**Input:**
- **auth:**
	- **adv_code:** autenticazione SSO ottenuta sul portale PAE
	- **as400pwd:** autenticazione SSO ottenuta sul portale PAE
- **core:**
	- **agentid:** codice banconista, ottenuto mediante SSO; facoltativo; nel caso non venga inserito, deve comparire comunque l'elemnto, ma con un valore vuoto (stringa vuota "")
	- **agentname:** nome banconista, ottenuto mediante SSO; facoltativo; nel caso non venga inserito, deve comparire comunque l'elemnto, ma con un valore vuoto (stringa vuota "")
	- **data_inizio/fine:** data di inizio/fine soggiorno richiesta; formato YYYY-MM-DD (2012-07-10)
	- **key_hotel:** codice identificativo della struttura presso la quale si desidera prenotare; è un valore associato ad ogni struttura; ottenuto dalla funzione "checkRooms" (attributo key_hote)
	- **rooms:** array di room; contenenti informazioni sulle singole stanze ed i dati anagrafici degli ospiti (Persons).
		- **codice_hid**: codice della stanza (ricevuto dalla "checkRooms")
		- **codice_trattamento**: codice del trattamento (ricevuto dalla "checkRooms")
		- **persons**: contiene i dettagli anagrafici degli ospiti e sarà necessario creare una classe Persons per ogni stanza, ognuna di queste conterrà tante classi Person quanti sono gli ospiti per cui viene effettuato il booking. Nell'esempio che segue si richiedono due stanze rispettivamente con due e una persona:
			- **title**: identifica il titolo dell'ospite e deve essere uno dei seguenti valori: MR, MS, Sig.ra, Sig. Può essere vuoto se l'ospite in questione è un bambino (meno di 12 anni), altrimenti è sempre obbligatorio
			- **name**: nome dell'ospite; obbligatorio
			- **surname**: il cognome dell'ospite; obbligatorio
			- **born**: data di nascita dell'ospite nel formato YYYY-MM-DD; obbligatorio;
			- **phone**: numero di telefono dell'ospite; può essere vuoto, ma deve essere sempre dichiarato;
			- **cf**: codice fiscale dell'ospite; può essere vuoto, ma deve essere sempre dichiarato
	- **psplus**: facoltativo; se non settato il sistema imposta il suo valore a true; serve per considerare o meno l'importo per l'assicurazione facoltativa (Prenota Sicuro Plus)
	- **keyTransfertA**: facoltativo; indica l'eventuale codice del transfert dall'aeroporto alla struttura alberghiera; corrisponde al codice keyvendita restituito dalla funzione getTransfert
	- **keyTransfertR**: facoltativo; indica l'eventuale codice del transfert dalla struttura alberghiera all'aeroporto; corrisponde al codice keyvendita restituito dalla funzione getTransfert
	- **netto:** è riferito al prezzo e può assumere i valori 0 (importo totale, comprensivo di commissioni) oppure 1 (importo netto, senza commissioni) (se non presente si intende uguale a 1)


**Esempio Response:**

**REST**
```json

```

**SOAP**
```xml

```

**Output:**
- **status:** esito della richiesta
- **idSessione e numPreventivo:** valori necessari per concludere l'acquisto di un preventivo mediante la funzione *buyQuoteSSO*
- **totale_preventivo** importo totale
- **righe_preventivo:** array di oggetti *riga_preventivo*:
	- **tipo:** definisce il contenuto
	- **quantita:**
	- **importo**
	- **segno:** il segno dell'importo  + oppure -; se vengono sommati gli importi contenuti nei vari oggetti *riga_preventivo*, rispettando il *segno*, si otterrà l'importo contenuto in **totale_preventivo**
	- **descrizione**
	- *con la versione 1.3 è stato aggiunto il blocco tipo **Transfer** contenente tutte le informazioni e i costi relativi al transfert. L'importo è da intendersi come totale, diversamente da quanto indicato nella funzione di ricerca transferts (getTransfert), dover l'importo è *a persona*.*
- **netto:** 0 oppure 1 ed è riferito al *prezzo*
- **commissioni:** indica il valore della cmmissione in euro