# R_N Doc Info Ads

1. **type:** tipologia
    1. **Tipo:** String
    2. **Validazione:** deve corrispondere ad una chiave di [link](./translation_files/ads/types.js)

2. **destinations\*:** destinazioni
    1. **Tipo:** [String]
    2. **Validazione:** deve contenere almeno un elemento, ogni elemento deve corrispondere ad una chiave di [link](./translation_files/ads/destinations.js)

3. **where\*:** dove si svolgerà l'attività
    1. **Tipo:** [place](./place)

4. **title_ita:** titolo in italiano
    1. **Tipo:** String

5. **title_eng:** titolo in inglese
    1. **Tipo:** String

6. **snippet_ita:** snippet in italiano
    1. **Tipo:** String

7. **snippet_eng:** snippet in inglese
    1. **Tipo:** String

8. **work_environment_ita:** contesto di lavoro in italiano
    1. **Tipo:** String

9. **work_environment_eng:** contesto di lavoro in inglese
    1. **Tipo:** String

10. **topic_ita:** tematica in italiano
    1. **Tipo:** String

11. **topic_eng:** tematica in inglese
    1. **Tipo:** String

12. **job_tasks_ita:** mansioni in italiano
    1. **Tipo:** String

13. **job_tasks_eng:** mansioni in inglese
    1. **Tipo:** String

14. **required_skills_ita:** competenze richieste in italiano
    1. **Tipo:** String

15. **required_skills_eng:** competenze richieste in inglese
    1. **Tipo:** String

16. **form_of_collaboration_ita:** forma di collaborazione in italiano
    1. **Tipo:** String

17. **form_of_collaboration_eng:** forma di collaborazione in inglese
    1. **Tipo:** String

18. **required_commitment_ita:** impegno in italiano
    1. **Tipo:** String

19. **required_commitment_eng:** impegno in inglese
    1. **Tipo:** String

20. **salary_ita:** retribuzione in italiano
    1. **Tipo:** String

21. **salary_eng:** retribuzione in inglese
    1. **Tipo:** String
        1. **Tipo:** Date

22. **this_job_fits_you_if_ita:** questo lavoro fa per te se in italiano
    1. **Tipo:** String

23. **this_job_fits_you_if_eng:** questo lavoro fa per te se in inglese
    1. **Tipo:** String

24. **this_job_does_not_fit_you_if_ita:**questo lavoro non fa per te se in italiano
    1. **Tipo:** String

25. **this_job_does_not_fit_you_if_eng:**questo lavoro non fa per te se in inglese
    1. **Tipo:** String

26. **italian:**
    1. **Tipo:** Boolean
    2. **Validazione:** devono essere presenti tutti i contenuti in italiano oppure nessuno
        1. se (**italian** === **true**):
        ```javascript
        title_ita != null &&
        snippet_ita != null &&
        work_environment_ita != null &&
        topic_ita != null &&
        job_tasks_ita != null &&
        required_skills_ita != null &&
        form_of_collaboration_ita != null &&
        required_commitment_ita != null &&
        salary_ita != null &&
        this_job_fits_you_if_ita != null &&
        this_job_does_not_fit_you_if_ita != null &&
        title_ita.length > 0 &&
        snippet_ita.length > 0 &&
        work_environment_ita.length > 0 &&
        topic_ita.length > 0 &&
        job_tasks_ita.length > 0 &&
        required_skills_ita.length > 0 &&
        form_of_collaboration_ita.length > 0 &&
        required_commitment_ita.length > 0 &&
        salary_ita.length > 0 &&
        this_job_fits_you_if_ita.length > 0 &&
        this_job_does_not_fit_you_if_ita.length > 0
        ```
        2. altrimenti:
        ```javascript
        title_ita == null &&
        snippet_ita == null &&
        work_environment_ita == null &&
        topic_ita == null &&
        job_tasks_ita == null &&
        required_skills_ita == null &&
        form_of_collaboration_ita == null &&
        required_commitment_ita == null &&
        salary_ita == null &&
        this_job_fits_you_if_ita == null &&
        this_job_does_not_fit_you_if_ita == null
        ```

27. **english:**
    1. **Tipo:** Boolean
    1. **Validazione:** devono essere presenti tutti i contenuti in inglese oppure nessuno
        1. se (**english** === **true**):
        ```javascript
        title_eng != null &&
        snippet_eng != null &&
        work_environment_eng != null &&
        topic_eng != null &&
        job_tasks_eng != null &&
        required_skills_eng != null &&
        form_of_collaboration_eng != null &&
        required_commitment_eng != null &&
        salary_eng != null &&
        this_job_fits_you_if_eng != null &&
        this_job_does_not_fit_you_if_eng != null &&
        title_eng.length > 0 &&
        snippet_eng.length > 0 &&
        work_environment_eng.length > 0 &&
        topic_eng.length > 0 &&
        job_tasks_eng.length > 0 &&
        required_skills_eng.length > 0 &&
        form_of_collaboration_eng.length > 0 &&
        required_commitment_eng.length > 0 &&
        salary_eng.length > 0 &&
        this_job_fits_you_if_eng.length > 0 &&
        this_job_does_not_fit_you_if_eng.length > 0
        ```
        2. altrimenti:
        ```javascript
        title_eng == null &&
        snippet_eng == null &&
        work_environment_eng == null &&
        topic_eng == null &&
        job_tasks_eng == null &&
        required_skills_eng == null &&
        form_of_collaboration_eng == null &&
        required_commitment_eng == null &&
        salary_eng == null &&
        this_job_fits_you_if_eng == null &&
        this_job_does_not_fit_you_if_eng == null
        ```
