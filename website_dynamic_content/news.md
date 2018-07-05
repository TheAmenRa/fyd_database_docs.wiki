# News

1. **title_ita:** titolo in italiano
    1. **Tipo:** String

2. **title_eng:** titolo in inglese
    1. **Tipo:** String

3. **snippet_ita:** snippet in italiano
    1. **Tipo:** String

4. **snippet_eng:** snippet in inglese
    1. **Tipo:** String

5. **rich_text_ita:** corpo della news (in formato HTML) in italiano
    1. **Tipo:** String

6. **rich_text_eng:** corpo della news (in formato HTML) in inglese
    1. **Tipo:** String

7. **published\*:** indica se la news compare sulla pagina degli annunci di docKto
    1. **Tipo:** Boolean
    1. **Validazione:** se **published_at** è **null** allora deve essere uguale a **false**

8. **published_at\*:** indica se la news compare sulla pagina degli annunci di docKto
    1. **Tipo:** Date

9. **created_at\*:** data di creazione
    1. **Tipo:** Date

10. **italian:**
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

11. **english:**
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
