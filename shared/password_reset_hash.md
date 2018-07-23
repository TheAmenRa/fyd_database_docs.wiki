# Passowrd Reset Hash

1. **account_type\*:** tipologia dell'account cui il valore di hash fa riferimento
    1. **Tipo:** String
    2. **Validazione:** deve avere valore in ['researcher', 'company']

2. **account_id\*:** id dell'account cui il valore di hash fa riferimento
    1. **Tipo:** Schema.ObjectId
    2. **Validazione:**
        1. se (**account_type** === 'researcher') &rarr; deve esistere un **researcher** con **_id** uguale a **account_id**
        2. se (**account_type** === 'company') &rarr; deve esistere una **company** con **_id** uguale a **account_id**

3. **hash\*:** valore di hash
    1. **Tipo:** String
    2. **Validazione:** deve essere unico

4. **created_at\*:** data di creazione
    1. **Tipo:** Date
