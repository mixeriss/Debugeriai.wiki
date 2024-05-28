### WaveForge

***
### Kūrėjai
Projekto autoriai Kauno Technologijos Universiteto, Informatikos, IF-2/2 grupės studentai: Vytautas Barvainis, Mantas Gustaitis, Justinas Belskis, Matas Jokubas Tamašauskas.
***
### Projekto aprašymas
WaveForge yra dinamiškas ir įtraukiantis viršutinės kameros šaudyklės žaidimas, skirtas Windows operacinės sistemos kompiuteriams. Žaidimas buvo įkvėptas populiaraus „Fortnite“ žaidimo ir siūlo unikalų derinį, kuriame žaidėjai gali statyti struktūras, rinkti išteklius ir kovoti su priešų bangomis.
***
### Techninis aprašymas
Projektas kurtas naudojant "Godot" žaidimo kūrimo variklį kuris naudoja savo GDScript programavimo kalbą. Projekto darbų pasiskirstymui ir valdymui buvo naudota "Jira", komunikacijai naudota "Discord" programa.

Pagrindinis projekto techninis reikalavimas - sukurti funkcionuojantį vieno žaidėjo žaidimą, kuriame galimą statyti gynybines struktūras, gintis nuo priešų. Esminės įgyvendintos techninės užduotys:

* Game menu
* Basic movement
* Tile-based environment
* Aim and shooting system
* Basic resources
* Add enemy bots
* Add dodge mechanic
* Implement mining system

Pilna ir techninių užduočių sąraša(backlog) galima rasti [čia](https://github.com/mixeriss/Debugeriai/wiki/Backlog)
***
### Architektūra
Apibūdinimas

Pradėjus žaidimą, iš pradžių yra inicializuojamas "Menu" mazgas (angl. 'node'). Kiekvieną kart inicializuojant mazgą, yra iššaukiama pradinė funkcija _ready(). Šio mazgo atveju, ši pradinė funkcija sujungia visus mygtukų išsiunčiamos signalus, kurie atsiranda juos paspaudus, su atitinkamom funkcijom naudojant handle_connecting_signals() funkciją. Paspaudus 'Options' mygtuką, yra iššaukiama on_options_button_pressed() funkcija. Ši išjungia tam tikrų grafikos sąsajų elementų matomumą, kad ekrane matytųsi nustatymai. Šiuo atveju ant ekrano atsiranda dar ir kitas mygtukas, kuris iššaukia on_exit_options_menu() funkcija, kuri paprasčiausiai išjungia nustatymų grafines sąsajas ir grąžina senuosius trys mygtukus. Paspaudus 'Quit' mygtuką, yra iššaukiama on_quit_button_pressed() funkcija. Ši funkcija išjungia žaidimą. Paspaudus 'Start' mygtuką, yra iššaukiama on_start_button_pressed() funkcija. Ši funkcija pakeičia scenos mazgą į 'Game' mazgą.

Kadangi 'Game' mazge taip pat yra ir 'World' ir 'Player' mazgai, jų pradinės funkcijos yra pirmiausiai iššaukiamos. 'World' mazge pradinė funkcija proceduriškai sugeneruoja pasaulį ir sukūria pasaulio sienas, t.y. sienas, kurios neleidžia išeiti žaidėjui iš žemėlapio. 'Player' mazge pradinė funkcija atnaujina žaidėjo grafinės sąsajos elementus - inventorių. 'Player' mazge yra funckcija _physics_delta() funkcija, kuri yra iššaukiama prieš kiekvieną žaidimo kadrą. Ši funkcija susijusi su žaidėjo vaikščiojimu, šaudymu ir objektų griovimu. 'Game' mazgas po kiekvieno laiko trapo, nurodyto MobSpawnTimer mazge, į savo mazgą įdeda priešus su spawn_mob() funkcija.


***
### Testavimas
1.
![image](https://github.com/mixeriss/Debugeriai/assets/81439637/6d17b303-c7b2-4e9b-87ad-8a87326adf3a)
Išsrpęsta

2. 
![image](https://github.com/mixeriss/Debugeriai/assets/81439637/430d3221-a978-4f28-a5ac-f9f2e508369c)
Išsrpęsta

3.
![image](https://github.com/mixeriss/Debugeriai/assets/81439637/3d8829a9-6dcd-4d7a-aeeb-c2d4b2bc1a70)
Išsrpęsta

4.
![image](https://github.com/mixeriss/Debugeriai/assets/81439637/118908f7-b26b-4c05-a57d-12cbb24c57c4)
Išsrpęsta

5.
![image](https://github.com/mixeriss/Debugeriai/assets/81439637/4fa697a4-c666-46ca-8bf4-c3c7941dfa08)
Išsrpęsta

***
### Vartotojo dokumentacija
Parsisiuntus is GitHub projekto versija, atsidaryti jį per "Godot" variklį. Patį žaidimą paleisti spaudžiant "f5" klavišą arba šitą rodyklę.
![image](https://github.com/mixeriss/Debugeriai/assets/81439637/b642d6f0-7b3e-490a-bfb6-c7cb636516d9)

Pasileidus žaidimą turėtu būti matomas toksai ekranas
![image](https://github.com/mixeriss/Debugeriai/assets/81439637/6e1d6ad4-851c-4f72-a77a-32fea5d43ee1) 

Paspaudus mygtuka "Start", paskui jūs pradėsite žaisti.
![image](https://github.com/mixeriss/Debugeriai/assets/81439637/7ea2cbd6-1667-48c6-990c-451145739135)

kontroles galima pasikeisti pradiniame meniu>options>controls

Žaidimo tikslas - kuo ilgiau išgyventi vis stiprėjančias ir gausėjančias gaujas priešų.