
Drupali esitlus/tutorial

Osa 1: Setup
1.	Mine lehele: www.apachefriends.org
2.	Tõmba alla XAMPP
3.	Installi
4.	Tõmba alla Drupal: https://www.drupal.org/project/drupal/releases/8.2.3
5.	Käivita XAMPP paneelis Apache ja MySQL
6.	Mine aadressile: http://127.0.0.1 et testida kas asi töötab
7.	Ava Phpmyadmin. Kui tekib problem et ta ei lase sind läbi mine config.inc.php faili kaustas “xampp/phpMyAdmin/config.inc.php” ja muuda see rida: 
8.	“$cfg['Servers'][$i]['auth_type'] = ''config;” asenda config “cookie”-ga.
9.	Tee xampp teenustele restart xampp paneelis
10.	Loo uus andmebaas phpMyAdminnis. Pane nimeks näiteks “drupal8”
11.	Kui on valmis pane phpMyAdmin kinni
12.	Kirjuta üle xampp failid minu Gittist
13.	Tee restart xampp teenustele
14.	Extracti Drupali folder xampp/htdocs kausta ja nimeta ümber “drupal”-iks
15.	Mine tagasi phpMyAdminni ja drupal8 andmebaasi all mine tabile “Privileges”. Lisame uue kasutaja
16.	Pane kasutaja nimeks: drupal ja parool: drupal
17.	Mine kausta “xampp\htdocs\drupal\sites\default” ja kopeeri fail “default.settings.php”. Tee tast koopia ja nimeta ümber “settings.php”
18.	Salvesta ja ava 127.0.0.1/drupal/install.php

Osa 2: Kaustade struktuur
1.	Paneme peale custom malli. Avame URLi: https://www.drupal.org/project/drupal8_zymphonies_theme
2.	Kopeerime faili URLi „Downloads“ sektsioonist:  
3.	Lähme admin paneeli, „Appearance“ tabi alla.
4.	Vajutame „Install new theme“ nuppule.
5.	Sisestame kopeeritud lingi vastavale väljale.
6.	Peale alla laadimist vajutame „Install newly added themes“
7.	Meie uus mall ilmub „Appearance“ tabi all „Uninstalled themes“ sektsioonisse. Vajutame „Install and set as default“ selle all.
8.	Avame meie projekti PHPstormis või muu redigeerijaga.
9.	Avame kausta themes > drupal8_zymphonies_theme. Kasutame seda kausta edaspidi et seletada Drupali eripärasusi.
Osa 3. YAML fail
1.	YML file on Drupal 8 edasiarendus .info failist mida võis näha eelmistes versioonides. Selle eesmärk on teavitada Drupali malli infost, nagu millised teegid on kasutuses, teema versioon, projekti nimi ja kõige tähtsam: regioonid mida Drupal renderdab sellel mallil. Näiteks: Ühes mallis võib olla selline regioon nagu „sidebar-menu“ ja teises võib see olla välja jäetud. See fail määrab kas me üldse näeme sellist regioone.
2.	Teine tähtis YML fail on „_theme.libraris.yml“ kus on defineeritud milliseid faile tuleb kasutada antud malliga. Näiteks, kui tahame tuua projekti sisse mõne uue javaskripti teegi, siis selle tuleb defineerida siin (Peale seda kui me oleme vastava faili lahti pakkinud „js“ kausta meie malli all)
3.	Lisame uue javaskripti faili. Tõmmake alla siit: http://johnpolacek.github.io/stacktable.js/
4.	Lisame „stacktable.js“ „js“ kausta
5.	Lisame „drupal8_zymphonies_theme_libraries.yml“ faili global-components > js alla “js/stacktable.js: {}”. Salvestame.
6.	Peale igat suurt muudatust (Uue faili lisamine, yml faili uuendus) tuleb teha cache’I puhastus. Drupalil on selle jaoks selline asi nagu “Drush console”, mille saab avada läbi Acquia keskkonna:
7.	 
8.	Jooksutame käsu „drush cache-rebuild“(Sellega võib minna umbes minut. Oodake!). Uuendame lehte ja vaatame kas meie stacktable.js fail on lisatud. NB! Kõik js failid on liidetud ühte faili, et säästa ruumi ja laadimisaega.
9.	Testime kas uus skript töötab. Alustuseks loome sisu lehe tabeliga.
10.	Loome uue Artikkli. Lähme „Content“ tabbi alla. Seal vajutame „Add content“. Ja tüübiks valime „Article“. Sisetage pealkiri ja sisusse kopeerige see html kood:  
11.	Lisame custom.js faili sellise rea: $(’#card-table’).stacktable();
12.	Kui ei tööta, tehke cache puhtaks eelnevalt mainitud käsuga.
Osa 4: Content Types & Views
1.	Enne Drupal kaheksat Views oli üks enim installeeritud mooduleid. Nüüd on ta osa tema core funktsionaalsusest. Seda kasutatakse et organiseerida ja sorteerida erinevat tüüpi sisu. Näiteks: Loome uue content type ehk sisutüübi. 
2.	Lähme „Structure“ alla ja valime „Content Types“. See näitab meile hetkelolevaid sisutüüpe. 
3.	Loome uue sisutüübi: Uudis. Savelstame ja jätkame.
4.	Uues aknas pole vaja midagi muuta. Jätkame. 
5.	Lähme tagasi „Content“ tabi alla ja loome oma uue sisutüübiga paar test andmet.
6.	Loome uue View. Structure > Views > Add view
7.	Paneme VIEW SETTINGS ALL: Show: Content of type: Uudis sorted by Newest first.
8.	PAGE SETTINGS all: Create a page.
9.	Nüüd loome uue menüü itemi, et näidata meie loodud sisu vastaval eraldi lehel. Lähme Structure > Menus. Me ei loo midagi uut, vaid muudame: Main navigation menüüd.
10.	„Add link“. Menu link title võib olla mistahes teile meeldib. Tähtis on panna Link vastavalt sellele mis oli meie View link. Link oleneb View pealkirjast. Näiteks minu View pealkiri oli „uudiste plokk“, seega link mida tuleb siia panna on „/uudiste-plokk“. Nüüd on meil eraldi lehel sorteeritud sisutüübid. 
