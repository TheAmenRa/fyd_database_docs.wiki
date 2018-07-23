# R_N_Doc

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

12. **report_submission_date:** data si caricamento del report
    1. **Tipo:** Date
    2. **Validazione:** non può essere antecedente a **technical_meeting_date**

13. **selection_cost:** costo del processo di selezione (se erogato tramite C2T)
    1. **Tipo:** String

14. **analysis_cost:** costo del processo di analisi del problema (se erogato tramite C2T)
    1. **Tipo:** String

15. **refunds_paid:** rimborsi già pagati ai ricercatori (se erogato tramite C2T)
    1. **Tipo:** String

16. **amount:** ammontare della fattura
    1. **Tipo:** String
17. **period:** periodo di svolgimento dell'attvità
    1. **Tipo:** String

18. **project_title:** titolo del progetto
    1. **Tipo:** String

19. **note:** note
    1. **Tipo:** String

20. **active:** indica se la commessa è attiva
    1. **Tipo:** Boolean

21. **success:** indica se la commessa è andata a buon fine o meno
    1. **Tipo:** Boolean
    2. **Validazione:** non può essere **true** se **active** è **true**

22. **info_for_ads:** informazioni utilizzate per inizializzare il form di creazione dell'annuncio relativo alla commessa
    1. **Tipo:** [info_for_ads](./r_n_doc_info_for_ads)

23. **recap:** recap della commessa
    1. **Tipo:** [recap](./r_n_doc_recap)

24. **associated_files:** file associati alla commessa
    1. **Tipo:** [associated_files](./r_n_doc_associated_files)

25. **company_request:** informazioni inserite dall'azienda in fase di richiesta del servizio
    1. **Tipo:** [company_request](./r_n_doc_request)

26. **mail_for_sharing:** informazioni per la DEM
    1. **Tipo:** [mail_for_sharing](./mail_for_sharing)
