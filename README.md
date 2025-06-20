# Cuba law: Tribunal Supremo Popular decisions

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is Cuba's case law, which global-law reads at `cuba/national/caselaw/`.

Sentencias of the Tribunal Supremo Popular de la República de Cuba as the Tribunal itself published them: the decisions reproduced in full in the annual *Boletín del Tribunal Supremo Popular* (2003-2016; from 2017 the Boletín gives the Tribunal's own comentario of each selected sentencia, its summary and reasoning, and those are marked `published_as: comentario`), and the sentencias it posted one by one on its site; plus the dictámenes and instrucciones of its Consejo de Gobierno, which bind the courts' reading of the law. Texts are the text layer of the Tribunal's own PDFs, read from Internet Archive copies of tsp.gob.cu and tsp.cu. One file and one commit per decision, in decision-date order, each commit dated the day of the decision. Parties appear as the Tribunal published them (initials). Protected matters (minors, family, sexual offences, health and capacity) are left out.

Layout: `tribunal-supremo-popular/<year>/sentencia-<number>-de-<year>-<sala>.md` and `consejo-de-gobierno/<year>/<dictamen|instruccion>-<number>.md`, each with YAML front matter (court, date, number, url, source).

Currently: 1,089 sentencias from 2003 to 2024 (82.1% of the 1,326 the Tribunal has published in full), 227 held back as protected; and 102 dictámenes and instrucciones of the Consejo de Gobierno.
