### Jõudlustestid

##### Apache JMeter
###### Summary Report  
![Pilt](https://github.com/MagnarAr/biathlon-voistlusveeb/blob/master/testimine/automaattestid/jmeter_report.png)

###### Response Time  
![Pilt](https://github.com/MagnarAr/biathlon-voistlusveeb/blob/master/testimine/automaattestid/jeter_graafik.png) 


##### Load Impact Online Test

Tegime 50 virtuaalmasinaga 5 minuti jooksul testi meie lehel. Kirjutasime selle jaoks ka teststsenaarium, mis tähendas seda, et kasutaja läheb lehele, valib "Võistlused" menüü. Sealt omakorda valib võistluse ja talle kuvatakse tulemused.

Testi tulemusi võib näha lingilt: https://app.loadimpact.com/load-test/2fce6743-c085-4b23-b4f1-91f5bd65c54e?charts=type%3D1%3Bsid%3D__li_clients_active%3A1%3B%3Btype%3D1%3Bsid%3D__li_user_load_time%3A1&large-charts=type%3D1%3Bsid%3D__li_clients_active%3A1%3B%3Btype%3D1%3Bsid%3D__li_user_load_time%3A1&navigator=1462722331457%7C1462722568001

Selle testiga võib rahule jääda, kuna ooteajad olid väga väikesed. 

NB! Load Impact testid said tehtud peale optimeerimist, JMeteriga tehtud testid olid tehtud juba enne optimeerimist. 