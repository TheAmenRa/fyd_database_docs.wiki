# Hidden Order Details

1. **order_type\*:** tipologia del servizio cui i dettagli fanno riferimento
    1. **Tipo:** String
    2. **Validazione:** deve avere valore in ['doc_desk', 'doc_desk_api']

2. **order_id\*:** id della commessa cui i dettagli fanno riferimento
    1. **Tipo:** Schema.ObjectId
    2. **Validazione:**
        1. se (**order_type** === 'doc_desk') &rarr; deve esistere un **doc_desk** con **_id** uguale a **order_id**
        2. se (**order_type** === 'doc_desk_api') &rarr; deve esistere un **doc_desk_api** con **_id** uguale a **order_id**

3. **ad_id\*:**
    1. **Tipo:** Schema.Types.ObjectId
    2. **Validazione:** deve esistere un **ad** con **_id** uguale a **ad_id**

4. **title_ita:** titolo in italiano
    1. **Tipo:** String

5. **title_eng:** titolo in inglese
    1. **Tipo:** String

6. **details_for_candidates_ita:** dettagli per i candidati (in formato HTML) in italiano
    1. **Tipo:** String

7. **details_for_candidates_eng:** dettagli per i candidati (in formato HTML) in inglese
    1. **Tipo:** String

8. **published\*:** indica se l'annuncio compare sulla pagina degli annunci di docKto
    1. **Tipo:** Boolean
    1. **Validazione:** se **published_at** è **null** allora deve essere uguale a **false**

9. **published_at\*:** indica se l'annuncio compare sulla pagina degli annunci di docKto
    1. **Tipo:** Date

10. **created_at\*:** data di creazione
    1. **Tipo:** Date

11. **italian:**
    1. **Tipo:** Boolean
    2. **Validazione:** devono essere presenti tutti i contenuti in italiano oppure nessuno
        1. se (**italian** === **true**):
        ```javascript
        title_ita != null &&
        details_for_candidates_ita != null &&
        title_ita.length > 0 &&
        details_for_candidates_ita.length > 0
        ```
        2. altrimenti:
        ```javascript
        title_ita == null &&
        details_for_candidates_ita == null
        ```

12. **english:**
    1. **Tipo:** Boolean
    2. **Validazione:** devono essere presenti tutti i contenuti in italiano oppure nessuno
        1. se (**italian** === **true**):
        ```javascript
        title_eng != null &&
        details_for_candidates_eng != null &&
        title_eng.length > 0 &&
        details_for_candidates_eng.length > 0
        ```
        2. altrimenti:
        ```javascript
        title_eng == null &&
        snippet_eng == null &&
        details_for_candidates_eng == null
