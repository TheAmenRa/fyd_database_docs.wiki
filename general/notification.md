# Notification

1. **to\*:** destinatario della notifica
    1. **Tipo:** Schema.Types.ObjectId
    1. Validazione: deve esistere uno **user** con **_id** uguale a **to**

2. **from\*:** mittente della notifica
    1. **Tipo:** Schema.Types.ObjectId
    1. Validazione: deve esistere uno **user** con **_id** uguale a **from**

3. **subject_ita\*:** oggetto in italiano
    1. **Tipo:** String

4. **subject_eng\*:** oggetto in inglese
    1. **Tipo:** String

5. **description_ita\*:** corpo in italiano
    1. **Tipo:** String

6. **description_eng\*:** corpo in inglese
    1. **Tipo:** String

7. **order_type\*:** tipologia del servizio cui la notifica fa riferimento
    1. **Tipo:** String
    1. **Validazione:** deve avere valore in ['ad_sharing', 'doc_desk', 'doc_desk_api', 'job_matching', 'r_n_doc', 'self_employment_ad']

8. **order_id\*:** id della commessa cui la notifica fa riferimento
    1. **Tipo:** Schema.Types.ObjectId
    1. **Validazione:**
        1. se (**order_type** === 'ad_sharing') &rarr; deve esistere un **ad_sharing** con **_id** uguale a **order_id**
        1. se (**order_type** === 'doc_desk') &rarr; deve esistere un **doc_desk** con **_id** uguale a **order_id**
        1. se (**order_type** === 'doc_desk_api') &rarr; deve esistere un **doc_desk_api** con **_id** uguale a **order_id**
        1. se (**order_type** === 'job_matching') &rarr; deve esistere un **job_matching** con **_id** uguale a **order_id**
        1. se (**order_type** === 'r_n_doc') &rarr; deve esistere un **r_n_doc** con **_id** uguale a **order_id**
        1. se (**order_type** === 'self_employment_ad') &rarr; deve esistere un **self_employment_ad** con **_id** uguale a **order_id**

9. **has_been_read\*:** indica se la notifica è stata letta
    1. **Tipo:** Boolean

10. **created_at\*:** datat di creazione
    1. **Tipo:** Date

11. **must_remain_visible_even_if_the_order_is_closed\*:** indica se la notifica deve essere mostrata anche se la commessa cui fa riferimento è stata chiusa
    1. **Tipo:** Boolean
