Post RendicontazioneHome

Analizziamo in dettaglio un aspetto delle tabelle:
 * core_bank_file
 * batch_daily
 * batch_incoming


Le colonne di interesse di *core_bank_file* sono:

|id |userinsert|date_yyyymmdd|importo_totale|json|nome_file|tipo_flusso|num_movimenti|status|
|---|---------:|------------:|-------------:|---:|------------:|------:|------------:|-----:|
| 1 | batch | 20161214 | 852.00 |                |.xml or .txt |bank-in|7|1|



batch_daili è creata dal file di batch txt nel file BatchRendicontazioni.java
batch_incoming è creata dal file batch xml nel file BatchBonificiInput.java

