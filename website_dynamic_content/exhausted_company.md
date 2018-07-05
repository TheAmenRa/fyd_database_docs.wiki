# Exhausted Company

1. **name\*:** nome dell'azienda
    1. **Tipo:** String

2. **caption_ita\*:** contenuto di accompagnamento in italiano
    1. **Tipo:** String

3. **caption_eng\*:** contenuto di accompagnamento in inglese
    1. **Tipo:** String

4. **website\*:** indirizzo Web dell'azienda
    1. **Tipo:** String
    1. **Validazione:** deve essere un indirizzo Web valido

5. **published\*:** indica se deve comparire su docKto
    1. **Tipo:** Boolean
    1. **Validazione:** se **published_at** è **null** allora deve essere uguale a **false**

6. **published_at:** data di pubblicazione
    1. **Tipo:** Date

7. **created_at\*:** data di creazione
    1. **Tipo:** Date
