# Ad Sharing Request

1. **job_title\*:** titolo della posizione
    1. **Tipo:** String

2. **working_place\*:** sede di lavoro
    1. **Tipo:** String

3. **company_description\*:** profilo dell'azienda
    1. **Tipo:** String

4. **job_description\*:** descrizione della mansione
    1. **Tipo:** String

5. **required_technical_skills\*:** competenze tecniche richieste
    1. **Tipo:** String

6. **required_transversal_skills\*:** competenze trasversali e aspetti valoriali
    1. **Tipo:** String

7. **form_of_collaboration\*:** forma di collaborazione
    1. **Tipo:** String

8. **full_time\*:** impegno
    1. **Tipo:** Boolean

9. **business_trip_availability\*:** disponibilità alle trasferte
    1. **Tipo:** String
    2. **Validazione:** deve corrispondere ad una chiave di [link](./translation_files/ad_sharings/business_trip_availabilities.js)

10. **business_trip_max_duration:** durata massima delle trasferte
    1. **Tipo:** String
    2. **Validazione:** deve corrispondere ad una chiave di [link](./translation_files/ad_sharings/business_trip_max_durations.js)

11. **salary:** retribuzione
    1. **Tipo:** String
