### WaveForge

***
### Kūrėjai
Projekto autoriai Kauno Technologijos Universiteto, Informatikos, IF-2/2 grupės studentai: Vytautas Barvainis, Mantas Gustaitis, Justinas Belskis, Matas Jokubas Tamašauskas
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

„CharacterBody2D“ skriptas valdo žaidėjo veiksmus. Jame apibrėžiamas žaidėjo kovojimo įrankiai, judėjimo, išvenginėjimo bei plaukimo mechanikos, resursų inventoriaus valdymas ir sąveika su žaidimo žemėlapio plytelėmis.

„TileMap“ skriptas tvarko žaidimo žemėlapio generavimą ir manipuliavimą. Jame yra funkcijos aplinkos generavimui, resursų paskirstymui, plytelių savybių nustatymui ir plytelių sunaikinimui.


***
### Testavimas





***
### Vartotojo dokumentacija
Parsisiuntus is GitHub projekto versija, atsidaryti jį per "Godot" variklį. Patį žaidimą paleisti spaudžiant "f5" klavišą arba šitą rodyklę.
![image](https://github.com/mixeriss/Debugeriai/assets/81439637/b642d6f0-7b3e-490a-bfb6-c7cb636516d9)

Pasileidus žaidimą turėtu būti matomas toksai ekranas
![image](https://github.com/mixeriss/Debugeriai/assets/81439637/83e26049-f13c-41c7-98c6-7f9eede0ac14)
 
Paspaudus mygtuka "Start", paskui "Host" jūs 