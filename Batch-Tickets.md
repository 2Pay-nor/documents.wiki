#### [Creazione dei batch_ticket](#creazione_batch_ticket)
#### [Creazione dei JIRA ticket](#creazione_jira_ticket)

----------------------------


#### <a name="creazione_batch_ticket"></i> Creazione dei batch_ticket:

Sono presenti due chiamate che inseriscono un [batch_ticket](https://github.com/normanargiolas/batch/wiki/Tabelle-BATCH#batch_ticket) con lo status iniziale status = 0. Questi batch_ticket andranno analizzati successivamente per la creazione di un JIRA ticket.

* [updateAccountInsertAccountAndParty](#updateAccountInsertAccountAndParty)
* [insertTicket](#insertTicket)

Le uniche chiamate che settano il lo status del batch_ticket a status = 1 sono in _eseguiBatch_ del file BatchManageTicket.java nelle righe 70 e 87.
  
------------------------------

#### <a name="updateAccountInsertAccountAndParty"></i> updateAccountInsertAccountAndParty:

La prima chiamata avviene quando un account effetua l'update per passare da anonimo a nominativo. In fase di aggiornamento con la PUT: _/1/registration/userid_ presente nel file RestServerRegistration.java troviamo nella riga 730 l'unica chiamata _updateAccountInsertAccountAndParty_. Nella riga 2813 del file Api2Pay.java viene inserito il nuovo batch_ticket con le caratteristiche:
* type = TICKET_TYPE_VERIFICA
* status = TICKET_STATUS_INIT
  
#### <a name="insertTicket"></i> insertTicket:

La seconda chiamata che inserisce il batch_ticket con lo status=0 è presente sul file BatchPostRendicontazioni.java nella funzione insertTicket.      
Il nuovo batch_ticket con le caratteristiche:
* type = TICKET_TYPE_BATCH
* status = TICKET_STATUS_INIT   
Le chiamate _insertTicket_ inseriscono in batch_ticket anche i rispettivi errori se presenti.   

-------------------------


#### <a name="creazione_jira_ticket"></i> Creazione dei JIRA ticket:

I JIRA tickets vengono creati con la chiamata alla funzione **createIssue** presente nel file JiraManager.java linea 80. Questa funzione viene chiamata in:
* [JiraManager.createIssue](#linea_85) (linea 85 file BatchManageTicket.java)
* [JiraManager.createIssue](#linea_184) (linea 184 file BatchManageTicket.java)
* [JiraManager.createIssue](#linea_494) (linea 494 file BatchPostRendicontazioni.java)

JiraManager.createIssue crea il ticket Jira e restituisce _newKey = issueObj.getString("key")_ che andrà memorizzato nella tabella [batch_ticket](https://github.com/normanargiolas/batch/wiki/Tabelle-BATCH#batch_ticket) nella colonna _ticket_id_.   
In ambiente UTEST JiraManager.createIssue restituisce sempre ""  
Attualmente non vi è nessuna gestione del valore restituito in caso di errore. Semplicemente si restituisce "" e non si tiene nessuna trccia del ticket associato.  
Inizialmente vengono create le righe in batch_ticket non aventi batch_ticket.ticket_id con batch_ticket.status settato a INITIAL_STATE= 0.  
Con la query:
**select * from batch_ticket where status=0 AND ticket_id is null order by id desc;** 
presente nel file BatchTicket.java linea 22, vengono analizzati i ticket per associare un ticket_id tramite JiraManager.createIssue.  
I batch_ticket vengono analizzati in base allo status e successivamente per type che può essere _"batch"_ oppure _"verify"_

-------------

 
<a name="linea_85">**JiraManager.createIssue** (linea 85 file BatchManageTicket.java)

* batch_ticket.status = INITIAL_STATE
* batch_ticket.type = "batch"

I batch_ticket aventi status=0 e type="batch" vengono analizzati per avere un ticket_id proveniente da un JIRA ticket associato.   
La creazione del JIRA ticket avviene con la chiamata _JiraManager.createIssue_ presente nella linea 85 del file BatchManageTicket.java.
Viene aggiornato il batch_ticket corrispondente con batch_ticket.status=SUCCESS_STATE

-------------

<a name="linea_184">**JiraManager.createIssue** (linea 184 file BatchManageTicket.java)

* batch_ticket.status = INITIAL_STATE
* batch_ticket.type = "verify"

I batch_ticket aventi status=0 e type="verify" vengono analizzati per avere un ticket_id proveniente da un JIRA ticket associato.  
La creazione del JIRA ticket avviene con la chiamata _insertJira_ presente nella linea 67 del file BatchManageTicket.java.  
Nella funzione _insertJira_ nella riga 184 troviamo la chiamata _JiraManager.createIssue_ che restituisce l'id del JIRA ticket creato.
Viene aggiornato il batch_ticket corrispondente con batch_ticket.status=SUCCESS_STATE

-------------

<a name="linea_85">**JiraManager.createIssue** (linea 494 file BatchPostRendicontazioni.java)

In eseguiBatch del file BatchPostRendicontazioni.java viene creato il JIRA ticket con ISSUE_TYPE_SDD.