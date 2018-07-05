# Press Review

1. **title\*:** titolo
    1. **Tipo:** String

2. **publisher\*:** editore
    1. **Tipo:** String

3. **published\*:** indica se l'articolo compare sulla pagina degli annunci di docKto
    1. **Tipo:** Boolean
    2. **Validazione:** se **published_at** è **null** allora deve essere uguale a **false**

4. **published_at:** indica se l'articolo compare sulla pagina degli annunci di docKto
    1. **Tipo:** Date

5. **created_at\*:** data di creazione
    1. **Tipo:** Date

6. **resource_type\*:** tipologia di risorsa (esterna, immagine, pdf, video)
    1. **String:** Date
    2. **Validazione:** deve assumere valore in ['external', 'image', 'pdf', 'video']

7. **url:** indirizzo Web della risorsa, se esterna
    1. **String:** String
    2. **Validazione:** non può essere **null** se **resource_type** è uguale a **external**, deve essere un indirizzo Web valido

8. **language\*:** lingua dell'articolo
    1. **Tipo:** String
    2. **Validazione:** deve corrispondere ad una chiave di [link](./translation_files/languages.js)
