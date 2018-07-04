# Ad Sharing

1. **id\*:** id _human readable_
    1. **Tipo:** String

2. **company_id\*:** id dell'azienda committente
    1. **Tipo:** Schema.Types.ObjectId,
    2. **Validazione:** deve esistere una **company** con **_id** uguale a *company_id*

3. **disciplines:** lista delle discipline relative alla commessa
    1. **Tipo:** [String]
    2. **Validazione:** ogni elemento deve corrispondere ad una chiave di [link](./translation_files/disciplines.js)

4. **type\*:** tipologia di _ad sharing_
    1. **Tipo:** String
    2. **Validazione:** deve corrispondere ad una chiave di [link](./translation_files/ad_sharings/types.js)

5. **paid\*:** indica se la commessa è stata pagata dall'azienda
    1. **Tipo:** Boolean

6. **active\*:** indica se la commessa è attiva
    1. **Tipo:** Boolean

7. **success\*:** indica se la commessa è andata a buon fine o meno
    1. **Tipo:** Boolean
    2. **Validazione:** non può essere **true** se _active_ è **true**

8. **note:** note riguardanti la commessa
    1. **Tipo:** String

9. **associated_files:** file associati alla commessa
    1. **Tipo:** [ad_sharing_associated_files](./ad_sharing_associated_files)

10. **recap:** recap della commessa
    1. **Tipo:** [ad_sharing_recap](./ad_sharing_recap)

11. **info_for_ads:** informazioni utilizzate per inizializzare il form di creazione dell'annuncio relativo alla commessa
    1. **Tipo:** [ad_sharing_info_for_ads](./ad_sharing_info_for_ads)

12. **company_request:** informazioni inserite dall'azienda in fase di richiesta del servizio
    1. **Tipo:** [ad_sharing_company_request](./ad_sharing_company_request)

13. **company_feedback:** risposte date dall'azienda alle domande del modulo feedback
    1. **Tipo:** [ad_sharing_company_feedback](./ad_sharing_company_feedback)

14. **mail_for_sharing:** informazioni per la DEM
    1. **Tipo:** [mail_for_sharing](./mail_for_sharing)

15. **created_at:** data di creazione
    1. **Tipo:** Date
