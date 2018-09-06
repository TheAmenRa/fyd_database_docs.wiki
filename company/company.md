# Company

1. **legal_name\*:** nome legale
    1. **Tipo:** String

2. **email\*:** email
    1. **Tipo:** String
    1. **Validazione:** deve essere un indirizzo email valido

3. **password\*:** password
    1. **Tipo:** String
    1. **Validazione:** deve avere più di 4 caratteri e meno di 200, non può contenere lo username, il nome o il cognome

4. **legal_address\*:** indirizzo legale
    1. **Tipo:** [place](./place)

5. **telephone_number:** numero di telefono
    1. **Tipo:** String

6. **description_ita:** descrizione in italiano
    1. **Tipo:** String

7. **description_eng:** descrizione in inglese
    1. **Tipo:** String

8. **affiliation:** affiliazione
    1. **Tipo:** String

9. **working_places:** indirizzi delle sedi lavorative
    1. **Tipo:** [place](./place)
    1. **Validazione:** deve essercene almeno uno

10. **legal_representative:** nome e cognome del rappresentante legale
    1. **first_name\*:**
        1. **Tipo:** String
    2. **last_name\*:**
        1. **Tipo:** String

11. **representative\*:** nome e cognome di chi si crea e gestisce il profilo aziendale
    1. **first_name\*:**
        1. **Tipo:** String
    2. **last_name\*:**
        1. **Tipo:** String

12. **size\*:** dimensione azienda
    1. **Tipo:** String
    1. **Validazione:** deve corrispondere ad una chiave di [link](./translation_files/companies/company_sizes.js)

13. **revenue:** fatturato
    1. **value:**
        1. **Tipo:** String
    2. **update_date:**
        1. **Tipo:** Date

14. **total_assets:** patrimonio
    1. **value:**
        1. **Tipo:** String
    2. **update_date:**
        1. **Tipo:** Date

15. **number_of_employees:** numero di dipendenti
    1. **Tipo:** Number

16. **billing_email:** email di fatturazione
    1. **Tipo:** String
    1. **Validazione:** deve esistere un indirizzo email valido

17. **website\*:** sito Web dell'azienda
    1. **Tipo:** String
    1. **Validazione:** deve essere un indirizzo Web valido

18. **not_for_profit:** indica se l'azienda è senza scopo di lucro o meno
    1. **Tipo:** Boolean

19. **start_up:**  indica se l'azienda è una start-up
    1. **Tipo:** Boolean

19. **have_applied_to_regional_calls:** indica se l'azienda ha partecipato a bandi regionali per progetti di ricerca
    1. **Tipo:** Boolean

20. **have_applied_to_national_calls:** indica se l'azienda ha partecipato a bandi nazionali per progetti di ricerca
    1. **Tipo:** Boolean

21. **have_applied_to_european_calls:** indica se l'azienda ha partecipato a bandi europei per progetti di ricerca
    1. **Tipo:** Boolean

21. **have_applied_to_extra_european_calls:** indica se l'azienda ha partecipato a bandi extra-europei per progetti di ricerca
    1. **Tipo:** Boolean

22. **commodity_sectors:** settori merceologici nei quali opera l'azienda
    1. **Tipo:** [String]
    1. **Validazione:** ogni elemento deve corrispondere ad una chiave di [link](./translation_files/companies/commodity_sectors.js), deve essercene almeno uno

23. **rd_departement_composition:** indica come viene svolta l'attività di ricerca e sviluppo dall'azienda (es. Laboratorio interno,laboratorio partner,ufficio dedicato, persona dedicata)
    1. **Tipo:** String
    1. **Validazione:** deve corrispondere ad una chiave di [link](./translation_files/companies/rd_departement_compositions.js)

24. **rd_countries:** paesi nei quali l'azienda possiede centri di ricerca
    1. **Tipo:** [String]
    2. **Validazione:** ogni elemento deve corrispondere ad una chiave di [link](./translation_files/countries.js)

25. **ongoing_collaborations_with_research_centres_or_universities:** elenco dei centri di ricerca con cui l'azienda ha collaborato
    1. **Tipo:** String
    1. **Validazione:** deve corrispondere ad una chiave di [link](./translation_files/companies/ongoing_collaborations_with_research_centres_or_universities.js)

26. **collaborations_with:** elenco di soggetti pubblici e privati con i quali l'azienda collabora
    1. **Tipo:** [String]

27. **research_interests_ita:** interessi di ricerca dell'azienda in italiano
    1. **Tipo:** [String]

28. **research_interests_eng:** interessi di ricerca dell'azienda in inglese
    1. **Tipo:** [String]

29. **created_at:** data di creazione
    1. **Tipo:** Date

30. **intellectual_properties_or_patents:** indica se l'azienda è in possesso di brevetti o proprietà intellettuali
    1. **Tipo:** Boolean

31. **intellectual_properties_or_patents_ita:** elenco di brevetti e proprietà intellettuali in italiano
    1. **Tipo:** String

32. **intellectual_properties_or_patents_eng:** elenco di brevetti e proprietà intellettuali in inglese
    1. **Tipo:** String

33. **vatNumber\*:** numero di *value-added tax* (P.IVA)
    1. **Tipo:** String

34. **countryCode\*:** codice paese (es: IT, FR, ...)
    1. **Tipo:** String

35. **have_business_relationships_abroad\*:** indica se l'azienda ha relazioni commerciali con l'estero
    1. **Tipo:** Boolean

36. **how_have_you_found_fyd\*:** risposta alla domanda "Come se venuto a conoscenza di FYD/docKto?"
    1. **Tipo:** String
    1. **Validazione:** deve corrispondere ad una chiave di [link](./translation_files/companies/how_have_you_found_fyd.js)

37. **note:** note
    1. **Tipo:** String

38. **is_api_tech_affiliate\*:** indica se l'azienda è affiliata ad API TECH
    1. **Tipo:** Boolean

39. **is_indexed\*:** indica se l'azienda viene indicizzata dal motore di ricerca ed è quindi reperibile dai ricercatori
    1. **Tipo:** Boolean

40. **coins\*:**
    1. **Tipo:** Number
    1. **Validazione:** deve essere un numero intero maggiore o uguale a 0

41. **website_features:** informazioni per la gestione degli utenti
    1. **Tipo:** [website_user_related_features](./website_user_related_features)

42. **associated_files:** file associati
    1. **avatar\*:**
        1. **Tipo:** Boolean

43. **personal_settings:** impostazioni personali
    1. **Tipo:** [personal_settings](./personal_settings)
