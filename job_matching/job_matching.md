# Job Matching

1. **id\*:** id _human readable_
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

5. **company_interview_info:** informazioni riguardanti l'incontro per intervistare l'azienda
    1. **Tipo:** [ICalEvent](./ical_event)

6. **billing_contact_person:** informazioni relative al referente dell'azienda a cui inviare la fattura
    1. **first_name:** nome
      1. **Tipo:** String

    2. **last_name:** cognome
      1. **Tipo:** String

    3. **email:** indirizzo email
      1. **Tipo:** String
      2. **Validazione:** deve essere un indirizzo email valido

7. **amount:** ammontare della fattura
    1. **Tipo:** String

8. **payment_type:** tipologia di pagamento
    1. **Tipo:** String

9. **period:** periodo di svolgimento dell'attvità
    1. **Tipo:** String

10. **disciplines:** lista delle discipline relative alla commessa
    1. **Tipo:** [String]
    2. **Validazione:** ogni elemento deve corrispondere ad una chiave di [link](./translation_files/disciplines.js)

11. **active:** indica se la commessa è attiva
    1. **Tipo:** Boolean

12. **success:** indica se la commessa è andata a buon fine o meno
    1. **Tipo:** Boolean
    2. **Validazione:** non può essere **true** se **active** è **true**

13. **note:** note
    1. **Tipo:** String

14. **info_for_ads:** informazioni utilizzate per inizializzare il form di creazione dell'annuncio relativo alla commessa
    1. **Tipo:** [info_for_ads](./job_matching_info_for_ads)

15. **recap:** recap della commessa
    1. **Tipo:** [recap](./job_matching_recap)

16. **associated_files:** file associati alla commessa
    1. **Tipo:** [associated_files](./job_matching_associated_files)

17. **company_request:** informazioni inserite dall'azienda in fase di richiesta del servizio
    1. **Tipo:** [company_request](./job_matching_request)

18. **mail_for_sharing:** informazioni per la DEM
    1. **Tipo:** [mail_for_sharing](./job_matching_sharing)

19. **created_at\*:** data di creazione
    1. **Tipo:** Date
