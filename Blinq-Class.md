# Blinq Class

The core class for performing collection manipulation in Blinq.

## Blinq Methods

* [my()](#my)
* [leftJoin(objMap, alias)](#leftjoin)
* toList()
* toStringSet(fieldName)
* toIdSet()
* toIdSetOn(fieldName)
* toStringMapOn(fieldName)
* toStringMapListOn(fieldName)
* toIdMap()
* toIdMapOn(fieldName)
* toIdMapListOn(fieldName)
* filterOn(fieldName)
* any()
* all()

### my(collection)<a name="my"></a>
Returns an instance of Blinq for collection.
#### signature
`global static Blinq my(List<SObject> collection)`

### leftJoin(objMap, alias)<a name="leftjoin"></a>
Performs a left join from `objMap` to `my(collection)` on `collection.Id` equaling the map key. `alias` is used for referencing `objMap` in other methods.
#### signature
`global Blinq leftJoin(Map<Id,SObject> objMap, String alias)`
#### example
```apex 
trigger ContactTrigger on Contact(after update) {

  // return a list of contact where last name was updated
  List<Contact> newContacts = (List<Contact>)Trigger.new;
  Map<Id,Contact> oldContactMap = (Map<Id,Contact>)Trigger.oldMap;
  Blinq.my(newContacts)
    .leftJoin(oldContactMap, 'old')
    .filterOn('LastName').notEquals('old', 'LastName')
    .toList();
}
```

