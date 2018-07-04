### Doc desk Api Request

1. **company_needs\*:**: _"Tra le seguenti aree tematiche, indicateci la più vicina alla vostra esigenza."_
    1. **Tipo:** [String]
    1. **Validazione:** deve contenere almeno un elemento, ogni elemento deve corrispondere ad una chiave di [link](./translation_files/doc_desk/company_needs.js)

2. **other_need:** altre esigenze
    1. **Tipo:** [String]
    1. **Validazione:** se tra i **company_needs** è presente **company_need_018** (_"altro"_) allora non può essere **null**

3. **problem_description_and_deadlines\*:** _"Descrivete brevemente il tema su cui desiderate ricevere la consulenza. Avete particolari scadenze/urgenze da segnalare?"_
    1. **Tipo:** String

4. **anything_else_to_report:** _"Altro da segnalare?"_
    1. **Tipo:** String
