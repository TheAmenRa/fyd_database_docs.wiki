# Researcher

1. **exposed_username\*:** username generato automaticamente e visibili dalle aziende
    1. **Tipo:** String

2. **password\*:** password
    1. **Tipo:** String
    2. **Validazione:** deve avere più di 4 caratteri e meno di 200, non può contenere lo username, il nome o il cognome

3. **first_name\*:** nome
    1. **Tipo:** String

4. **last_name\*:** cognome
    1. **Tipo:** String

5. **email\*:** email
    1. **Tipo:** String
    2. **Validazione:**  deve essere un indirizzo e-mail valido

6. **telephone_number:** numero di telefono
    1. **Tipo:** String

7. **how_have_you_found_fyd:** risposta alla domanda "come hai trovato fyd/dockto"
    1. **Tipo:** String
    2. **Validazione:** deve corrispondere ad una chiave di [link](./translation_files/researchers/how_have_you_found_fyd.js)

8. **description_ita:** termini che descrivono gli ambiti di competenza del ricercatore e quelli in cui vorrebbe trovare lavoro (ad es. analisi dati, caratterizzazione di materiali, metallurgia, analisi di laboratorio, analisi statistica, logistica, big data, information retrival, risorse umane, psicologia clinica, pattern recognition....) - in italiano
    1. **Tipo:** String
    2. **Validazione:** deve avere più 10 caratteri e meno di 5000

9. **description_eng:** termini che descrivono gli ambiti di competenza del ricercatore e quelli in cui vorrebbe trovare lavoro - in inglese
    1. **Tipo:** String
    2. **Validazione:** deve avere più 10 caratteri e meno di 5000

10. **created_at:** data di creazione
    1. **Tipo:** Date

11. **note:** note
    1. **Tipo:** String

12. **hard_skills** lista delle *hard skills*
    1. **Tipo:** [String]

13. **soft_skills** lista delle *soft skills*
    1. **Tipo:** [String]

14. **research_area:** area di ricerca
    1. **Tipo:** String
    2. **Validazione:** deve corrispondere ad una chiave di [link](./translation_files/disciplines.js)

15. **interested_in_staff_position\*:** indica se il ricercatore è interessato ad assunzioni
    1. **Tipo:** Boolean

16. **interested_in_consultancy\*:** indica se il ricercatore è interessato ad effettuare consulenza
    1. **Tipo:** Boolean

17. **interested_in_trainer_assignment_to_enterprises\*:** indica se il ricercatore è interessato a tenere corsi di formazioni presso aziende
    1. **Tipo:** Boolean

18. **interested_in_technical_legal_appraisal_italy_only\*:** indica se il ricercatore è interessato ad effettuare perizie in Italia
    1. **Tipo:** Boolean

19. **cv_ita_text:** contiene il testo estratto dal file in modo tale che sia possibile cercare all'interno dello stesso
    1. **Tipo:** String

20. **cv_eng_text:** contiene il testo estratto dal file in modo tale che sia possibile cercare all'interno dello stesso
    1. **Tipo:** String

21. **publication_list_text:** contiene il testo estratto dal file in modo tale che sia possibile cercare all'interno dello stesso
    1. **Tipo:** String

22. **is_indexed\*:** indica se il ricercatore viene indicizzato dal motore di ricerca ed è quindi reperibile dalle aziende
    1. **Tipo:** Boolean

23. **technical_appraisal_count:**
    1. **Tipo:** Number
    2. **Validazione:** deve essere un numero intero maggiore o uguale a 0

24. **mobility:** informazioni utili che descrivono l'attitudine alla mobilità
    1. **Tipo:** [mobility](./mobility)

25. **pills:** pillole
    1. **Tipo:** [pills](./pills)

26. **work_experience:** informazioni che riguardanti l'esperinza lavorativa
    1. **Tipo:** [work_experience](./work_experience)

27. **research_experience_and_education:** informazioni riguardandi l'esperienza di ricerca e il percorso accademico
    1. **Tipo:** [research_experience_and_education](./research_experience_and_education)

28. **website_features:** informazioni per la gestione degli utenti
    1. **Tipo:** [website_user_related_features](./website_user_related_features)

29. **associated_files:** file associati
    1. **Tipo:** [researcher_associated_files](./researcher_associated_files)

30. **personal_settings:** impostazioni personali
    1. **Tipo:** [personal_settings](./personal_settings)

## Un ricercatore è attivabile solo se:
```javascript
how_have_you_found_fyd != null &&
mobility != null &&
mobility.address != null &&
mobility.address.administrative_area_level_1_ita != null &&
mobility.address.administrative_area_level_1_eng != null &&
mobility.address.country_ita != null &&
mobility.address.country_eng != null &&
mobility.languages != null &&
mobility.languages.length > 0 &&
research_experience_and_education != null &&
research_experience_and_education.research_activity_url != null &&
work_experience != null &&
work_experience.current_employment_contract != null &&
work_experience.experience_with_companies != null &&
work_experience.experience_with_organisations != null &&
website_features != null &&
website_features.privacy_policy &&
research_area != null &&
associated_files != null &&
(associated_files.cv_ita || associated_files.cv_eng) &&
(description_ita || description_eng)
```
