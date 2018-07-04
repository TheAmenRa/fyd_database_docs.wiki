# Ad Sharing Info For Ads

1. **type\*:** tipologia
    1. **Tipo:** String
    1. **Validazione:** deve corrispondere ad una chiave di [link](./translation_files/ads/types.js)

2. **destinations\*:** destinazioni
    1. **Tipo:** [String]
    1. **Validazione:** deve contenere almeno un elemento, ogni elemento deve corrispondere ad una chiave di [link](./translation_files/ads/destinations.js)

3. **title_ita:** titolo in italiano
    1. **Tipo:** String

3. **title_eng:** titolo in inglese
    1. **Tipo:** String

5. **working_place\*:** luogo di lavoro
    1. **Tipo:** Place

6. **snippet_ita:** snippet in italiano
    1. **Tipo:** String

6. **snippet_eng:** snippet in inglese
    1. **Tipo:** String

8. **job_tasks_ita:** mansioni in italiano
    1. **Tipo:** String

8. **job_tasks_eng:** mansioni in inglese
    1. **Tipo:** String

10. **required_skills_ita:** competenze richieste in italiano
    1. **Tipo:** String

10. **required_skills_eng:** competenze richieste in inglese
    1. **Tipo:** String

12. **form_of_collaboration_ita:** forma di collaborazione in italiano
    1. **Tipo:** String

12. **form_of_collaboration_eng:** forma di collaborazione in inglese
    1. **Tipo:** String

14. **required_commitment_ita:** impegno in italiano
    1. **Tipo:** String

14. **required_commitment_eng:** impegno in inglese
    1. **Tipo:** String

16. **salary_ita:** retribuzione in italiano
    1. **Tipo:** String

16. **salary_eng:** retribuzione in inglese
    1. **Tipo:** String

18. **italian\*:**
    1. **Tipo:** Boolean
    1. **Validazione:** devono essere presenti tutti i contenuti in italiano oppure nessuno
        1. se (**italian** === **true**):
        ```javascript
        title_ita != null &&
        snippet_ita != null &&
        job_tasks_ita != null &&
        required_skills_ita != null &&
        form_of_collaboration_ita != null &&
        required_commitment_ita != null &&
        salary_ita != null &&
        title_ita.length > 0 &&
        snippet_ita.length > 0 &&
        job_tasks_ita.length > 0 &&
        required_skills_ita.length > 0 &&
        form_of_collaboration_ita.length > 0 &&
        required_commitment_ita.length > 0 &&
        salary_ita.length > 0
        ```
        2. altrimenti:
        ```javascript
        title_ita == null &&
        snippet_ita == null &&
        job_tasks_ita == null &&
        required_skills_ita == null &&
        form_of_collaboration_ita == null &&
        required_commitment_ita == null &&
        salary_ita == null
        ```

19. **english\*:**
    1. **Tipo:** Boolean
    1. **Validazione:** devono essere presenti tutti i contenuti in inglese oppure nessuno
        1. se (**english** === **true**):
        ```javascript
        title_eng != null &&
        snippet_eng != null &&
        job_tasks_eng != null &&
        required_skills_eng != null &&
        form_of_collaboration_eng != null &&
        required_commitment_eng != null &&
        salary_eng != null &&
        title_eng.length > 0 &&
        snippet_eng.length > 0 &&
        job_tasks_eng.length > 0 &&
        required_skills_eng.length > 0 &&
        form_of_collaboration_eng.length > 0 &&
        required_commitment_eng.length > 0 &&
        salary_eng.length > 0
        ```
        2. altrimenti:
        ```javascript
        title_eng == null &&
        snippet_eng == null &&
        job_tasks_eng == null &&
        required_skills_eng == null &&
        form_of_collaboration_eng == null &&
        required_commitment_eng == null &&
        salary_eng == null
        ```
