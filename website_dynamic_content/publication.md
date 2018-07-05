# Publication

1. **title\*:** titolo
    1. **Tipo:** String

2. **authors\*:** autori
    1. **Tipo:** String

3. **abstract\*:** abstract
    1. **Tipo:** String

4. **publisher\*:** editore
    1. **Tipo:** String

5. **published\*:** indica se l'articolo compare sulla pagina degli annunci di docKto
    1. **Tipo:** Boolean
    2. **Validazione:** se **published_at** è **null** allora deve essere uguale a **false**

6. **published_at:** indica se l'articolo compare sulla pagina degli annunci di docKto
    1. **Tipo:** Date

7. **created_at\*:** data di creazione
    1. **Tipo:** Date

8. **resource_type\*:** tipologia di risorsa (esterna, immagine, pdf, video)
    1. **String:** Date
    2. **Validazione:** deve assumere valore in ['external', 'pdf']

9. **url:** indirizzo Web della risorsa, se esterna
    1. **String:** String
    2. **Validazione:** non può essere **null** se **resource_type** è uguale a **external**, deve essere un indirizzo Web valido
