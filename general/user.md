# User

1. **username\*:** username
    1. **Tipo:** String
    2. **Validazione:** deve avere almeno 5 caratteri e non più di 30, non deve contenere la password, il nome o il cognome, può contenere solo lettere, numeri, underscore e chiocciole

2. **password\*:** password
    1. **Tipo:** String
    1. **Validazione:** deve avere più di 4 caratteri e meno di 2000, non può contenere lo username, il nome o il cognome

3. **first_name\*:** nome
    1. **Tipo:** String

4. **last_name\*:** cognome
    1. **Tipo:** String

5. **email\*:** indirizzo email
    1. **Tipo:** String
    2. **Validazione:** deve essere un indirizzo email valido

6. **type:** tipologia dell'utente &rarr; 0 = admin, 1 = supervisor, 2 = website (fyd) admin, 3 = others, 6 = administration user, 99 = boss
    1. **Tipo:** Number

7. **active\*:** indica se l'account è attivo
    1. **Tipo:** Boolean

8. **personal_settings:** impostazioni personali
    1. **Tipo:** [personal_settings](./personal_settings)

9. **created_at\*:** data di creazione
    1. **Tipo:** Date
