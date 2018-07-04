# Doc Desk

1. **id:** id _human readable_
    1. **Tipo:** String

2. **company_id\*:** in dell'azienda committente
    1. **Tipo:** Schema.Types.ObjectId
    2. **Validazione:** deve esistere una **company** con **_id** uguale a **company_id**

3. **main_contact_person_id\*:** id del principale referente azienda
    1. **Tipo:** Schema.Types.ObjectId
    2. **Validazione:** deve esistere una **contact_person** con **_id** uguale a **main_contact_person_id**

4. **contact_people_ids:** id dei referenti azienda
    1. **Tipo:** [Schema.Types.ObjectId]
    2. **Validazione:** per ogni elemento deve esistere una **contact_person** con **_id** uguale ad esso

5. **disciplines:** lista delle discipline relative alla commessa
    1. **Tipo:** [String]
    2. **Validazione:** ogni elemento deve corrispondere ad una chiave di [link](./translation_files/disciplines.js)

6. **created_at:** data di creazione
    1. **Tipo:** Date

7. **preliminary_meeting_location:** luogo dove si svolgerà l'incontro preliminare
    1. **Tipo:** String

8. **preliminary_meeting_date:** data dell'incontro preliminare
    1. **Tipo:** Date
    2. **Validazione:** non può essere antecedente a **created_at**

9. **starting_date:** data di inizio della commessa (data di upload del contratto firmato)
    1. **Tipo:** Date
    2. **Validazione:** non può essere antecedente a **preliminary_meeting_date**

10. **application_closing_date:** data di chiusura delle candidature
    1. **Tipo:** Date
    2. **Validazione:** non può essere antecedente a **starting_date**

11. **recruitment_closing_date:** data di chiusura del processo di selezione
    1. **Tipo:** Date
    2. **Validazione:** non può essere antecedente a **application_closing_date**

12. **technical_meeting_location:** luogo dove si terrà l'incontro tecnico fra ricercatori e azienda
    1. **Tipo:** String
    2. **Validazione:**

13. **technical_meeting_date:** data dell'incontro tecnico fra ricercatori e azienda
    1. **Tipo:** Date
    2. **Validazione:** non può essere antecedente a **recruitment_closing_date**

14. **report_submission_date:** data si caricamento del report
    1. **Tipo:** Date
    2. **Validazione:** non può essere antecedente a **technical_meeting_date**

15. **billing_contact_person:** informazioni relative al referente dell'azienda a cui inviare la fattura
    1. **first_name:** nome
      1. **Tipo:** String

    2. **last_name:** cognome
      1. **Tipo:** String

    3. **email:** indirizzo email
      1. **Tipo:** String
      2. **Validazione:** deve essere un indirizzo email valido

16. **amount:** ammontare della fattura
    1. **Tipo:** String

17. **payment_type:** tipologia di pagamento
    1. **Tipo:** String

18. **period:** periodo di svolgimento dell'attvità
    1. **Tipo:** String

19. **selection_cost:** costo del processo di selezione (se erogato tramite C2T)
    1. **Tipo:** String

20. **analysis_cost:** costo del processo di analisi del problema (se erogato tramite C2T)
    1. **Tipo:** String

21. **refunds_paid:** rimborsi già pagati ai ricercatori (se erogato tramite C2T)
    1. **Tipo:** String

22. **billing_condition:** condizioni di fatturazione (INUTILIZZATO)
    1. **Tipo:** String

23. **paying_condition:** condizioni di pagamento (INUTILIZZATO)
    1. **Tipo:** String

24. **project_title:** titolo del progetto
    1. **Tipo:** String

25. **team_cardinality:** numero di ricercatori che andranno a comporre il team
    1. **Tipo:** String

26. **working_hours:** numero di ore lavorative
    1. **Tipo:** String

27. **quotation:** preventivo
    1. **Tipo:** String

28. **active:** indica se la commessa è attiva
    1. **Tipo:** Boolean

29. **success:** indica se la commessa è andata a buon fine o meno
    1. **Tipo:** Boolean
    2. **Validazione:** non può essere **true** se **active** è **true**

30. **note:** note
    1. **Tipo:** String

31. **info_for_ads:** informazioni utilizzate per inizializzare il form di creazione dell'annuncio relativo alla commessa
    1. **Tipo:** [info_for_ads](./doc_desk_info_for_ads)

32. **recap:** recap della commessa
    1. **Tipo:** [recap](./doc_desk_recap)

33. **associated_files:** file associati alla commessa
    1. **Tipo:** [associated_files](./doc_desk_associated_files)

34. **company_request:** informazioni inserite dall'azienda in fase di richiesta del servizio
    1. **Tipo:** [company_request](./doc_desk_request)

35. **mail_for_sharing:** informazioni per la DEM
    1. **Tipo:** [mail_for_sharing](./mail_for_sharing)
