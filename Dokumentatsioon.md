Siin lehel kirjeldame Biathlon võistlusveebi funktsionaalsust.

* **1.4 Javascript-ga lehel muudatuste tegemine vastusena kasutaja tegevustele**

> Meie rakenduses on Javascripti üheks funktsiooniks tehtud ridade lisamine/eemaldamine. Seda saab testida, kui minna meie rakenduses "Kasutaja menüü" -> "Lisa/muuda tulemusi" -> Vajuta "Lisa rida" või "Eemalda rida" `


* **1.1. - Andmete salvestamine andmebaasi**

> Andmeid saab salvestada andmebaasi kahel leheküljel: "Lisa võistlus" ja "Lisa/muuda tulemusi". Mõlemal juhul on eelduseks, et kõik vormi väljad on täidetud. Selleks kasutatakse vastavalt SQL protseduure: 

> AddNewRace(n, dat, a, t, d){

>INSERT INTO Race (name, date, agegroup, type, distance) VALUES (n, dat, a, t, d)} 

>ja 

>AddNewResultEntry(raceid, place, bib, firstname, lastname, club, prone1, prone2, standing1, standing2, total, start, end){

>INSERT INTO Result (raceid, place, bib, firstname, lastname, club, prone1, prone2, standing1, standing2, total, start, end) VALUES (raceid, place, bib, firstname, lastname, club, prone1, prone2, standing1, standing2, total, start, end)}

* **1.2. - Andmebaasi andmete esitamine**

> Andmebaasi andmeid esitatakse mitmel moel, küll aga hinnatav funktsionaalsus, koos JOIN-iga, on loodud võistluste tulemuste kuvamisel. Seda saab vaadata, kui valida "Võistlused" ning vaadata mingisuguse konkreetse võistluse tulemusi. Päring tehakse andmebaasi vastavate gruppide tulemuste jaoks ning iga grupi tulemuste jaoks kasutatakse SQL protseduuri:

> GetGroupResults(group_id) {SELECT * FROM Result INNER JOIN Race ON ( Race.id = Result.raceid AND Race.id = group_id )} 

* **1.3. - Agregeeritud andmete esitamine**

> Andmete agreteeritud esitust kasutatakse "Võistluste" lehel, lehekülje ülaosas, kui kuvatakse võistluste koguarv. Selle jaoks kasutatakse SQL protseduuri: GetRaceCount(){SELECT COUNT(DISTINCT name) as amount FROM Race}

> Eeldus on, et meil on igal eraldi võistlusel eri pealkiri (ainult ühevõistluse raames peetud eri vanuseklasside võistlustel on sama nimi, mis on ka loogiline).