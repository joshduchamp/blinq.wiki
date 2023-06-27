# Blinq Class

The core class for performing collection manipulation in Blinq.

## Blinq Methods

* [my()](#my)
* [leftJoin(objMap, alias)](#leftjoin)
* [toList()](#tolist)
* [toStringSet(fieldName)](#tostringset)
* [toIdSet()](#toidset)
* [toIdSetOn(fieldName)](#toidseton)
* [toStringMapOn(fieldName)](#tostringmapon)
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

### toList()<a name="tolist"></a>
Returns the collection as a list.
#### signature
`global List<SObject> toList()`

### toStringSet(fieldName)<a name="tostringset"></a>
Returns a set of strings from the collection on the field specified in `fieldName`.
#### signature
`global Set<String> toStringSet(String fieldName)`
#### example
```apex
// Return a distinct set of account names
List<Account> accounts = [select Name from Account limit 100];
Set<String> accountNames = Blinq.my(accounts).toStringSet('Name');
```

### toIdSet()<a name="toidset"></a>
Returns a set of ids from the collection using the `Id` field.
#### signature
`global Set<Id> toIdSet()`
#### example
```apex
// Return a distinct set of contact ids
List<Contact> contacts = [select Id from Contact limit 100];
Set<Id> contactIds = Blinq.my(contacts).toIdSet();
```

### toIdSetOn(fieldName)<a name="toidseton"></a>
Returns a set of ids from the collection on the field specified in `fieldName`.
#### signature
`global Set<Id> toIdSetOn(String fieldName)`
#### example
```apex
// Return a distinct set of account ids for a list of contacts
List<Contact> contacts = [select AccountId from Contact limit 100];
Set<Id> accountIds = Blinq.my(contacts).toIdSetOn('AccountId');
```

### toStringMapOn(fieldName)<a name="tostringmapon"></a>
Returns a map from the collection with values from `fieldName` as the key.
#### signature
`global Map<String, SObject> toStringMapOn(String fieldName)`
#### example
```apex
// Return a map of contacts by an external id
List<Contact> contacts = [select External_Id__c from Contact limit 100];
Map<String, SObject> contactMap = Blinq.my(contacts).toStringMapOn('External_Id__c');
```
