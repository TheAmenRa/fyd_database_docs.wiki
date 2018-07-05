# Doc Desk Api Application Additional Info

1. **birthday:** anno di nascita
    1. **Tipo:** String

3. **motivations:** motivazioni - Come mai è interessato a questa opportunità? Qual è l'aspetto della proposta che la attira di più?
    1. **Tipo:** String

4. **expertise:** competenza - Quali sue competenze vede applicabili al tema? Cosa porterebbe al team impiegato ad affrontarlo?
    1. **Tipo:** String

5. **company_familiarity:** impresa - Ha già lavorato con aziende? Quali pensa siano i punti critici nella relazione tra un ricercatore e un referente o un tecnico di impresa?
    1. **Tipo:** String

6. **complementary_skills:** affiancamento - Da che professionalità si vedrebbe affiancato?
    1. **Tipo:** String

7. **note:** note
    1. **Tipo:** String

8. **origin:** origine - Dove ha visto la poposta?
    1. **Tipo:** String
    2. **Validazione:** deve corrispondere ad una chiave di [link](./translation_files/doc_desks/origins.js)

9. **home_address:** logistica - Residenta a
    1. **Tipo:** String

10. **cv_relevance:** attinenza del CV
    1. **Tipo:** String

11. **pills_relevance:** attinienza delle pillole
    1. **Tipo:** String

12. **interview_relevance:** attinenza dal colloquio
    1. **Tipo:** String

13. **other_expertises:** altre competenze interessanti
    1. **Tipo:** String

14. **wanted_working_positions:** Ruoli di interesse futuro - A che tipo di oportunità professionali sarebbe particolarmente interessato? In che settori?
    1. **Tipo:** String

15. **phd_year:** anno di conseguimento del PhD
    1. **Tipo:** String

16. **interview_date:** data del colloquio
    1. **Tipo:** Date
    1. **Validazione:** se **confirmed** è **false** allora deve essere **null**

17. **signed_contract\*:** indica se è stato caricato il contratto del ricercatore firmato
    1. **Tipo:** Boolean

18. **second_best\*:** flag per la gestione del processo di selezione
    1. **Tipo:** Boolean
    1. **Validazione:** se [order_application.active](./order_application) è **false** allora deve essere **false**

19. **shortlisted\*:** flag per la gestione del processo di selezione
    1. **Tipo:** Boolean
    1. **Validazione:** se [order_application.active](./order_application) è **false** allora deve essere **false**

20. **confirmed:** flag per la gestione del processo di selezione
    1. **Tipo:** Boolean
    1. **Validazione:** se **shortlisted** è **false** allora deve essere **false**

21. **possible_team_member\*:** flag per la gestione del processo di selezione
    1. **Tipo:** Boolean
    1. **Validazione:** se **confirmed** è **false** allora deve essere **false**

22. **rejected_after_interview\*:** flag per la gestione del processo di selezione
    1. **Tipo:** Boolean
    1. **Validazione:** se **confirmed** è **false** allora deve essere **false**

23. **selected\*:** flag per la gestione del processo di selezione
    1. **Tipo:** Boolean
    1. **Validazione:** se **possible_team_member** è **false** allora deve essere **false**

24. **under_contract\*:** flag per la gestione del processo di selezione
    1. **Tipo:** Boolean
    1. **Validazione:** se **selected** è **false** allora deve essere **false**

25. **feedback_answer_1a:** risposta a _"Esprimi un commento sulla tua esperienza con il servizio docKto, in relazione a come ti sei trovato/a con il personale che ti ha seguito"_
    1. **Tipo:** String

26. **feedback_answer_1b:** risposta a _"Esprimi un commento sulla tua esperienza con il servizio docKto, in relazione a come ti sei trovato/a con l’impresa cliente e i suoi referenti"_
    1. **Tipo:** String

27. **feedback_answer_1c:** risposta a _"Esprimi un commento sulla tua esperienza con il servizio docKto, in relazione a come ti sei trovato/a con i colleghi ricercatori del team"_
    1. **Tipo:** String

28. **feedback_answer_2:** risposta a _"Ci sono state differenze tra le tue aspettative iniziali e l’effettivo andamento dell’esperienza?"_
    1. **Tipo:** String

29. **feedback_answer_3:** risposta a _"Sei in grado di stimare il tempo effettivamente impiegato per il lavoro?"_
    1. **Tipo:** String

30. **feedback_answer_4:** risposta a _"Qual è la difficoltà principale che hai incontrato?"_
    1. **Tipo:** String

31. **feedback_answer_5:** risposta a _"Che cosa hai apprezzato di più dell’esperienza?"_
    1. **Tipo:** String

32. **feedback_answer_6:** risposta a _"Hai dei suggerimenti per aiutarci a migliorare il servizio?"_
    1. **Tipo:** String

33. **feedback_answer_7:** risposta a _"Ci potresti segnalare aziende di tua conoscenza che potrebbero essere interessate a lavorare con i PhD/dottorandi? In caso di risposta affermativa, ti preghiamo di indicare brevemente riferimenti di contatto (es. e-mail, sito, referenti) e l’ambito/occasione in cui sei entrato in contatto con loro."_
    1. **Tipo:** String
