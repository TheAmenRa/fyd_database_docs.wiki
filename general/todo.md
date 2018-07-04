# Todo

1. **user_id\*:** id dell'utente a cui il todo è assegnato
    1. **Tipo:** Schema.ObjectId
    1. **Validazione:** deve esistere un **user** con **_id** uguale a **user_id**

2. **subject_ita\*:** oggetto del todo in italiano
    1. **Tipo:** String

3. **subject_eng\*:** oggetto del todo in inglese
    1. **Tipo:** String

4. **order_type\*:** tipologia del servizio cui il todo fa riferimento
    1. **Tipo:** String
    1. **Validazione:** deve avere valore in ['ad_sharing', 'doc_desk', 'doc_desk_api', 'job_matching', 'r_n_doc', 'self_employment_ad']

5. **order_id\*:** id della commessa cui il todo fa riferimento
    1. **Tipo:** Schema.ObjectId
    1. **Validazione:**
        1. se (**order_type** === 'ad_sharing') &rarr; deve esistere un **ad_sharing** con **_id** uguale a **order_id**
        1. se (**order_type** === 'doc_desk') &rarr; deve esistere un **doc_desk** con **_id** uguale a **order_id**
        1. se (**order_type** === 'doc_desk_api') &rarr; deve esistere un **doc_desk_api** con **_id** uguale a **order_id**
        1. se (**order_type** === 'job_matching') &rarr; deve esistere un **job_matching** con **_id** uguale a **order_id**
        1. se (**order_type** === 'r_n_doc') &rarr; deve esistere un **r_n_doc** con **_id** uguale a **order_id**
        1. se (**order_type** === 'self_employment_ad') &rarr; deve esistere un **self_employment_ad** con **_id** uguale a **order_id**

6. **order_activity\*:** nome dell'attività cui il todo fa riferimento
    1. **Tipo:** String

7. **created_at\*:** data di creazione
    1. **Tipo:** Date

8. **fulfilled\*:** indica se il todo è stato portato a termine
    1. **Tipo:** Boolean

8. **fulfilled_at:** data in cui todo è stato portato a termine
    1. **Tipo:** Date

9. **must_remain_visible_even_if_the_order_is_closed\*:** indica se il todo deve essere mostrato anche se la commessa cui fa riferimento è stata chiusa
    1. **Tipo:** Boolean
