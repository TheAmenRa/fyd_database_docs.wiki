### Doc Desk Api Info For Ads

1. **type:** tipologia
    1. **Tipo:** String
    1. **Validazione:** deve corrispondere ad una chiave di [link](./translation_files/ads/types.js)

2. **destinations\*:** destinazioni
    1. **Tipo:** [String]
    1. **Validazione:** deve contenere almeno un elemento, ogni elemento deve corrispondere ad una chiave di [link](./translation_files/ads/destinations.js)

3. **title_ita:** titolo in italiano
    1. **Tipo:** String

4. **title_eng:** titolo in inglese
    1. **Tipo:** String

5. **who_we_are_looking_for_ita:** chi stiamo cercando in italiano
    1. **Tipo:** String

6. **who_we_are_looking_for_eng:** chi stiamo cercando in inglese
    1. **Tipo:** String

7. **topic_ita:** tematica in italiano
    1. **Tipo:** String

8. **topic_eng:** tematica in inglese
    1. **Tipo:** String

9. **company_description_ita:** descrizione del committente in italiano
    1. **Tipo:** String

10. **company_description_eng:** descrizione del committente in inglese
    1. **Tipo:** String

11. **weeks_number\*:** numero di settimane di lavoro
    1. **Tipo:** String

12. **starting_month_year_ita\*:** mese e anno di inizio in italiano
    1. **Tipo:** String

13. **starting_month_year_eng\*:** mese e anno di inizio in inglese
    1. **Tipo:** String

14. **ending_month_year_ita:** mese e anno di fine in italiano
    1. **Tipo:** String

15. **ending_month_year_eng:** mese e anno di fine in inglese
    1. **Tipo:** String

16. **where\*:** dove si svolgerà l'incontro di persona
    1. **Tipo:** [place](./place)

17. **gross_salary\*:** retribuzione lorda
    1. **Tipo:** String

18. **working_hours\*:** ore totali di lavoro stimate
    1. **Tipo:** String

19. **problem_specifications_ita:** specifiche del problema in italiano
    1. **Tipo:** String

20. **problem_specifications_eng:** specifiche del problema in inglese
    1. **Tipo:** String

21. **languages:**
    1. **Tipo:** [String]
    1. **Validazione:** deve contenere almeno un elemento, ogni elemento deve corrispondere ad una chiave di [link](./translation_files/languages.js)

22. **italian:**
    1. **Tipo:** Boolean
    1. **Validazione:** devono essere presenti tutti i contenuti in italiano oppure nessuno
        1. se (**italian** === **true**):
        ```javascript
        title_ita != null &&
        who_we_are_looking_for_ita != null &&
        topic_ita != null &&
        company_description_ita != null &&
        starting_month_year_ita != null &&
        ending_month_year_ita != null &&
        problem_specifications_ita != null &&
        title_ita.length > 0 &&
        who_we_are_looking_for_ita.length > 0 &&
        topic_ita.length > 0 &&
        company_description_ita.length > 0 &&
        starting_month_year_ita.length > 0 &&
        ending_month_year_ita.length > 0 &&
        problem_specifications_ita.length > 0
        ```
        2. altrimenti:
        ```javascript
        title_ita == null &&
        who_we_are_looking_for_ita == null &&
        topic_ita == null &&
        company_description_ita == null &&
        starting_month_year_ita == null &&
        ending_month_year_ita == null &&
        problem_specifications_ita == null
        ```

23. **english:**
    1. **Tipo:** Boolean
    1. **Validazione:** devono essere presenti tutti i contenuti in inglese oppure nessuno
        1. se (**english** === **true**):
        ```javascript
        title_eng != null &&
        who_we_are_looking_for_eng != null &&
        topic_eng != null &&
        company_description_eng != null &&
        starting_month_year_eng != null &&
        ending_month_year_eng != null &&
        problem_specifications_eng != null &&
        title_eng.length > 0 &&
        who_we_are_looking_for_eng.length > 0 &&
        topic_eng.length > 0 &&
        company_description_eng.length > 0 &&
        starting_month_year_eng.length > 0 &&
        ending_month_year_eng.length > 0 &&
        problem_specifications_eng.length > 0
        ```
        2. altrimenti:
        ```javascript
        title_eng == null &&
        who_we_are_looking_for_eng == null &&
        topic_eng == null &&
        company_description_eng == null &&
        starting_month_year_eng == null &&
        ending_month_year_eng == null &&
        problem_specifications_eng == null
        ```
