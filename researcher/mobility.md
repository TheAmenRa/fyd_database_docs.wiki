### Mobility

Il modello *Mobility* definisce lo schema che raccoglie tutte le informazioni utili per descrivere l'attitudine alla mobilità di un ricercatore e contiene inoltre il suo indirizzo e le informazioni sulle lingue da esso conosciute.

1. **address**: indirizzo di residenza
    1. **Tipo:** [place](../shared/place)

2. **home_country**: paese di origine
    1. **Tipo:** String
    2. **Validazione:** deve corrispondere ad una chiave di [link](../translation_files/countries.js)

3. **experience_abroad_duration**: esprime per quanto tempo il ricercatore ha lavorato all'estero
    1. **Tipo:** String
    2. **Validazione:** deve corrispondere ad una chiave di [link](../translation_files/researchers/experience_abroad_duration.js)

4. **experience_abroad_where**: lista dei paesi in cui un ricercatore ha lavorato
    1. **Tipo:** [String]

5. **relocation_availability**: disponibilità al trasferimento
    1. **Tipo:** String
    2. **Validazione:** deve corrispondere ad una chiave di [link](../translation_files/researchers/relocation_availabilities.js)

6. **relocation_max_duration**: durata massima dei trasferimenti che si è disposti ad effettuare
    1. **Tipo:** String
    2. **Validazione:** deve corrispondere ad una chiave di [link](../translation_files/researchers/relocation_max_durations.js)

7. **business_trip_availability**: disponibilità alle trasferte
    1. **Tipo:** String
    2. **Validazione:** deve corrispondere ad una chiave di [link](../translation_files/researchers/business_trip_availabilities.js)

8. **business_trip_max_duration**: durata massima delle trasferte che si è disposti ad effettuare
    1. **Tipo:** String
    2. **Validazione:** deve corrispondere ad una chiave di [link](../translation_files/researchers/business_trip_max_durations.js)

9. **languages**: lista delle lingue conosciute dal ricercatore
    1. **Tipo:** [[language](./language.md)]
