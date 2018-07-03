### Work Experince

Il modello **Work experience** rappresenta lo schema in cui vengono memorizzate le informazioni riguardanti l'esperienza lavorativa dei ricercatori.

1. **current_employment_contract:** forma di contrattualizzazione attuale
    1. **Tipo:** String
    2. **Validazione:** deve corrispondere ad una chiave di [link](../translation_files/researchers/current_employment_contracts.js)

2. **current_employer:** datore di lavoro attuale
    1. **Tipo:** String

3. **current_working_positions:** lista posizioni lavorative attuali - Array
    1. **Tipo:** [String]
    2. **Validazione:** ogni elemento deve corrispondere ad una chiave di [link](../translation_files/researchers/working_positions.js)

4. **register:** indica se il ricercatore è iscritto all'albo della sua professione
    1. **Tipo:** Boolean

5. **vat:** "Partita IVA" - non è pubblico, ma può essere visto e modificato nella pagina "edit profile"
    1. **Tipo:** String

6. **experience_with_companies:** indica se il ricercatore ha lavorato all'interno di un'azienda
    1. **Tipo:** String
    2. **Validazione:** deve corrispondere ad una chiave di [link](../translation_files/researchers/experience_with_companies.js)

7. **experience_with_organisations:** indica se il ricercatore ha lavorato all'interno di organizzazioni non accademiche
    1. **Tipo:** String
    2. **Validazione:** deve corrispondere ad una chiave di [link](../translation_files/researchers/experience_with_organisations.js)

8. **past_non_academic_working_positions:** lista delle posizioni ricoperte all'interno di organizzazioni non accademiche
    1. **Tipo:** [String]
    2. **Validazione:** ogni elemento deve corrispondere ad una chiave di [link](../translation_files/researchers/working_positions.js)

9. **wanted_working_positions:** lista delle posizioni lavorative attualmente ricercate
    1. **Tipo:** [String]
    2. **Validazione:** ogni elemento deve corrispondere ad una chiave di [link](../translation_files/researchers/wanted_working_positions.js)

10. **how_long_experience_with_companies:** per quanto tempo si ha lavorato all'interno di un'azienda
    1. **Tipo:** String
    2. **Validazione:** deve corrispondere ad una chiave di [link](../translation_files/researchers/work_experience_durations.js)

11. **how_long_experience_with_non_academic_organisations:** per quanto tempo si ha lavorato all'interno organizzazioni non accademiche
    1. **Tipo:** String
    2. **Validazione:** deve corrispondere ad una chiave di [link](../translation_files/researchers/work_experience_durations.js)

12. **non_academic_work_experience_description_ita:** descrizione dell'esperienza lavorativa non accademica in italiano
    1. **Tipo:** String

13. **non_academic_work_experience_description_eng:** descrizione dell'esperienza lavorativa non accademica in inglese
    1. **Tipo:** String
