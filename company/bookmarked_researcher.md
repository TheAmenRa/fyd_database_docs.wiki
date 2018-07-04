# Bookmarked Researcher

1. **researcher_id\*:** id del ricercatore
    1. **Tipo:** Schema
    1. **Validazione:** deve esistere un **researcher** con **_id** uguale a **researcher_id**

2. **researcher_first_name\*:** nome del ricercatore
    1. **Tipo:** String

3. **researcher_last_name\*:** cognome del ricercatore
    1. **Tipo:** String

4. **researcher_exposed_username\*:** username del ricercatore
    1. **Tipo:** String

5. **company_id\*:** id dell'azienda
    1. **Tipo:** Schema
    1. **Validazione:** deve esistere una **company** con **_id** **company_id**

6. **created_at:** data di creazione
    1. **Tipo:** Date

7. **purchased\*:** indica se il profilo del ricercatore è stato acquistato
    1. **Tipo:** Boolean

8. **purchased_at:** data di acquisto del profilo
    1. **Tipo:** Date
    1. **Validazione:** deve essere definita se **purchased** è uguale a **true**
