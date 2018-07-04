### Likely Applicant

1. **is_registered\*:** indica se il possibile candidato è già iscritto alla piattaforma
    1. **Tipo:** Boolean

2. **researcher_id\*:**
    1. **Tipo:** Schema.ObjectId
    1. **Validazione:**
    se **is_registered** è **true** &rarr; deve esistere un **researcher** con **_id** uguale a **researcher_id**
    se **is_registered** è **false** &rarr; deve esistere un **unregistered_researcher** con **_id** uguale a **researcher_id**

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

5. **first_name\*:** nome
    1. **Tipo:** String

6. ***last_name\*:** cognome
    1. **Tipo:** String

7. **email\*:** indirizzo email
    1. **Tipo:** String
    2. **Validazione:** deve essere un indirizzo email valido

8. **research_area\*:** area di ricerca
    1. **Tipo:** String
    2. **Validazione:** deve corrispondere ad una chiave di [link](./translation_files/disciplines.js)

9. **telephone_number\*:** numero di telefono
    1. **Tipo:** String

10. **has_been_contacted\*:** indica se il possibile candidato è già stato contattato
    1. **Tipo:** Boolean

11. **note:** note
    1. **Tipo:** String
