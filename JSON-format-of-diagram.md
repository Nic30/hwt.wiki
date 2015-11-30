###  Root
```javascript
{
  'name': 'str',
  'nets' : [],
  'nodes':[]
}
```
### PortReference
```javascript
{
  "id" : 0,       //id of node
  "portIndex" : 0 //port index of port in node (input/output can be derived from usage)
}
```

### Net
```javascript
{ 
  "name" : 'str', // optional
  "source" : PortReference,
  "targets" : [] // array of PortReference 
}
```

### Port
```javascript
{
  "name" :"str"
}
```

### PositionInfo
```javascript
{
  'x': 0,
  'y': 0
}
```

### NodeType
```javascript
{
  "name" : 'str', // can be blackbox, vhdl or unit
  "file" : 'path' // relative to this file
}
```

### Node
```javascript
{
   "id" : 0, // unique id of node
   "name" : "str",
   "type" : NodeType,
   "fixedPosition" : PositionInfo, //optional, while rendering x will be rounded to column
   "isExternalPort" : true, // optional, means that node is rendered as external port
   "direction" : "IN", // can be "IN" or "OUT"
   "inputs" : [], // array of Port
   "outputs" : [] // array of Port
}
```
