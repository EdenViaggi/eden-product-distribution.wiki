**Descrizione:**

La funzione restituisce l'elenco dei transfert data una struttura alberghiera, un eroporto, una data di inizio e una data di fine soggiorno.

**Esempio Request:**

**REST** 
```json
{
	"username": "00100",
	"password": "XXXXXX",
	"key_hotel": "71838",
	"data_inizio": "2013-09-21",
	"data_fine": "2013-09-26",
	"apt": "OLB"
}
```

**SOAP**

	<getTransfertRQ>
		<username>00100</username>
		<password>XXXXXX</password>
		<key_hotel>71838</key_hotel>
		<data_inizio>2013-12-11</data_inizio>
		<data_fine>2013-12-25</data_fine>
		<apt>OLDB</apt>
	</getTransfertRQ> 

**Input:**
- **adv:** codice agenzia
- **as400pwd:** password
- **agentid:** codice banconista; facoltativo
- **agentname:** nome banconista
- **key_hotel**: indica l'id della struttura presso la quale il cliente vuole soggiornare; **obbligatorio**
- **data_inizio**: formato YYYY-MM-DD (2012-07-10)
- **data_fine**: formato YYYY-MM-DD (2012-07-10)
- **apt**: codice IATA dell'aeroporto di arrivo; **obbligatorio**
- **lang**


**Esempio Response:**

**REST (esito positivo)**
```json

```

**SOAP (esito positivo)**
```xml

```

**Output:**
- **descrizione**: descrizione della tipologia di transfert proposto
- **persone**: identifica il numero di persone del transfert. **attenzione**: non indica il n° di persone che stiamo chiedendo nella prenotazione, ma il n° di persone per cui il transfert è stato concepito. Alcuni servizi sono per più persone, a prescindere poi da quelle effettive che lo utilizzeranno. Esempio: servizio di transfert [macchina da 4 persone] avrà sempre lo stesso costo, a prescindere che ad usufruirne saranno 1,2,3 o 4 persone.
- **importoAd**: indica l'importo del transfert
- **importoTipo**: può avere come valore, P (a persona) oppure T (totale)
- **importoCh**: importo per i bambini (da 2 a 11 anni), se non presente significa che non è previsto
- **etaChild**: indica l'età dalla quale un bambino è da considerarsi adulto; esempio: 12 significa che a partire dal dodicesimo anno di età (compreso) è da considerarsi come adulto.
- **importoIn**: indica l'importo per neonato (da 0 a 1 anno), se non presente significa che non è previsto
- **etaInfant**: indica l'età dalla quale un neonato è da considerarsi bambino, Esempio: 2 significa che a partire dal secondo anno di età (compreso) è da considerasi come bambino.
- **keyvendita**: indica il transfert che andrà indicato nei campi "keyTransfertA" e "keyTransfertR" della chiamata "getQuoteSSO" a seconda che si tratti di un transfert di andata (keyTransfertA: aeroporto -> hotel) o di ritorno keyTransfertR: hotel -> aeroporto)
- ** dataTransfert**: indica la data dell'effettuazione del transfert
- **pickupDa**: identifica il punto di pickup (partenza) del transfert; A (Aeroporto), H (Hotel)
- **sevizioDa**: indica il punto di partenza del transfert (es: Nome Hotel)
- ** pickupA**: identifica il punto di pickup (arrivo) del transfert; A (Aeroporto), H (Hotel)
- **servizioA**: indica il punto di arrivo del transfert (Es: Nome Hotel).