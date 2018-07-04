### Website User Related Features

1. **last_visit**: data dell'ultima volta che l'utente ha effettuato l'accesso al sistema
    1. **Tipo:** Date

2. **online\*:** indica se l'utente è attualmente connesso al sistema
    1. **Tipo:** Boolean
    1. **Validazione:** può assumere valore **true** se e soltanto se il campo *banned* ha valore **false**

3. **banned\*:** indica se l'utente è stato bannato
    1. **Tipo:** Boolean

4. **activable\*:** indica se l'utente raggiunge i requisiti sufficienti affinchè il suo account possa essere moderato
    1. **Tipo:** Boolean
    1. **Validazione:** può assumere valore **true** se e soltanto se il campo *privacy_policy* ha valore **true**

5. **active\*:** indica se l'utente può usufruire dei servizi avanzati offerti dal sistema
    1. **Tipo:** Boolean
    1. **Validazione:** può assumere valore **true** se e soltanto se il campo *activable* ha valore **true**

6. **removed\*:** indica se l'utente è stato rimosso dal sistema e non deve quindi più comparire nei risultati delle ricerche (non viene eliminato dal sistema per questioni di integrità dello stesso)
    1. **Tipo:** Boolean

7. **privacy_policy\*:** indica se l'utente ha accettatto l'informativa sulla privacy e il trattamento dei dati
    1. **Tipo:** Boolean

8. **hide\*:** indica se l'utente deve comparire o meno nei risultati delle ricerche
    1. **Tipo:** Boolean

9. **email_confirmed\*:** indica se l'utente ha confermato il proprio indirizzo email
    1. **Tipo:** Boolean
