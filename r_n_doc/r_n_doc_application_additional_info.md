# R_N Doc Application Additional Info

1. **signed_contract\*:** indica se è stato caricato il contratto del ricercatore firmato
    1. **Tipo:** Boolean

1. **note:** note
    1. **Tipo:** String

1. **interview_date:** data del colloquio
    1. **Tipo:** Date
    1. **Validazione:** se **will_be_interviewed** è **false** allora deve essere **null**

1. **second_best\*:** flag per la gestione del processo di selezione
    1. **Tipo:** Boolean
    1. **Validazione:** se [order_application.active](./shared/order_application) è **false** allora deve essere **false*

1. **will_be_interviewed\*:** flag per la gestione del processo di selezione
    1. **Tipo:** Boolean
    1. **Validazione:** se [order_application.active](./shared/order_application) è **false** allora deve essere **false*

1. **possible_team_member\*:** flag per la gestione del processo di selezione
    1. **Tipo:** Boolean
    1. **Validazione:** se **will_be_interviewed** è **false** allora deve essere **false**

1. **rejected_after_interview\*:** flag per la gestione del processo di selezione
    1. **Tipo:** Boolean
    1. **Validazione:** se **will_be_interviewed** è **false** allora deve essere **false**

1. **selected\*:** flag per la gestione del processo di selezione
    1. **Tipo:** Boolean
    1. **Validazione:** se **possible_team_member** è **false** allora deve essere **false**

1. **under_contract\*:** flag per la gestione del processo di selezione
    1. **Tipo:** Boolean
    1. **Validazione:** se **selected** è **false** allora deve essere **false**

1. **feedback_answer_1a:** risposta a "_Esprimi un commento sulla tua esperienza con il servizio docKto, in relazione a come ti sei trovato/a con il personale che ti ha seguito_"
    1. **Tipo:** String

1. **feedback_answer_1b:** risposta a "_Esprimi un commento sulla tua esperienza con il servizio docKto, in relazione a come ti sei trovato/a con l’impresa cliente e i suoi referenti_"
    1. **Tipo:** String

1. **feedback_answer_1c:** risposta a "_Esprimi un commento sulla tua esperienza con il servizio docKto, in relazione a come ti sei trovato/a con i colleghi ricercatori del team_"
    1. **Tipo:** String

1. **feedback_answer_2:** risposta a "_Ci sono state differenze tra le tue aspettative iniziali e l’effettivo andamento dell’esperienza?_"
    1. **Tipo:** String

1. **feedback_answer_3:** risposta a "_Il tempo effettivamente impiegato per il lavoro è stato quello che ti aspettavi oppure ti ha richiesto più o meno tempo? _"
    1. **Tipo:** String

1. **feedback_answer_4:** risposta a "_Qual è la difficoltà principale che hai incontrato?_"
    1. **Tipo:** String

1. **feedback_answer_5:** risposta a "_Che cosa hai apprezzato di più dell’esperienza?_"
    1. **Tipo:** String

1. **feedback_answer_6:** risposta a "_Hai dei suggerimenti per aiutarci a migliorare il servizio?_"
    1. **Tipo:** String

1. **feedback_answer_7:** risposta a "_Ci potresti segnalare aziende di tua conoscenza che potrebbero essere interessate a lavorare con i PhD/dottorandi? In caso di risposta affermativa, ti preghiamo di indicare brevemente riferimenti di contatto (es. e-mail, sito, referenti) e l’ambito/occasione in cui sei entrato in contatto con loro._"
    1. **Tipo:** String
