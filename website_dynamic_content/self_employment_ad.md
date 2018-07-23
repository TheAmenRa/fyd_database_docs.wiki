# Self Employment Ad

1. **id:** id _human readable_
    1. **Tipo:** String

2. **company_id:** id dell'azienda committente (NON OBBBLIGATORIO IN QUESTO CASO)
    1. **Tipo:** Schema.Types.ObjectId,
    2. **Validazione:** deve esistere una **company** con **_id** uguale a **company_id**

3. **title_ita:** titolo in italiano
    1. **Tipo:** String

4. **title_eng:** titolo in inglese
    1. **Tipo:** String

5. **snippet_ita:** snippet in italiano
    1. **Tipo:** String

6. **snippet_eng:** snippet in inglese
    1. **Tipo:** String

7. **rich_text_ita:** corpo dell'annuncio (in formato HTML) in italiano
    1. **Tipo:** String

8. **rich_text_eng:** corpo dell'annuncio (in formato HTML) in inglese
    1. **Tipo:** String

9. **research_areas:** lista delle discipline relative alla commessa
    1. **Tipo:** [String]
    2. **Validazione:** ogni elemento deve corrispondere ad una chiave di [link](./translation_files/disciplines.js)

10. **category:** categoria
    1. **Tipo:** String
    2. **Validazione:** deve corrispondere ad una chiave di [link](./translation_files/self_employment_ads/categories.js)

1. **place:** luogo in cui si svolge l'attività
    1.**Tipo:** [place](./place)
    2. **Validazione:**

12. **active\*:** indica se l'annuncio è attivo ed è quindi possibile candidarsi
    1. **Tipo:** Boolean

13. **published\*:** indica se l'annuncio compare sulla pagina degli annunci di docKto
    1. **Tipo:** Boolean
    2. **Validazione:** se **published_at** è **null** allora deve essere uguale a **false**

14. **published_at\*:** indica se l'annuncio compare sulla pagina degli annunci di docKto
    1. **Tipo:** Date

15. **created_at\*:** data di creazione
    1. **Tipo:** Date

16. **facebook_post_id\*:** id del relativo post su Facebook (AL MOMENTO È INUTILIZZATO, L'HO PREVISTO PER VERSIONI FUTURE DEL SISTEMA)
    1. **Tipo:** String

17. **linkedin_post_id\*:** id del relativo post su Linkedin (AL MOMENTO È INUTILIZZATO, L'HO PREVISTO PER VERSIONI FUTURE DEL SISTEMA)
    1. **Tipo:** String

18. **linkedin_ad_id\*:** id del relativo annuncio su Linkedin (AL MOMENTO È INUTILIZZATO, L'HO PREVISTO PER VERSIONI FUTURE DEL SISTEMA)
    1. **Tipo:** String

19. **indeed_ad_id\*:** id del relativo annuncio su Indeed (AL MOMENTO È INUTILIZZATO, L'HO PREVISTO PER VERSIONI FUTURE DEL SISTEMA)
    1. **Tipo:** String

20. **facebook_post_impressions\*:** (AL MOMENTO È INUTILIZZATO, L'HO PREVISTO PER VERSIONI FUTURE DEL SISTEMA)
    1. **Tipo:** Number

21. **linkedin_post_impressions\*:** (AL MOMENTO È INUTILIZZATO, L'HO PREVISTO PER VERSIONI FUTURE DEL SISTEMA)
    1. **Tipo:** Number

22. **linkedin_ad_impressions\*:** (AL MOMENTO È INUTILIZZATO, L'HO PREVISTO PER VERSIONI FUTURE DEL SISTEMA)
    1. **Tipo:** Number

23. **indeed_ad_impressions\*:** (AL MOMENTO È INUTILIZZATO, L'HO PREVISTO PER VERSIONI FUTURE DEL SISTEMA)
    1. **Tipo:** Number

24. **fyd_ad_impressions\*:** (AL MOMENTO È INUTILIZZATO, L'HO PREVISTO PER VERSIONI FUTURE DEL SISTEMA)
    1. **Tipo:** Number

25. **researchers_who_have_seen_the_ad:**
    1. **Tipo:** [Schema.ObjectId]
    2. **Validazione:** per ogni elemento deve esistere un **researcher** con **_id** uguale a tale elemento

26. **italian:**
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

27. **english:**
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

28. **place_shown_infos\*:** indica quali parti di **place** devono essere mostrate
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
