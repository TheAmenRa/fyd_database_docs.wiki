# New Profiles Queue

Il modello **new_profiles_queue** rappresenta la coda dei nuovi profili da moderare che sono stati assegnati ad un determinato amministratore di **docKto**.

1. **user_id\*:** id dell'utente del gestionale che si occupa della gestione della coda
    1. **Tipo:** Schema.ObjectId
    1. **Validazione:** deve esistere uno **user** con **_id** uguale a *user_id*

2. **researcher_ids:** id dei nuovi ricercatori che formano la coda
    1. **Tipo:** [Schema.ObjectId]
    1. **Validazione:** deve esistere un **researcher** con **_id** uguale a *researcher_id*

3. **company_ids:** id delle nuove aziende che formano la coda
    1. **Tipo:** [Schema.ObjectId]
    1. **Validazione:** deve esistere una **company** con **_id** uguale a *company_id*

4. **researchers_checked_per_month:** Statistiche di moderazione ricercatori
    1. **year\*:** ricercatori moderati all'anno
        1. **Tipo:** Number

    2. **month\*:** ricercatori moderati al mese
        1. **Tipo:** Number

    3. **count\*:** totale ricercatori moderati
        1. **Tipo:** Number

5. **companies_checked_per_month:** Statistiche di moderazione ricercatori
    1. **year\*:** aziende moderate all'anno
        1. **Tipo:** Number

    2. **month\*:** aziende moderate al mese
        1. **Tipo:** Number

    3. **count\*:** totale aziende moderate
        1. **Tipo:** Number

6. **active\*:**
    1. **Tipo:** Boolean
