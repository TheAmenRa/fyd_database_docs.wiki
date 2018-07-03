### Research Experience And Education

Il modello ***Research experience and education*** rappresenta lo schema in cui vengono memorizzate le informazioni riguardanti l'esperienza di ricerca e il percorso accademico dei ricercatori.

1. ***research_experience_duration***: indica per quanto tempo il ricercatore ha svolto attività di ricerca
    1. **Tipo:** String
    2. **Validazione:** deve corrispondere ad una chiave di [link](../translation_files/researchers/research_experience_durations.js)

2. ***research_activity_url***: indirizzo Web a cui è possibile trovare informazioni riguardo l'attività di ricerca svolta dal ricercatore
    1. **Tipo:** String
    2. **Validazione:** deve essere un URL valido

3. ***bachelors_degree_discipline***: disciplina della laurea triennale
    1. **Tipo:** String
    2. **Validazione:** deve corrispondere ad una chiave di [link](../translation_files/bachelor_disciplines.js)

4. ***masters_degree_discipline***: disciplina della laurea magistrale
    1. **Tipo:** String
    2. **Validazione:** deve corrispondere ad una chiave di [link](../translation_files/master_disciplines.js)

7. ***masters_degree_year***: hanno di conseguimento della laurea magistrale
    1. **Tipo:** Date

8. ***phd_university***: nome dell'università in cui il ricercatore ha svolto il PhD
    1. **Tipo:** String

9. ***phd_year***: anno in cui il ricercatore ha ottenuto il PhD
    1. **Tipo:** Date

10. ***research_topics_ita***: descrizione dei temi affrontati dal ricercatore durante la sua experienza di ricerca - in italiano
    1. **Tipo:** String

11. ***research_topics_eng***: descrizione dei temi affrontati dal ricercatore durante la sua experienza di ricerca - in inglese
    1. **Tipo:** String
