# Ad

1. **order_type\*:** tipologia del servizio cui l'annuncio fa riferimento
    1. **Tipo:** String
    2. **Validazione:** deve avere valore in ['ad_sharing', 'doc_desk', 'doc_desk_api', 'job_matching', 'r_n_doc']

2. **order_id\*:** id della commessa cui l'annuncio fa riferimento
    1. **Tipo:** Schema.ObjectId
    2. **Validazione:**
        1. se (**order_type** === 'ad_sharing') &rarr; deve esistere un **ad_sharing** con **_id** uguale a **order_id**
        2. se (**order_type** === 'doc_desk') &rarr; deve esistere un **doc_desk** con **_id** uguale a **order_id**
        3. se (**order_type** === 'doc_desk_api') &rarr; deve esistere un **doc_desk_api** con **_id** uguale a **order_id**
        4. se (**order_type** === 'job_matching') &rarr; deve esistere un **job_matching** con **_id** uguale a **order_id**
        5. se (**order_type** === 'r_n_doc') &rarr; deve esistere un **r_n_doc** con **_id** uguale a **order_id**

3. **company_id\*:** in dell'azienda committente
    1. **Tipo:** Schema.Types.ObjectId
    2. **Validazione:** deve esistere una **company** con **_id** uguale a **company_id**

4. **title_ita:** titolo in italiano
    1. **Tipo:** String

5. **title_eng:** titolo in inglese
    1. **Tipo:** String

6. **snippet_ita:** snippet in italiano
    1. **Tipo:** String

7. **snippet_eng:** snippet in inglese
    1. **Tipo:** String

8. **rich_text_ita:** corpo dell'annuncio (in formato HTML) in italiano
    1. **Tipo:** String

9. **rich_text_eng:** corpo dell'annuncio (in formato HTML) in inglese
    1. **Tipo:** String

10. **type:** tipologia
    1. **Tipo:** String
    2. **Validazione:** deve corrispondere ad una chiave di [link](./translation_files/ads/types.js)

11. **destinations\*:** destinazioni
    1. **Tipo:** [String]
    2. **Validazione:** deve contenere almeno un elemento, ogni elemento deve corrispondere ad una chiave di [link](./translation_files/ads/destinations.js)

12. **research_areas:** lista delle discipline relative all'annuncio
    1. **Tipo:** [String]
    2. **Validazione:** ogni elemento deve corrispondere ad una chiave di [link](./translation_files/disciplines.js)

13. **working_place\*:** sede di lavoro
    1. **Tipo:** [place](./place)

14. **active\*:** indica se l'annuncio è attivo ed è quindi possibile candidarsi
    1. **Tipo:** Boolean

15. **published\*:** indica se l'annuncio compare sulla pagina degli annunci di docKto
    1. **Tipo:** Boolean
    1. **Validazione:** se **published_at** è **null** allora deve essere uguale a **false**

16. **published_at\*:** indica se l'annuncio compare sulla pagina degli annunci di docKto
    1. **Tipo:** Date

17. **created_at\*:** data di creazione
    1. **Tipo:** Date

18. **facebook_post_id\*:** id del relativo post su Facebook (AL MOMENTO È INUTILIZZATO, L'HO PREVISTO PER VERSIONI FUTURE DEL SISTEMA)
    1. **Tipo:** String

19. **linkedin_post_id\*:** id del relativo post su Linkedin (AL MOMENTO È INUTILIZZATO, L'HO PREVISTO PER VERSIONI FUTURE DEL SISTEMA)
    1. **Tipo:** String

20. **linkedin_ad_id\*:** id del relativo annuncio su Linkedin (AL MOMENTO È INUTILIZZATO, L'HO PREVISTO PER VERSIONI FUTURE DEL SISTEMA)
    1. **Tipo:** String

21. **indeed_ad_id\*:** id del relativo annuncio su Indeed (AL MOMENTO È INUTILIZZATO, L'HO PREVISTO PER VERSIONI FUTURE DEL SISTEMA)
    1. **Tipo:** String

22. **facebook_post_impressions\*:** (AL MOMENTO È INUTILIZZATO, L'HO PREVISTO PER VERSIONI FUTURE DEL SISTEMA)
    1. **Tipo:** Number

23. **linkedin_post_impressions\*:** (AL MOMENTO È INUTILIZZATO, L'HO PREVISTO PER VERSIONI FUTURE DEL SISTEMA)
    1. **Tipo:** Number

24. **linkedin_ad_impressions\*:** (AL MOMENTO È INUTILIZZATO, L'HO PREVISTO PER VERSIONI FUTURE DEL SISTEMA)
    1. **Tipo:** Number

25. **indeed_ad_impressions\*:** (AL MOMENTO È INUTILIZZATO, L'HO PREVISTO PER VERSIONI FUTURE DEL SISTEMA)
    1. **Tipo:** Number

26. **fyd_ad_impressions\*:** (AL MOMENTO È INUTILIZZATO, L'HO PREVISTO PER VERSIONI FUTURE DEL SISTEMA)
    1. **Tipo:** Number

27. **researchers_who_have_seen_the_ad:**
    1. **Tipo:** [Schema.ObjectId]
    2. **Validazione:** per ogni elemento deve esistere un **researcher** con **_id** uguale a tale elemento

28. **italian:**
    1. **Tipo:** Boolean
    2. **Validazione:** devono essere presenti tutti i contenuti in italiano oppure nessuno
        1. se (**italian** === **true**):
        ```javascript
        title_ita != null &&
        snippet_ita != null &&
        rich_text_ita != null &&
        title_ita.length > 0 &&
        snippet_ita.length > 0 &&
        rich_text_ita.length > 0
        ```
        2. altrimenti:
        ```javascript
        title_ita == null &&
        snippet_ita == null &&
        rich_text_ita == null
        ```

29. **english:**
    1. **Tipo:** Boolean
    2. **Validazione:** devono essere presenti tutti i contenuti in italiano oppure nessuno
        1. se (**italian** === **true**):
        ```javascript
        title_eng != null &&
        snippet_eng != null &&
        rich_text_eng != null &&
        title_eng.length > 0 &&
        snippet_eng.length > 0 &&
        rich_text_eng.length > 0
        ```
        2. altrimenti:
        ```javascript
        title_eng == null &&
        snippet_eng == null &&
        rich_text_eng == null
        ```

30. **working_place_shown_infos\*:** indica quali parti di **working_place** devono essere mostrate
    1. **country\*:** indica se deve essere mostrato il paese
        1.**Tipo:** Boolean

    2. **administrative_area_level_1\*:**  indica se deve essere mostrato lo stato / regione
        1.**Tipo:** Boolean

    3. **administrative_area_level_2\*:** indica se deve essere mostrata la contea / provincia
        1.**Tipo:** Boolean

    4. **locality\*:** indica se deve essere mostrata la città / località
        1.**Tipo:** Boolean

    5. **remotely\*:** indica se il lavoro può essere svolto da remoto
        1.**Tipo:** Boolean
