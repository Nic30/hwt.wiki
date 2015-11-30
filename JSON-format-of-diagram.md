##  root
```javascript
{
  'name': 'str',
  'nets' : [],
  'nodes':[]
}
```
## portReference
```javascript
{
  "id" : 0,       //id of node
  "portIndex" : 0 //port index of port in node (input/output can be derived from usage)
}
```

## net
```javascript
{ 
  "source" : portReference,
  "targets" : [] // array of portReference 
}
```

# port
```javascript
{
  "name" :"str"
}
```

# node
```javascript
{
   "id" : 0, // unique id of node
   "name" : "str",
   "isExternalPort" : true, // optional, meas that node is rendered as external port
   "direction" : "IN", // can be "IN" or "OUT"
   "inputs" : [], // array of port
   "outputs" : [] // array of port
}
```
