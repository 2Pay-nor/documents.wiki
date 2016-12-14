Paver Test

Struttura generale:
```
\testdep
   \src
      \config
      \constant
      \lib
      \res
      \task
      \tester
\venv
```

-----------------------


I test tramite paver vengono chiamati con il comando:
tester.NomeCartella.NomeFile.NomeTask
Es.
_tester.registration.registration.users_registration_


-----------------------


#### <a name="task_test"></i> task:

All'interno di task sono presenti le cartelle contenenti i file json che rappresentano i task.
Le cartelle presenti sono:

 * **[registration](#registration)**
 * **[account_state_level](#account_state_level)**
 * **[payment](#payment)**
 * **[internal_payment](#internal_payment)**
 * **[withdraw](#withdraw)**
 * **[socialmq](#socialmq)**
 * **[notificationmq](#notificationmq)**
 * **[promocode](#promocode)**
 * **[batchs](#batchs)**
 * **[balance_limit_override](#balance_limit_override)**


-------------------------


#### <a name="registration"></i> registration:
Contiene i seguenti task:

_tester.registration.registration.backoffice_user_login_
_tester.registration.registration.anon_user_registration_
_tester.registration.registration.named_user_registration_
_tester.registration.registration.anon_merchant_registration_
_tester.registration.registration.named_merchant_registration_
_tester.registration.registration.batch_users_registration_
_tester.registration.registration.named_merchant_social_registration_

Vengono effettuate varie registrazioni con tute le tipologie di utenze:
* anon user
* named user
* anon merchant
* named merchant


-----------------------


#### <a name="account_state_level"></i> account_state_level:
Contiene i seguenti task:

_tester.account_state_level.account_state.state_activities_

Il test è consistito nei seguenti step:

1. Verifica che lo stato per l'utente appena creato sia **done**
2. Set state to **close** in attesa dell'errore perchè il balance non è inferiore al limite per la chiusura
3. Azzero il balance tramite un pagamento
4. Set state to **blocked** and **done** da _backoffice_
5. Chiusura account con state **closed**


-------------------------


#### <a name="payment"></i> payment:
Contiene i seguenti task:
_tester.payment.payment.p2pPayment_
_tester.payment.payment.merchantPayment_
_tester.payment.payment.maximum_amount_week_
_tester.payment.payment.maximum_amount_single_transaction_
_tester.payment.payment.maximum_amount_year_recharges_

Vengono effettuati pagamenti _merchant-remote_ e _p2p-pay_ tra vari utenti con la verifica dei limiti.

* Verifica del limite settimanale
A paga 900 euro a B
A paga 100 euro a B --- Errore limite settimanale
A paga 99.9 euro a B
A paga 1 euro a B --- Errore limite settimanale

* Verifica delle ricariche ricevute durante l'anno solare
A paga 900 euro E
B paga 900 euro E
C paga 701 euro E --- Errore limite annuo
D paga 700 euro E

* Verifica singola transazione
A paga 1000 euro a B -> controllo nel pagante --> 'Rifiutato pagamento di 1000.0 Euro. Oltrepassato limite transazione (1000.0 Euro)'
A paga 1000 euro a B -> controllo nel beneficiario --> 'Rifiutato pagamento'


-------------------------


#### <a name="internal_payment"></i> internal_payment:
Contiene i seguenti task:
_tester.internal_payment.internal_payment.internal_account_payment_

Esegue un pagamento di 10000 euro con beneficiario e pagante account interni per verificare che i limiti non vengano applicati.


-------------------------


#### <a name="withdraw"></i> withdraw:
Contiene i seguenti task:
_tester.withdraw.withdraw.withdraw_nu_ferilli_

Il test è consistito nei seguenti step:

1. Esegue un withdrow con un named user
2. Verifica fee


-------------------------


#### <a name="socialmq"></i> socialmq:
Contiene i seguenti task:
_tester.socialmq.socialmq.social_share_

Il test è consistito nei seguenti step:

1.Creating Flask server to simulate FB and TW responses
2.Creating RabbitMQ connection
3.Sending Data to RabbitMQ
4.Waiting and verify for receiving calls


-------------------------


#### <a name="notificationmq"></i> notificationmq:
Contiene i seguenti task:

_tester.notificationmq.notificationmq.notification_maximum_debit_transaction_

Il test è consistito nei seguenti step:

1.Execute a payment with maximum debit transaction   
2.Check in core_acc_notification   
3.Creating Flask server to simulate responses   
4.Creating RabbitMQ connection  
5.Sending Data to RabbitMQ   
6.Waiting and verify for receiving calls     


-------------------------


#### <a name="promocode"></i> promocode:
Contiene i seguenti task:

_tester.promocode.promocode.promobadge_

Il test attualmente è consistito nei seguenti step di base (da completare):

1.Check if Promo Code Can be Used   
2.Create Promocode   
3.Promocode Info 
4.Assegnazione 
5.Delete Promocode  


-------------------------


#### <a name="batchs"></i> batchs:
Contiene i seguenti task:

_tester.batchs.batch.first_

Il test attualmente è consistito nei seguenti step (da completare con la verifica dell'SDD):  

1.Start copy procedure of batch file in path_banca_input   
2.Inizializzazione pulizia database     
3.Check initial amount  
4.Copy batch file  
5.Check amount for _conto_ordinario_transito_, _conto_moneta_, _conto_moneta_sospesi_, _conto_moneta_transito_ and _users_  


-------------------------


#### <a name="balance_limit_override"></i> balance_limit_override:
Contiene i seguenti task:

_tester.balance_limit_override.balance_limit_override.backoffice_limit_override_

Attualmente da completare