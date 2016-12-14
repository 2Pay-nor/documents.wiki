###Batch Flow


I 7 tipi di batch esistenti, vengono eseguiti in maniera casuale dallo scheduler.
Se non sono presenti batch da eseguire o batch in panding, non vengono eseguiti i metodi
 _void eseguiBatch(int idBatchDetail)_ 
 chiamati tramite _isSomethingToDo()_.

###Batch
 * [BatchGetFile.java](#batchgetfile)
 * [BatchBonificiInput.java](#batchbonificiinput)
 * [BatchBonificoOutput.java](#batchbonificooutput)
 * [BatchManageTicket.java](#batchmanageticket)
 * [BatchPostRendicontazioni.java](#batchpostrendicontazioni)
 * [BatchRendicontazioni.java](#batchrendicontazioni)
 * [BatchSDDFile.java](#batchsddfile)

-------------

<a name="paystartup">**PayStartUp**

La classe PayStartUp lancia all'avvio del server il metodo **loadScheduler** che crea un oggetto _TimerService2Pay_ per ogni tipo di batch presente nella tabella [core_batch](#core_batch) il quale verrà eseguito ogni 30 secondi tramite il metodo _timeout_.

<a name="timerservice2pay">**TimerService2Pay**

La classe TimerService2Pay nel metodo _timeout_ eseguito ogni 30 secondi, tramite _timer.getInfo()_ ottiene le informazioni del batch da eseguire. Se le condizioni consentono l'esecuzioni del batch viene chiamato il metodo _batch.isSomethingToDo()_.

--------

**Batch**

Attualmente i tipi di batch sono 7, tutti implementano l'interfaccia _IGestoreBatch_ con le seguenti procedure:
 * isSomethingToDo
 * eseguiBatch
 * endBatch
 * getBatch
 * startBatch

la funzione **isSomethingToDo** del corrispondente batch viene eseguita ogni 30 secondi.

------------

####<a name="batchgetfile">BatchGetFile


Nella tabella [core_batch](#core_batch) il batch è segnato come B1 nella classe _BatchGetFile_.

E' il primo ad essere eseguito se sono presenti dei file xml o txt nel percorso di banca/input.

La procedura di esecuzione del batch prevede:

1. Il percorso di riferimento è memorizzato nella tabella [core_config](#core_config) nel campo "_pay: pathParam: path_banca_input_": "/data/archive/dev/banca/input/".
2. Se vengono trovati dei file all'interno del percorso di riferimento viene eseguita la funzione **eseguiBatch**.
3. Ricava la data corrente e confrontarla con quella presente nella tabella [batch_day](#batch_day).
4. Analizzo i file presenti txt o xml:
  * TXT: 
    - Il tipo di flusso viene settato a TIPO_FLUSSO_DAILY_IN per proseguire con l'analisi del txt. Nel percorso /data/archive/dev/extract/2016/02/bonifici_in/ANNO/MESE viene creato il file txt associato al batch. Setto in _coree_banck_file_ nella colonna _namefile_ il nuovo file creato, compreso di percorso. Cancello il file txt presente in _/data/archive/dev/banca/input/_ e setto il tipo di flusso in TIPO_FLUSSO_RENDICONTAZIONE_CONTO_MONETA poter proseguire col batch successivo.
  * XML: 
    - Passando la validazione che ci accerta di avere un corretto file xml il tipo di flusso viene settato in TIPO_FLUSSO_BANK_IN per proseguire con l'analisi del file xml. Nel percorso /data/archive/dev/extract/2016/02/bonifici_in/ANNO/MESE viene creato il file xml associato al batch. Setto in _coree_banck_file_ nella colonna _namefile_ il nuovo file creato, compreso di percorso. Cancello il file xml presente in _/data/archive/dev/banca/input/_.
5. Lo stato in _core_banck_file_status_ per entrambi i file txt e xml risulta STATO_FILE_CARICATO = 1.
6. Cancello la riga in _batch_day_ e aggiorno _core_batch_detail_.
7. Alla fine del processo viene eseguita la procedura _endBatch_.
8. Nella tabella _core_bank_file_ la colonna _status_ viene settata a STATO_FILE_CARICATO = 1

------------
####<a name="batchbonificiinput">BatchBonificiInput

Nella tabella [core_batch](#core_batch) segnato come B2 nella classe _BatchBonificiInput_

Viene eseguito se il B1 è terminato.
La procedura di esecuzione del batch prevede l'analisi del file xml se lo stato presente in _core_banck_file_ è STATO_FILE_CARICATO = 1.

1. Estraggo i dati dal file xml caricato.
2. Setto lo stato in _core_banck_file_ pari a STATO_FILE_IN_LAVORAZIONE= 2.

------------
####<a name="batchbonificooutput">BatchBonificoOutput
Nella tabella [core_batch](#core_batch) segnato come B3 nella classe _BatchBonificoOutput_



------------
####<a name="batchmanageticket">BatchManageTicket
Nella tabella [core_batch](#core_batch) segnato come B7 nella classe _BatchManageTicket_

Eseguito se il B6 è terminato.

1. Ottengo la lista dei ticket con TICKET_TYPE_BATCH = "batch" dalla tabella _[batch_ticket](https://github.com/normanargiolas/batch/wiki/batch_ticket)_
2. Eseguo le transazioni
3. Termino settando lo status SUCCESS_STATE = 1 della tabella _[batch_ticket](https://github.com/normanargiolas/batch/wiki/batch_ticket)_

------------

####<a name="batchpostrendicontazioni">BatchPostRendicontazioni
Nella tabella [core_batch](#core_batch) segnato come B6 nella classe _BatchPostRendicontazioni_

Eseguito solo se il B2 e B5 sono terminati.

1. Si recuperano dalla tabella _core_bank_file_ le rendicontazioni con STATO_FILE_DA_VERIFICARE = 5. 
2. La data di riferimento è quella presente nella tabella _batch_day_. 
3. Cerco nella tabella _core_bank_file_ le transazioni con il valore della colonna "date_yyyymmdd" uguale alla data di riferimento. 
4. Continuo l'analisi per le varie causali settando lo stato di avanzamento nella tabella _batch_incoming_ ed inserisco i ticket nella tabella _[batch_ticket](https://github.com/normanargiolas/batch/wiki/batch_ticket)_ con TICKET_STATUS_INIT = 0. 
5. Termino lasciando la tabella _batch_incoming_ con lo status pari a SUCCESS_STATE = 1 oppure ERROR_STATE = 2.


------------

####<a name="batchrendicontazioni">BatchRendicontazioni
Nella tabella [core_batch](#core_batch) segnato come B5 nella classe _BatchRendicontazioni_

Viene eseguito se il B1 è terminato.
La procedura di esecuzione del batch prevede l'analisi del file txt se lo stato presente in _core_banck_file_ è STATO_FILE_CARICATO = 1 e contemporaneamente TIPO_FLUSSO_RENDICONTAZIONE_CONTO_MONETA = "rend-conto-moneta".

1. Estraggo i dati dal file txt caricato.
2. Setto lo stato in _core_banck_file_ pari a STATO_FILE_IN_LAVORAZIONE= 2.


------------

####<a name="batchsddfile">BatchSDDFile
Nella tabella [core_batch](#core_batch) segnato come B4

------------