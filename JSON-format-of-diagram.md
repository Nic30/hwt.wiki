##  Root
```javascript
{
  'name': 'str',
  'nets' : [],
  'nodes':[]
}
```
## PortReference
```javascript
{
  "id" : 0,       //id of node
  "portIndex" : 0 //port index of port in node (input/output can be derived from usage)
}
```

## Net
```javascript
{ 
  "source" : PortReference,
  "targets" : [] // array of PortReference 
}
```

# Port
```javascript
{
  "name" :"str"
}
```

# Node
```javascript
{
   "id" : 0, // unique id of node
   "name" : "str",
   "isExternalPort" : true, // optional, means that node is rendered as external port
   "direction" : "IN", // can be "IN" or "OUT"
   "inputs" : [], // array of Port
   "outputs" : [] // array of Port
}
```
