Post RendicontazioneHome

Analizziamo in dettaglio la post rendicontazione che coinvolge le tabelle:
 * core_bank_file
 * batch_daily
 * batch_incoming


Durante la procedura di un batch vengono create due righe nella tabella *core_bank_file* in cui le colonne di interesse risultano:

|id |userinsert|date_yyyymmdd|importo_totale|json|nome_file|tipo_flusso|num_movimenti|status|
|---|---------:|------------:|-------------:|---:|------------:|------:|------------:|-----:|
| 1 | batch | 20161214 | 852.00 |                |file.txt |rend-conto-moneta|7|1|
| 2 | batch | 20161214 | 852.00 |                |file.xml |bank-in|7|1|

>
*id*: id univoco della tabella   
*userinsert*: ccard batch, batch, withdraw, ...   
*date_yyyymmdd*: data nel formato yyyymmdd ricavata tramite il bankFile dai file di batch xml e txt   
*importo_totale*: l'importo totale dei movimenti ricavato dai file di batch   
*json*: campo testo contenente un json in cui sono memorizzate varie informazioni relative ai movimenti da effettuare   
*nome_file*: percorso e nome del file di batch parsato   
*tipo_flusso*: tipo del movimento   
*num_movimenti*: numero dei movimenti da effettuare   
*status*: status attuale del batch in questione   


**batch_daily** è creata dalla lista movimenti presenti nel file di batch txt nel file BatchRendicontazioni.java   

|id |causale|description|iban|importomovimento|json|status|idbankfile|
|---|------:|----------:|---:|---------------:|---:|-----:|---------:|
| 1 | 48 |Ordinante:...|IT64S03599018002P0009999124|20.00|json|1|1|
| 2 | 48 |Ordinante:...|IT64S03599018002P0009999124|30.00|json|1|1|

>
*id*: id univoco della tabella  
*causale*: tipologia del movimento   
*description*: descrizione estratta dla file txt  
*iban*: iban dell'utenza coinvolta nel movimento  
*importomovimento*: importo del movimento  
*json*: campo testo contenente un json con le relative inormazioni  
*status*: stato di avanzamento del moviemnto  
*idbankfile*: id di un elemento della tabella core_bank_file in cui nella colonna *nome_file* è lincato il file txt relativo al batch  


**batch_incoming** è creata dalla lista dei movimenti presenti nel file batch xml nel file BatchBonificiInput.java   

|id |userinsert|iban|importomovimento|json|status|idaccount|idbankfile|idbatchdaily|idbatchticket|
|---|---------:|---:|---------------:|---:|-----:|--------:|---------:|-----------:|------------:|
| 1 |batchBonificiInput|IT64S03599018002P0009999124|852.00|json|1|58|2|1||
| 2 |batchBonificiInput|IT64S03599018002P0009999124|852.00|json|1|58|2|2||

>
*id*: id univoco della tabella  
*userinsert*: nome del file che ha creato la riga batch_incoming, in questo caso il file batchBonificiInput.java   
*iban*: iban dell'utenza coinvolta nel movimento  
*importomovimento*: importo del movimento 
*json*: campo testo contenente un json con le relative inormazioni   
*status*: stato di avanzamento del moviemnto  
*idaccount*: id dell'utenza associata al moviemento  
*idbankfile*: id riferito alla tabella core_bank_file in cui nella colonna *nome_file* è lincato il file xml relativo al batch  
*idbatchdaily*: id riferito alla tabella batch_daily corrispondente  
*idbatchticket*: id della tabella batch_ticket se presenti errori segnalati tramite ticket 


Nel file BatchPostRendicontazioni.java tra le righe 147-175 tramite due for annidati cicliamo il contenuto delle tabelle *batch_daily* con *batch_incoming* per trovare le corrispondenze tra i file txt ed xml per i movimenti da effettuare in riferimento alla CAUSALE_48. Le corrispondenze trovate vengono memorizzate nella variabile listaBatchDailyIdAccoppiati:   
```List<Long> listaBatchDailyIdAccoppiati = new ArrayList<Long>();```   
Se vengono trovate discrepanze tra le righe presenti in batch_daily ma non in batch_incoming tra le righe 276-295, viene inserita la transazione mancante in accountSuspense.

