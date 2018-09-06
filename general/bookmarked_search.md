# External Platform

1. **name\*:** nome
    1. **Tipo:** String

2. **account_type\*:** tipologia del creatore
    1. **Tipo:** String
    2. **Validazione:** deve avere valore in ['user', 'researcher', 'company']

3. **account_id\*:** id del creatore
    1. **Tipo:** nomeSchema.ObjectId
    2. **Validazione:** deve esistere un **user**, un **researcher** o una **company** (sulla base del valore assunto da **account_type**) con **_id** uguale a **account_id**

4. **target_type\*:** nome dell'indice di Elasticsearch da interrogare
    1. **Tipo:** String
    2. **Validazione:** deve avere valore in ['ad', 'researcher', 'company']

5. **es_query\*:** query per Elasticsearch crittata
    1. **Tipo:** String

6. **created_at\*:** data di creazione
    1. **Tipo:** Date
