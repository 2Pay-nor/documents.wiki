### Documentazione in riferimento al BATCH


####<i class="icon-file"></i>[Tabelle del database](#tabelle-del-database):
 * **[core_batch](#core_batch)**
 * **[core_config](#core_config)**
 * **[core_banck_file](#core_banck_file)**
 * **[core_batchdetail](#core_batchdetail)**
 * **[core_transaction](#core_transaction)**
 * **[core_acc_ledger](#core_acc_ledger)**
 * **[core_acc_balance](#core_acc_balance)**
 * **[batch_day](#batch_day)**
 * **[batch_incoming](#batch_incoming)**
 * **[batch_daily](#batch_daily)**
 * **[batch_ticket](#batch_ticket)**
 * **batch_transaction**
 * **batch_ledger**
 * **[ref_batch_status](#ref_batch_status)**


Tabelle del database

-----------------------


#### <a name="core_batch"></i> core_batch:


|id |abilitato|batchname|descrizione|isrunning|schedulazione|
|---|--------:|--------:|----------:|--------:|------------:|
| 1 | TRUE| B1| Get File   	| FALSE    |0/30 |
| 2 | TRUE| B2| Bonifici Input  | FALSE    |0/30 |
| 3 | TRUE| B3| Bonifici Output | FALSE    |0/30 |
| 4 | TRUE| B4| SDD File   	| FALSE    |0/30 |
| 5 | TRUE| B5| Daily File   	| FALSE    |0/30 |
| 6 | TRUE| B6| Post Rendicont. | FALSE    |0/30 |
| 7 | TRUE| B7| Manage Ticket   | FALSE    |0/30 |

contiene i tempi di schedulazione per i chron del sistema: attualmente impostati in 30 secondi. 

----------


#### <a name="core_config"></i> core_config:


|chiave |descrizione |value |
|:------|:---------- |:---- |
|2PAY_PARAM| parametri2pay| value ([json value](#jsonvalue))| 


<a name="jsonvalue">**jsonvalue**

{
...

	"pay": {
		"pathParam": {
			"path_banca_sdd": "/data/archive/dev/extract/",
		    "path_banca_bonifici_output": "/data/archive/dev/extract/",
	        "path_banca_bonifici_input": "/data/archive/dev/extract/",
		    "path_banca_daily_input": "/data/archive/dev/extract/",
		    "path_banca_input": "/data/archive/dev/banca/input/"
		}
	}
...
}

nella chiava 2PAY_PARAM è presente un json con i parametri di configurazione tra cui i percorsi in cui il chron controlla la presenza dei file per effettuare il batch (sopra è riportata la parte di nostro interesse). 

----------


#### <a name="batch_day"></i> batch_day:


|id |day |
|:--|:-- |
| 1 | yyyyMMdd| 


L'ID della tabella deve sempre essere settato ad uno. La colonna **day** deve contenere la data corrente nel formato indicato. Questa tabella viene utilizzata quando il chron trova i file presenti nel percorso specificato. Viene effettuato un controllo con la data corrente e la data presente nella colonna **day** che deve coincidere.
Nel caso in questione quando nel percorso indicato da **path_banca_input** sono presenti i due file con estensione .xml e .txt viene effettuato un controllo della data corrente e la data presente nella tabella batch_day. I file dovrebbero essere nominati come:
    
    current_date + name.txt
    current_date + name.xml

----------


#### <a name="core_bank_file"></i> core_bank_file:


|id |userinsert |namefile |tipo_flusso |status |
|:--|:--------- |:------- |:---------- |:----- |

vengono riportate solo le colonne di interesse.

Contiene le informazioni sul tipo, nome del file e lo status corrente del batch.

----------


#### <a name="ref_batch_status"></i> ref_batch_status:


|id |status|description|is_error|sequence|created_on|
|:--|:---- |:--------- |:------ |:------ |:-------- |
|1  |LOADED	   |Batch files loaded|FALSE|1|2015-07-27 14:04:28.469356|
|2  |PARSING   |Parsing and processing batch files|FALSE|1|2015-07-27 14:04:28.469356|
|3  |DONE      |Final Processing|FALSE|1|2015-07-27 14:04:28.469356|
|5  |VERIFY    |Pending Verification|FALSE|1|2015-07-27 14:04:28.469356|
|7  |TRANSFER  |Transfer from batch table to core tables|FALSE|1|2015-07-27 14:04:28.469356|
|100|ERRPREBAL|Failed pre-batch balance check|FALSE|1|2015-07-27 14:04:28.469356|
|101|ERRPOSBAL |Failed post-batch balance check|FALSE|1|2015-07-27 14:04:28.469356|


Contiene le informazioni sul tipo di status che il batch può assumere.

----------


#### <a name="batch_incoming"></i> batch_incoming:


|id |iban|importomovimento|json|
|:--|:---|:-------------- |:-- |

vengono riportate solo le colonne di interesse.

Contiene le informazioni del withdraw (bonifico) come l'importo, l'iban e un json contenente informazioni generali riferite al bonifico.

----------


#### <a name="core_batchdetail"></i> core_batchdetail:


|id|currentdescription|datafine|datainizio|dataultimoaggiornamento|idbatch|
|:--|:--|:--|:--|:--|:--|


Contiene dettagli riferiti al batch (da approfondire meglio).

----------


#### <a name="core_acc_balance"></i> core_acc_balance:


> **Note:** L'account con idaccount=7 deve avere lo stesso saldo riportato nel file batch txt nella riga 2 colonna 92 alla 99.

----------


#### <a name="batch_ticket"></i> batch_ticket:


|id |stamp|timeinsert|timeupdate|userinsert|userupdate|[error_code](#error_code)|json|[status](#status)|ticket_id|[type](#type)|account_info|
|---|----:|---------:|---------:|---------:|---------:|----------|----|------|---------|----|------------|

<a name="type">**type**
* TICKET_TYPE_BATCH="batch"
* TICKET_TYPE_VERIFICA="verify"

<a name="status">**status**
* INITIAL_STATE= 0
* SUCCESS_STATE = 1
* ERROR_STATE = 2 (presente in IGestoreBatch.java ma mai utilizzata)    
oppure     
* TICKET_STATUS_INIT=0

Andrebbe corretto per coerenza nel codice java.

<a name="error_code">**error_code**
* TICKET_ERROR_CODE_SUSPENSE_UNRECOGNIZED_CLIENT="001"
* TICKET_ERROR_CODE_INCOMING_UNRECOGNIZED_ENTRY="002"
* TICKET_ERROR_CODE_INCOMING_MISSING_CREDIT="003"
* TICKET_ERROR_CODE_SUSPENSE_UNRECOGNIZED_INCOMING="004"
* TICKET_ERROR_CODE_SUSPENSE_FAILED_WITHDRAWAL="005"
* TICKET_ERROR_CODE_ACCOUNT_BLOCKED_ON_INCOMING="006"
* TICKET_ERROR_CODE_SUSPENSE_EXCEDED_ACCOUNT_LIMIT_ON_INCOMING="007"
* TICKET_ERROR_CODE_UNABLE_APPLY_SDD="008"
* TICKET_ERROR_CODE_SDD_INCOMPLETE="009"