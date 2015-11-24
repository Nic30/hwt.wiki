Michal: 
* connection to next left boundary of component to allow router
 make more straight line for long nets
* posunut grapf pri sidebar
* error hlášky server-side

Zuzana:
* **výběr komponenty, kterou chci přidat** (i vymyslet) 
  * můj návrh je:
    * kliknu na přidat otevře se mi na boku panel(done...) ve kterem bude prohlížeč souborů a někde budu mit okýnko s náhledem jak vypada dana komponenta, když ten soubor přetáhnu vpravo (do diagramu) tak se mi tam vloží
    * vyhledávání, náhled při táhnutí atd. není potřeba řešit teď. 
* find way how to allow temporary disable zoom/moving to allow copy of the text 
* javaskriptova funkce ktera snizi jas a
 kontrast vsech objektu v svg (vse zasedne, a pak dalsi ukol bude pouzit to se
 zvyraznovanim...)

Marek:
* multi-select with rectangle
* zjistit co je to ng-repeat a jak se to používá vyzkoušet si na connections.html/#dropdown/ul/li
* **component edit dialog**
  * prozatim formulář, který bude mit jmeno a dva sloupce na vstup a vytup a tam se bude dat přidat prvek ktery pro zatim bude jen jmeno
  * neboli 2x http://angular-ui.github.io/ui-grid/  (Basic Example) a http://www.w3schools.com/angular/angular_forms.asp
* add/delete component (prozatim jen predpripraveny json, nebo
 tak neco bude potreba integrace s filebrowserem)
  * nets a nodes jsou dostupne přes $scope. ... v nich je potřeba provest změnu a zavolat $scope.redraw()  
  * editace je jednoducha věc, udělat to tak, aby to vypadalo a neposkakovalo jak divé bude problem, to ale řešit zatím nemusíš.
* add/delete connection /construct external port (shortcut),
* predstava je takova ze kdyz se klikne na sit tak se jakoby nalinkuje na
* kurzor a kde se klikne tam se pripoji (i vickrat za sebou), zrusi se to pres
* ESC a pri kliknuti a drzeni napr ctrl se misto pripojeni vytvori externi port

Všetci:
 * [TODO] Stranka s demy
 * [TODO] sidebar object map