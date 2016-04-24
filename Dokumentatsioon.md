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
>
> GetGroupResults(race_name){SELECT Race.id as raceid, agegroup, place, firstname, lastname FROM Race INNER JOIN Result ON Race.id = Result.raceid and Race.name = race_name ORDER BY Race.id DESC , agegroup, place}

* **1.3. - Agregeeritud andmete esitamine**

> Andmete agreteeritud esitust kasutatakse "Võistluste" lehel, lehekülje ülaosas, kui kuvatakse võistluste koguarv. Selle jaoks kasutatakse SQL protseduuri: GetRaceCount(){SELECT COUNT(DISTINCT name) as amount FROM Race}

> Eeldus on, et meil on igal eraldi võistlusel eri pealkiri (ainult ühevõistluse raames peetud eri vanuseklasside võistlustel on sama nimi, mis on ka loogiline).

* **1.5. - Leheosade hilisem laadimine**

> Leheosade hilisem laadimine on loodud samuti "Võistluste" lehel. Kõigepealt laetakse 5 võistlust. Järgnevate võistluste laadimiseks kasutatakse AJAX päringut andmebaasi ning laetakse uued võistlused juurde. Selle jaoks kasutatakse SQL protseduuri: GetRacesWithLimit(stardIndex){SELECT id, name, date FROM Race Group BY name limit startIndex, 5}

* **1.6. - Interaktiivne abiinfo**

> Interaktiivne abiinfo on loodud "Lisa võistlus" ja "Lisa/muuda tulemusi" lehel. Erinevate lahtrite täitmiseks on lahtrite päiste juures küsimärgid, millel hiirt hoides ilmub täpsustav tekst.

* **1.7. - Ajax viited (bookmarks)**

> Ajax viited ehk bookmarks on realiseeritud hashidega (#page_nr= x). Töötab see "Võistluste" lehel. Vastavad funktsioonid leiavad aset "populateData.js". Kui "Laadi juurde" vajutamisel laetakse andmebaasist uued võistlused juurde, siis muutub ka vastav hash URL-i lõpus. Kui nüüd kasutaja bookmarkib selle lehe, ja tuleb järgmine kord bookmark-itud lingiga lehele, laetakse jälle sama arv võistluseid, nagu viimati ekraanil oli.

* **1.9. - CDN & local failide test**

> CDN-i kasutatakse jQuery scripti puhul. Kui seda CDN kaudu kätte ei saa, laetakse see meie veebiserverist. See on page_footer.php failis.

* **2.1. - Data Push**

> "Data push" töötab meil igal lehel ja teavitab kasutajat (alert aknaga), kui vahepeal on rakendusse sisestatud uus võistlus. Javascripti faili "populateData.js"is on vastav funktsioon selle jaoks.

* **2.4. - AJAX**

> Tegelikult kasutatakse AJAXit hetkel juba kahes kohas, kuid toome välja neist ühe, mida võiks hinnata, siin. Kui kasutaja soovib lisada tulemusi eelnevalt loodud võistlusele, navigeerib ta lehele "Lisa/muuda tulemusi" ning valib võistluse, millele sobib tulemusi lisada. Järgnevalt toimub päring andmebaasi ning kuvatakse vastava võistluse vanuseklassid järgmises lahtris, millest siis sisestaja valib, millisele vanuseklassile tahab ta tulemusi juurde lisada. Ajax kasutab omakorda SQL protseduuri (tegelikult on need kõik päringud vaadatavad phpMyAdmini kaudu, seega ei hakka siin eraldi välja tooma). Tagastatakse JSON formaadis array.

* **2.5. - Veebilehel sisu esitamine kaardil**

> Veebilehel esitatakse sisu kaardil iga lehekülje jaluses (footeris). Kasutatakse Google Mapi libraryt, kuhu on lisatud vastavad markerid, mis tähistavad Eestis toimuvate võistluste võistluspaiku. Lisatud ka oma "custom" pilt markeritele.

* **2.7. - XML põhiste keelte kooskasutus**

> XML põhiste keelte kooskasutuse funktsionaalsust on võimalik näha "Klubide" leheküljel. Sinna kuvatav info loetakse jQuery abil XML failist sisse ning kuvatakse vastavalt. Info võib olla veel poolik, kuna pole piisavalt infot hetkel, mida sinna kirjutada. Küll aga on funktsionaalsus igati toimiv. XML lugemiseks kasutatakse getClubsData.js faili, mis omakorda loeb sisu klubid.xml failist.

* **1.8. - Log-in järel näidatakse soovitud lehte**

> Facebookiga sisse logides, olles ükskõik millisel lehel, suunatakse kasutaja tagasi sellele lehele, kus ta parasjagu oli.

* **2.3. - Autentimine Facebookiga**

> Veebirakenduses on võimalik autentida end Facebooki kaudu. Selleks tuleb minna "Sisene" -> "Sisene Facebooki kaudu". Selle jaoks on kasutatud Facebook PHP SDK-d, mis on kohandatud CodeIgniteri jaoks. Source code: https://github.com/puneetkay/Facebook-PHP-CodeIgniter 

* **2.6. - Võrguühenduseta kasutatav**

> Veebirakendust on võimalik osaliselt kasutada ka võrguühenduseta. Hetkel toimib see "Lisa võistlus" funktsionaalsuse all. Kasutaja sisestab andmed võistluse sisestamiseks. Juhul, kui "Salvestamise" hetkel pole kasutajal interneti ühendus, salvestatakse andmed lokaalsesse andmebaasi. Kui kasutaja tuleb uuesti sellele lehele hiljem, või proovib kohe uuesti, kui näeb, et internet on tagasi, saadetakse samad andmed andmebaasi. Kui kasutaja pärast "salvestamist" lehelt lahkub, kuid internetiühendust polnud, siis järgmine kord "Lisa võistluse" lehele tulles on väljad automaatselt täidetud ning kasutaja peab vaid veenduma et tal on internetiühendus, ja saab salvestada eelmine kord sisestatud andmed.

* **2.8. - Mitmekeelne kasutajaliides**

> Mitmekeelse kasutajaliidese toimimseks on loodud kaks eraldi keelte faili, kus on siis vastavad väärtused olenevalt keelest. Mitmekeelsuse toimimseks kasutatakse CodeIgniter "language" teeki. Lehekülje ülaservas saab valida hetkel inglise ja eesti keele vahel.

* **2.9. - Autentinule sisu**

> Veebirakendusse saab lisada tulemusi ja uusi võistluseid ainult autentinud kasutaja. Autentimiseks kasutatakse Facebooki kontot. 

* **2.2. - Pangalink**

> Veebirakenduses saab teha panga makseid. Antud hetkel läbi pangalink.net localhost serveri.
