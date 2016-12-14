**L'infrastruttura iniziale dei vecchi test risulta:**   
 
* setup_all_user  
_Cancella e registra tutti gli utenti_
* disable_account  
_Registrazione e blocco account_  
* update_merchant_profile  
_Aggiorna le utenze in named merchant_   
* update_user   
_Aggiorna le utenze in named user_
* payments  
_Esegue pagamenti tra utenti_
* payments_simple  
_Esegue pagamenti tra utenti_
* account_level_activities
_controllo dello stato di un account da done_ a _blocked_
* balance
_esegue vari pagamenti con il controllo del balance iniziale e finale_
* override_withdrawal  
_Esegue un withdraw con la verifica dei fee_
* notification_infrastructure  
_Inizio insfrasttruttura per le notifiche_ 
* balance_payments   
_Verifica dei limiti durante i pagamenti_
* promotional_badge  
_Controlli sul badge_ 
* promotional_code  
_Controlli sul promotianoal code_
* promotional_code_reassigns  
_Riassegnazione promotiaonal code_ 
* promotional_feature_topup  
_Topup_
* promotional_feature_topup_with_override  
_Topup con overrdie_  
* promotional_friend2friend   
_Promoter Friend2Friend_  
* promotional_promoter_reward   
_Promoter Reward_  
* login_retry  
_loggin con password errata_  
* password_administration   
_Verifica procedura di cambio password_   
* check_app_version   
_Verifica app osoleta tramite msg di errore_   
* online_pay   
_Verifica dei balance tramite acquisto online_    
* online_pay_ext   
_Verifica dei balance tramite acquisto online per un fix_   
* pending_payment   
_Esegue un pagamento verso un utente non registrato e successivamente con stato close_   
* profile    
_Esegue l'update del profilo account_   
* cashback_payee_registration   
_Registrazione utenti con cashback_   
* cashback_override_fee    
_Esegue l'override dei fee applicabili durante le transazioni_   
* fee_override_profile   
_Registrazione con le fee diverse dal config di default_   
* balance_limit_override   
_Effetua l'upgrade dei limiti per le restrizioni dei pagamenti ricevuti ed effettuati_   
* fee_payments   
_pagamento con utenti che hanno eseguito l'override delle fee_   
* withdrawal_override_profile   
_Override delle fee per i withdraw_   
* social_sharing_on_payment   
_Esegue pagamenti con gli utenti che hanno abilitato il social e controlla il balance_   