## hls/connections

Schematic editor for hdl objects.

Usual usage:
* VHDL/Verilog editing and visualization.
* Prototyping 

### Main parts

(in static/hls/connections/)
* app.js - main file of js aplication, main kontroler in AngularJS 
* component_diagram_objects.js - functions for drawing of basic elements of diagram
* component_diagram.js - Main "class" of diagram
* component2columns.js - Module for automatic resolving positions of componets in diagram. 
* dataprocessiong.js   - utils, conversion and check of internal data formats
* net_router.js        - "class" which is generating connection paths in diagram
* routing_node_container.js - helper "class" used in NetRouter. It's purpose is resolve routing nodes and simplify routing process.
* tests.js             - tests written in mocha/chai

* [[JSON format of diagram]]


### hls/gantt
Gant graph visualizations, used for displaying meta data from HLS 
