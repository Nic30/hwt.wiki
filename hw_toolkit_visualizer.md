### hls/connections
Editor schemat tvořený v rámci ITU 2015/2016.
Typické použití:
* Editace VHDL souborů, schémat v json a python reprezentaci.
* Vizualizace produktů syntetizátoru z vhdl_toolkit 
* Práce s black box komponentami, předgenerovávání vhdl souborů a podobně.

Hlavní části:
(v static/hls/connections/)
* app.js - hlavní modul aplikace obsahuje především hlavní kontroller angularu 
* component_diagram_objects.js - funkce pro vykreslování základních objektů v grafu
* component_diagram.js - hlavní "třída" diagramu
* component2columns.js - modul pro zarovnáváni komponet podle jejích spojů a typu
* dataprocessiong.js   - pomocné funkce pro převod a kontrolu vnitřních reprezentací dat
* net_router.js        - "třída" která generuje vlastní cesty pojů ve grafu
* routing_node_container.js - pomocná "třída" se kterou pracuje NetRouter jejím účelem je naplánovat routovací uzly a zjednodušit tak vlastní routování.
* tests.js             - testy v mocha/chai

* [[JSON format of diagram]]


### hls/gantt
Aplikace znázorňující souslednost událostí v čase a závislosti mezi nimi.
