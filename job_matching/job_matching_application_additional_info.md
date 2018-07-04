### Job Matching Application Additional Info

1. **title:** titolo professionale (dottore, ecc.)
    1. **Tipo:** String

2. **age:** età
    1. **Tipo:** String

3. **address:** indirizzo di residenza
    1. **Tipo:** String

4. **strenghts:** punti di forza
    1. **Tipo:** String

5. **weaknesses:** criticità
    1. **Tipo:** String

6. **compliance_with_background_requirements:** rispondenza ai requisiti di background
    1. **Tipo:** String

7. **compliance_with_technical_requirements:** rispondenza ai requisiti tecnici
    1. **Tipo:** String

8. **compliance_with_required_soft_skills:** rispondenza alle soft skills richieste
    1. **Tipo:** String

9. **reasons_for_the_transition_from_academia_to_enterprise:** motivazioni del passaggio dall'accademia all'impresa
    1. **Tipo:** String

10. **previous_experience_in_enterprises:** eventuali esperienze precedenti in imprese
    1. **Tipo:** String

11. **professional_goals_and_motivation:** obiettivi professionali e motivazione
    1. **Tipo:** String

12. **relocation_and_business_trip:** trasferimenti e trasferte
    1. **Tipo:** String

13. **current_or_wanted_gross_annual_earnings:** attuale Ral o Ral desiderata
    1. **Tipo:** String

14. **timing_and_other_details:** tempistiche e altri dettagli
    1. **Tipo:** String

15. **interview_date:** data del colloquio
    1. **Tipo:** Date
    2. **Validazione:** deve essere **null** se **will_be_interviewed** è **false**

16. **interview_with_company_date:** data del colloquio in azienda
    1. **Tipo:** Date
    2. **Validazione:**
        1. deve essere **null** se **will_be_interviewed_by_the_company** è **false**
        2. deve essere diverso da **null** se **interview_with_company_location** è diverso da **null**

17. **interview_with_company_location:** luogo del colloquio in azienda
    1. **Tipo:** String
    2. **Validazione:**
        1. deve essere **null** se **will_be_interviewed_by_the_company** è **false**
        2. deve essere diverso da **null** se **interview_with_company_date** è diverso da **null**

18. **will_be_interviewed\*:** flag per la gestione del processo di selezione
    1. **Tipo:** Boolean
    1. **Validazione:** se [order_application.active](./order_application) è **false** allora deve essere **false**

19. **second_best\*:** flag per la gestione del processo di selezione
    1. **Tipo:** Boolean
    1. **Validazione:** se [order_application.active](./order_application) è **false** allora deve essere **false**

20. **possible_interview_with_company\*:** flag per la gestione del processo di selezione
    1. **Tipo:** Boolean
    1. **Validazione:** se **will_be_interviewed** è **false** allora deve essere **false**

21. **standby\*:** flag per la gestione del processo di selezione
    1. **Tipo:** Boolean
    1. **Validazione:** se **will_be_interviewed** è **false** allora deve essere **false**

22. **rejected_after_interview\*:** flag per la gestione del processo di selezione
    1. **Tipo:** Boolean
    1. **Validazione:** se è **true** allora **possible_interview_with_company** e **standby** devono essere **false**

23. **will_be_interviewed_by_the_company\*:** flag per la gestione del processo di selezione
    1. **Tipo:** Boolean
    1. **Validazione:** se **possible_interview_with_company** è **false** allora deve essere **false**

24. **company_standby\*:** flag per la gestione del processo di selezione
    1. **Tipo:** Boolean
    1. **Validazione:** se **possible_interview_with_company** è **false** allora deve essere **false**

25. **rejected_after_company_filter\*:** flag per la gestione del processo di selezione
    1. **Tipo:** Boolean
    1. **Validazione:** se è **true** allora **will_be_interviewed_by_the_company** e **company_standby** devono essere **false**

26. **eligible\*:** flag per la gestione del processo di selezione
    1. **Tipo:** Boolean
    1. **Validazione:** se **will_be_interviewed_by_the_company** è **false** allora deve essere **false**

27. **rejected_after_company_interview\*:** flag per la gestione del processo di selezione
    1. **Tipo:** Boolean
    1. **Validazione:** se è **true** allora **interviewed_by_the_company** deve essere **true** e **eligible** devo essere **false**

28. **hired\*:** flag per la gestione del processo di selezione
    1. **Tipo:** Boolean

29. **feedback_answer_1a:** risposta a _"Esprimi un commento sulla tua esperienza con il servizio docKto, in relazione a come ti sei trovato/a con il personale docKto che ti ha seguito "_
    1. **Tipo:** String

30. **feedback_answer_1b:** risposta a _"Esprimi un commento sulla tua esperienza con il servizio docKto, in relazione a come ti sei trovato/a con l'impresa e i suoi referenti, anche considerando il lavoro finora svolto"_
    1. **Tipo:** String

31. **feedback_answer_2:** risposta a _"Quali aspettative avevi sul servizio di doKto?"_
    1. **Tipo:** String

32. **feedback_answer_3:** risposta a _"Ci sono state differenze tra le tue aspettative iniziali e l’effettivo andamento del percorso di selezione? "_
    1. **Tipo:** String

33. **feedback_answer_4:** risposta a _"Che cosa hai apprezzato di più del servizio? "_
    1. **Tipo:** String

34. **feedback_answer_5:** risposta a _"Hai dei suggerimenti per aiutarci a migliorare il servizio? "_
    1. **Tipo:** String

35. **feedback_answer_6:** risposta a _"Che cosa pensi che potremmo fare per essere maggiormente utili per i ricercatori che accederanno ai nostri servizi in futuro?"_
    1. **Tipo:** String

36. **feedback_answer_7:** risposta a _"Desidereresti l’aggiunta di altri servizi oltre a quelli da noi già offerti? Se sì quale(i)? "_
    1. **Tipo:** String

37. **feedback_answer_8:** risposta a _"Quali aspettative avevi sull’impresa e i suoi referenti?"_
    1. **Tipo:** String

38. **feedback_answer_9:** risposta a _"Ci sono state differenze tra le tue aspettative iniziali e la tua esperienza attuale con l’impresa e i suoi referenti? "_
    1. **Tipo:** String
