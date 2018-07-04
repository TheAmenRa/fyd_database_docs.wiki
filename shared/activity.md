### Activity

1. **who\*:** id dell'utente che deve svolgere l'attività
    1. **Tipo:** Schema.ObjectId
    1. **Validazione:** deve esistere un **user** con **_id** uguale a **who**

2. **fulfilled\*:** indica se l'attività è stata eseguita
    1. **Tipo:** Boolean

3. **fulfilled_at:** data in cui l'attività è stata eseguita
    1. **Tipo:** Date
    2. **Validazione:** non può essere antecedente a **created_at**

4. **created_at\*:** data di creazione
    1. **Tipo:** Date
