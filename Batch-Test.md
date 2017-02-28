Caricati correttamente i file di batch con estensione
**txt**
ed
**xml**,   
inizia la procedura di batch.

* Dal file _txt_ ricaviamo le causali per le varie transazioni:   
causale_68 = _somma degli importi relativi alle causali 68_   
causale_16 = _somma degli importi relativi alle causali 16_   
causale_26 = _somma degli importi relativi alle causali 26_   
causale_Z7 = _somma degli importi relativi alle causali Z7_  
causale_48 = _somma degli importi relativi alle causali 48_  

* Le verifiche che vengono effettuate nel test sono:   
INIT_COT = _Conto Ordinario Transito Iniziale_  
EXP_COT = _Conto Ordinario Transito Atteso_    
**EXP_COT = INIT_COT + causale_68 - causale_16**  

INIT_COT = _Conto Ordinario Transito Iniziale_  
EXP_COT = _Conto Ordinario Transito Atteso_    
**EXP_COT = INIT_COT + causale_68 - causale_16** 

INIT_COT = _Conto Ordinario Transito Iniziale_  
EXP_COT = _Conto Ordinario Transito Atteso_    
**EXP_COT = INIT_COT + causale_68 - causale_16** 

INIT_COT = _Conto Ordinario Transito Iniziale_  
EXP_COT = _Conto Ordinario Transito Atteso_    
**EXP_COT = INIT_COT + causale_68 - causale_16** 