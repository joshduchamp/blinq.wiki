# Blinq Class

The core class for performing collection manipulation in Blinq.

## Blinq Methods

* [my()](#my)
* [leftJoin(objMap, alias)](#leftjoin)
* [toList()](#tolist)
* [toStringSetOn(fieldName)](#tostringseton)
* [toIdSet()](#toidset)
* [toIdSetOn(fieldName)](#toidseton)
* [toStringMapOn(fieldName)](#tostringmapon)
* [toStringMapListOn(fieldName)](#tostringmapliston)
* [toIdMap()](#toidmap)
* [toIdMapOn(fieldName)](#toidmapon)
* [toIdMapListOn(fieldName)](#toidmapliston)
* [filterOn(fieldName)](#filteron)
* [any()](#any)
* [all()](#all)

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

### toStringSetOn(fieldName)<a name="tostringseton"></a>
Returns a set of strings from the collection on the field specified in `fieldName`.
#### signature
`global Set<String> toStringSetOn(String fieldName)`
#### example
```apex
// Return a distinct set of account names
List<Contact> contacts = [select Account.Name from Contact limit 100];
Set<String> accountNames = Blinq.my(contacts).toStringSetOn('Account.Name');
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

### toStringMapListOn(fieldName)<a name="tostringmapliston"></a>
Returns a map from the collection with a list of values for each key of `fieldName`.
#### signature
`global Map<String, List<SObject>> toStringMapListOn(String fieldName)`
#### example
```apex
// Group contacts by last name
List<Contact> contacts = [select LastName from Contact limit 100];
Map<String, SObject> contactsByLastName = Blinq.my(contacts).toStringMapListOn('LastName');
```

### toIdMap()<a name="toidmap"></a>
Returns a map of collection with `Id` as the key.
#### signature
`global Map<Id, SObject> toIdMap()`
#### example
```apex
// get contacts map from an account's contacts
List<Account> accounts = [select Id, (Select Id from Contacts) from Account where Name = 'ACME' limit 1];
Map<Id, SObject> contactMap = Blinq.my(accounts[0].Contacts).toIdMap();
```

### toIdMapOn(fieldName)<a name="toidmapon"></a>
Returns a map of collection with `fieldName` as the key, where `fieldName` is an `Id` field. If there are multiple records in the collection with the same id then the assignment is arbitrary.
#### signature
`global Map<Id, SObject> toIdMapOn(String fieldName)`
#### example
```apex
// Returns a map of contacts by a custom `Spouse__c` field.
List<Contact> contacts = [select Id, Spouse__c from Contact limit 100];
Map<Id, SObject> countMapBySpouse = Blinq.my(contacts).toIdMapOn('Spouse__c');
```

### toIdMapListOn(fieldName)<a name="toidmapliston"></a>
Returns a map from the collection with a list of values for each key of `fieldName`, where `fieldName` is of type `Id`.
#### signature
`global Map<Id, List<SObject>> toIdMapListOn(String fieldName)`
#### example
```apex
// Group contacts by account id
List<Contact> contacts = [select AccountId from Contact limit 100];
Map<Id, List<SObject>> contactsByAccountId = Blinq.my(contacts).toIdMapListOn('AccountId');
```

### filterOn(fieldName)<a name="filteron"></a>
Filters the collection by some condition on fieldName. See BlinqFilter for more information.
#### signature
`global BlinqFilter filterOn(String fieldName)`
#### return value
Type: BlinqFilter
#### example
```apex
// filter for closed cases
List<Case> caseList = [select IsClosed from Case limit 100];
List<Case> closedCases = Blinq.my(caseList).filterOn('IsClosed').equals(true).toList();
```

### any()<a name="any"></a>
If multiple filters are applied then the filtered collection will include records where any one of the conditions are met (e.g., 1 OR 2 OR 3).
#### signature
`global Blinq any()`
#### example
```apex
trigger ContactTrigger on Contact(after update) {

  // filter contacts on first OR last name changing
  List<Contact> newContacts = (List<Contact>)Trigger.new;
  Map<Id,Contact> oldContactMap = (Map<Id,Contact>)Trigger.oldMap;
  Blinq.my(newContacts)
    .leftJoin(oldContactMap, 'old')
    .filterOn('LastName').notEquals('old', 'LastName')
    .filterOn('FirstName').notEquals('old', 'FirstName')
    .any()
    .toList();
}
```

### all()<a name="all"></a>
If multiple filters are applied then the filtered collection will only include records where all of the conditions are met (e.g., 1 AND 2 AND 3).
#### signature
`global Blinq all()`
#### example
```apex
trigger ContactTrigger on Contact(after update) {

  // filter contacts on first AND last name changing
  List<Contact> newContacts = (List<Contact>)Trigger.new;
  Map<Id,Contact> oldContactMap = (Map<Id,Contact>)Trigger.oldMap;
  Blinq.my(newContacts)
    .leftJoin(oldContactMap, 'old')
    .filterOn('LastName').notEquals('old', 'LastName')
    .filterOn('FirstName').notEquals('old', 'FirstName')
    .all()
    .toList();
}
```