### Job Matching Info For Ads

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

5. **working_place\*:** sede di lavoro
    1. **Tipo:** [place](./place)

6. **snippet_ita:** snippet in italiano
    1. **Tipo:** String

6. **snippet_eng:** snippet in inglese
    1. **Tipo:** String

8. **working_environment_ita:** contesto di lavoro in italiano
    1. **Tipo:** String

9. **working_environment_eng:** contesto di lavoro in inglese
    1. **Tipo:** String

10. **job_tasks_ita:** mansioni in italiano
    1. **Tipo:** String

11. **job_tasks_eng:** mansioni in inglese
    1. **Tipo:** String

12. **required_technical_skills_ita:** competenze imprescindibili in italiano
    1. **Tipo:** String

13. **required_technical_skills_eng:** competenze imprescindibili in inglese
    1. **Tipo:** String

14. **important_technical_skills_ita:** competenze importanti in italiano
    1. **Tipo:** String

15. **important_technical_skills_eng:** competenze importanti in inglese
    1. **Tipo:** String

16. **nice_to_have_technical_skills_ita:** competenze gradite in italiano
    1. **Tipo:** String

17. **nice_to_have_technical_skills_eng:** competenze gradite in inglese
    1. **Tipo:** String

18. **form_of_collaboration_ita:** forma di collaborazione in italiano
    1. **Tipo:** String

19. **form_of_collaboration_eng:** forma di collaborazione in inglese
    1. **Tipo:** String

20. **required_commitment_ita:** impegno in italiano
    1. **Tipo:** String

21. **required_commitment_eng:** impegno in inglese
    1. **Tipo:** String

22. **salary_ita:** retribuzione in italiano
    1. **Tipo:** String

23. **salary_eng:** retribuzione in inglese
    1. **Tipo:** String

24. **call_end_date\*:** data di chiusura annuncio
    1. **Tipo:** Date

25. **this_job_fits_you_if_ita:** questo lavoro fa per te se in italiano
    1. **Tipo:** String

26. **this_job_fits_you_if_eng:** questo lavoro fa per te se in inglese
    1. **Tipo:** String

27. **this_job_does_not_fit_you_if_ita:**questo lavoro non fa per te se in italiano
    1. **Tipo:** String

28. **this_job_does_not_fit_you_if_eng:**questo lavoro non fa per te se in inglese
    1. **Tipo:** String

29. **italian:**
    1. **Tipo:** Boolean
    1. **Validazione:** devono essere presenti tutti i contenuti in italiano oppure nessuno
        1. se (**italian** === **true**):
        ```javascript
        title_ita != null &&
        snippet_ita != null &&
        working_environment_ita != null &&
        job_tasks_ita != null &&
        required_technical_skills_ita != null &&
        important_technical_skills_ita != null &&
        nice_to_have_technical_skills_ita != null &&
        form_of_collaboration_ita != null &&
        required_commitment_ita != null &&
        salary_ita != null &&
        this_job_fits_you_if_ita != null &&
        this_job_does_not_fit_you_if_ita != null &&
        title_ita.length > 0 &&
        snippet_ita.length > 0 &&
        working_environment_ita.length > 0 &&
        job_tasks_ita.length > 0 &&
        required_technical_skills_ita.length > 0 &&
        important_technical_skills_ita.length > 0 &&
        nice_to_have_technical_skills_ita.length > 0 &&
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
        working_environment_ita == null &&
        job_tasks_ita == null &&
        required_technical_skills_ita == null &&
        important_technical_skills_ita == null &&
        nice_to_have_technical_skills_ita == null &&
        form_of_collaboration_ita == null &&
        required_commitment_ita == null &&
        salary_ita == null &&
        this_job_fits_you_if_ita == null &&
        this_job_does_not_fit_you_if_ita == null
        ```

30. **english:**
    1. **Tipo:** Boolean
    1. **Validazione:** devono essere presenti tutti i contenuti in inglese oppure nessuno
        1. se (**english** === **true**):
        ```javascript
        title_eng != null &&
        snippet_eng != null &&
        working_environment_eng != null &&
        job_tasks_eng != null &&
        required_technical_skills_eng != null &&
        important_technical_skills_eng != null &&
        nice_to_have_technical_skills_eng != null &&
        form_of_collaboration_eng != null &&
        required_commitment_eng != null &&
        salary_eng != null &&
        this_job_fits_you_if_eng != null &&
        this_job_does_not_fit_you_if_eng != null &&
        title_eng.length > 0 &&
        snippet_eng.length > 0 &&
        working_environment_eng.length > 0 &&
        job_tasks_eng.length > 0 &&
        required_technical_skills_eng.length > 0 &&
        important_technical_skills_eng.length > 0 &&
        nice_to_have_technical_skills_eng.length > 0 &&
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
        working_environment_eng == null &&
        job_tasks_eng == null &&
        required_technical_skills_eng == null &&
        important_technical_skills_eng == null &&
        nice_to_have_technical_skills_eng == null &&
        form_of_collaboration_eng == null &&
        required_commitment_eng == null &&
        salary_eng == null &&
        this_job_fits_you_if_eng == null &&
        this_job_does_not_fit_you_if_eng == null
        ```
