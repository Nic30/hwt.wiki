Michal: 
* connection to next left boundary of component to allow router
 make more straight line for long nets
  * component dragging
* sidebar
1. zakotviť nalavo
2. premyslieť ako to bude fungovať spolu s component edit dialogom
  * vyhledavac + preview pro pridavani komponent


Zuzana:
* výběr komponenty, kterou chci přidat (i vymyslet) 
  můj návrh je:
  kliknu na přidat otevře se mi na boku panel(done...) ve kterem bude prohlížeč souborů a někde budu mit okýnko s náhledem jak vypada dana komponenta, když ten soubor přetáhnu vpravo (do diagramu) tak se mi tam vloží
    1. Súvisí s add component (template)
    2. vyhledávání, náhled při táhnutí atd. není potřeba řešit teď. 
* File browser 
  1. export
  2. **nazov aktualne otvoreneho suboru**
  3. rýchla skratka pri save
* find way how to allow temporary disable zoom/moving to allow copy of the text 
* Selections style 
 javaskriptova funkce ktera snizi jas a
 kontrast vsech objektu v svg (vse zasedne, a pak dalsi ukol bude pouzit to se
 zvyraznovanim...)

Marek:
* fix multiple delete
* **clikhandlers.js cleanup**
  * diagram editor přida do api metody: onComponentClick(component, componentElm), onNetClick(net), onPortClick(portItem, portItemElm, component, componentElm)
  * onPortClick muze ziskat component pomoci d3.select(this).node().parentNode.__data__ 
* select with rectangle (have a look at [[Užitočné odkazy]])
* **Menu shortcuts**
* rework connections/templates/menu.html/ (repeat)
* component edit dialog rework duplicate code
* add/delete component 
   1. filebrowser integration, templates
   2. **auto-generate component ID**
   4. Cancel
   6. Create, edit component data validation 
* add/edit/delete/link externých portov 
* **Quickconnect construct external port (shortcut)**,
predstava je takova ze kdyz se klikne na sit tak se jakoby nalinkuje na
kurzor a kde se klikne tam se pripoji (i vickrat za sebou), zrusi se to pres
ESC a pri kliknuti a drzeni napr ctrl se misto pripojeni vytvori externi port

Všetci:
 * **JSON format**
 * Stranka s demy
 * sidebar object map
 * compnent add ikonky v poliach
http://www.w3schools.com/bootstrap/tryit.asp?filename=trybs_form_horizontal_all&stacked=h