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
INIT_CM = _Conto Moneta Iniziale_   
EXP_CM = _Conto Moneta Atteso_  
INIT_CMS = _Conto Moneta Sospesi Iniziale_  
EXP_CMS = _Conto Moneta Sospesi Atteso_  
INIT_CMT = _Conto Moneta Transito Iniziale_  
EXP_CMT = _Conto Moneta Transito Atteso_   

**EXP_COT = INIT_COT + causale_68 - causale_16**  
**EXP_CM = INIT_CM - causale_68 + causale_16 - causale_Z7 - causale_48 + causale_26**  
**EXP_CMS = INIT_CMS + causale_Z7**  
**EXP_CMT = INIT_CMT - causale_26**  

Gli importi delle causali_48 vengono accreditati nei relativi account degli utenti 2Pay.
