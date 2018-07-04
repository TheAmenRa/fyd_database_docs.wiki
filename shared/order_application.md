### Order Application

1. **researcher_id\*:** id del ricercatore cui si riferisce la candidatura
    1. **Tipo:** Schema.ObjectId
    1. **Validazione:** deve esistere un **researcher** con **_id** uguale a **researcher_id**

2. **researcher_exposed_username\*:**
    1. **Tipo:** String
    1. **Validazione:** deve esistere un **researcher** con **exposed_username** uguale a **researcher_exposed_username**

3. **order_type\*:** tipologia del servizio cui il todo fa riferimento
    1. **Tipo:** String
    1. **Validazione:** deve avere valore in ['ad_sharing', 'doc_desk', 'doc_desk_api', 'job_matching', 'r_n_doc', 'self_employment_ad']

4. **order_id\*:** id della commessa cui il todo fa riferimento
    1. **Tipo:** Schema.ObjectId
    1. **Validazione:**
        1. se (**order_type** === 'ad_sharing') &rarr; deve esistere un **ad_sharing** con **_id** uguale a **order_id**
        1. se (**order_type** === 'doc_desk') &rarr; deve esistere un **doc_desk** con **_id** uguale a **order_id**
        1. se (**order_type** === 'doc_desk_api') &rarr; deve esistere un **doc_desk_api** con **_id** uguale a **order_id**
        1. se (**order_type** === 'job_matching') &rarr; deve esistere un **job_matching** con **_id** uguale a **order_id**
        1. se (**order_type** === 'r_n_doc') &rarr; deve esistere un **r_n_doc** con **_id** uguale a **order_id**
        1. se (**order_type** === 'self_employment_ad') &rarr; deve esistere un **self_employment_ad** con **_id** uguale a **order_id**

5. **ad_id\*:** id dell'[annuncio](./ad) a cui la candidatura fa riferimento
    1. **Tipo:** Schema.ObjectId
    2. **Validazione:** deve esistere un **annuncio** con **_id** uguale a **ad_id**

6. **motivational_letter\*:** lettera motivazionale
    1. **Tipo:** String
    2. **Validazione:** deve avere più di 300 caratteri e meno di 1000

7. **related_experiences**: esperienze correlate pregresse
    1. **Tipo:** String
    2. **Validazione:** deve avere più di 300 caratteri e meno di 1000, obbligatorio se **order_type** è diverso da _"ad_sharing"_

8. **job_matching_additional_info**: informazioni addizionali nel caso in cui la commessa a cui la candidatura fa riferimento è di tipo [job_matching](./job_matching)
    1. **Tipo:** [job_matching_additional_info](./job_matching_additional_info)
    2. **Validazione:** obbligatorio se (**order_type** === 'job_matching'), non deve comparire altrimenti

9. **doc_desk_additional_info**: informazioni addizionali nel caso in cui la commessa a cui la candidatura fa riferimento è di tipo [doc_desk](./doc_desk)
    1. **Tipo:** [doc_desk_additional_info](./doc_desk_additional_info)
    2. **Validazione:** obbligatorio se (**order_type** === 'doc_desk'), non deve comparire altrimenti

10. **r_n_doc_additional_info**: informazioni addizionali nel caso in cui la commessa a cui la candidatura fa riferimento è di tipo [r_n_doc](./r_n_doc)
    1. **Tipo:** [r_n_doc_additional_info](./r_n_doc_additional_info)
    2. **Validazione:** obbligatorio se (**order_type** === 'r_n_doc'), non deve comparire altrimenti

11. **doc_desk_api_additional_info**: informazioni addizionali nel caso in cui la commessa a cui la candidatura fa riferimento è di tipo [doc_desk_api](./doc_desk_api)
    1. **Tipo:** [doc_desk_api_additional_info](./doc_desk_api_additional_info)
    2. **Validazione:** obbligatorio se (**order_type** === 'doc_desk_api'), non deve comparire altrimenti

12. **note**: note
    1. **Tipo:** String

13. **created_at\*:** data di creazione
    1. **Tipo:** Date

14. **active\*:** indica se la candidatura è attiva
    1. **Tipo:** Boolean

15. **withdrawed_application\*:** indica se la candidatura è stata ritirata
    1. **Tipo:** Boolean

16. **photo\*:** indica se è stata caricata la foto del candidato cui la candidatura fa riferimento
    1. **Tipo:** Boolean
