# Feedback

1. **name\*:** nome dell'autore del feedback
    1. **Tipo:** String

1. **type\*:** indica se l'autore del feedback è un ricercatore o un'azienda
    1. **Tipo:** String
    1. **Validazione:** String

2. **caption_ita\*:** contenuto di accompagnamento in italiano
    1. **Tipo:** String

3. **caption_eng\*:** contenuto di accompagnamento in inglese
    1. **Tipo:** String

5. **long_sentence_ita\*:** frase di feedback lunga in italiano
    1. **Tipo:** String

6. **long_sentence_eng\*:** frase di feedback lunga in inglese
    1. **Tipo:** String

7. **short_sentence_ita:** frase di feedback breve in italiano
    1. **Tipo:** String

8. **short_sentence_eng:** frase di feedback breve in inglese
    1. **Tipo:** String

5. **published_on_homepage\*:** indica se deve comparire su docKto
    1. **Tipo:** Boolean
    1. **Validazione:** se **published_on_homepage_at** è **null** allora deve essere uguale a **fale**

6. **published_on_homepage_at:** data di pubblicazione
    1. **Tipo:** Date

5. **published_on_feedback_page\*:** indica se deve comparire su docKto
    1. **Tipo:** Boolean
    1. **Validazione:** se **published_on_feedback_page_at** è **null** allora deve essere uguale a **fale**

6. **published_on_feedback_page_at:** data di pubblicazione
    1. **Tipo:** Date

7. **created_at\*:** data di creazione
    1. **Tipo:** Date
