### Order User

1. **user_id\*:** id dell'utente a cui il todo è assegnato
    1. **Tipo:** Schema.ObjectId
    1. **Validazione:** deve esistere un **user** con **_id** uguale a **user_id**

2. **order_type\*:** tipologia del servizio cui il todo fa riferimento
    1. **Tipo:** String
    1. **Validazione:** deve avere valore in ['ad_sharing', 'doc_desk', 'doc_desk_api', 'job_matching', 'r_n_doc', 'self_employment_ad']

3. **order_id\*:** id della commessa cui il todo fa riferimento
    1. **Tipo:** Schema.ObjectId
    1. **Validazione:**
        1. se (**order_type** === 'ad_sharing') &rarr; deve esistere un **ad_sharing** con **_id** uguale a **order_id**
        1. se (**order_type** === 'doc_desk') &rarr; deve esistere un **doc_desk** con **_id** uguale a **order_id**
        1. se (**order_type** === 'doc_desk_api') &rarr; deve esistere un **doc_desk_api** con **_id** uguale a **order_id**
        1. se (**order_type** === 'job_matching') &rarr; deve esistere un **job_matching** con **_id** uguale a **order_id**
        1. se (**order_type** === 'r_n_doc') &rarr; deve esistere un **r_n_doc** con **_id** uguale a **order_id**
        1. se (**order_type** === 'self_employment_ad') &rarr; deve esistere un **self_employment_ad** con **_id** uguale a **order_id**

4. **role\*:** indica il ruolo che l'utente ha all'interno della commessa (Superuser = 0,Project Manager = 1, Order Supervisor = 2, Scientific Supervisor = 3, HR = 4, Comunication = 5, Administration = 6)
    1. **Tipo:** String

5. **created_at\*:** data di creazione
    1. **Tipo:** Date
