# BlinqFilter Class
This class is used to create a condition to filter a collection on. The class is instantiated from the Blinq `filterOn(fieldName)` method.

The methods come in 2 formats. One format is to compare a value in the collection with a specific value. Such as checking if an status equals "In Progress". The other format is to compare a value with another value in another collection. This requires joining to another collection with the `leftJoin(objMap, alias)` method, and referencing the `alias` when doing condition logic. For example, checking if the last name of a contact changed by comparing the new value with the old value.

## Example Usage

```apex
// get contacts with an email AND active
List<Contact> filtered = Blinq.my(contacts)
  .filterOn('Email').notEquals(null)
  .filterOn('Active__c').equals(true)
  .all()
  .toList();

// get contacts created in the last 30 days OR without an account
List<Contact> filtered = Blinq.my(contacts)
  .filterOn('CreatedDate').greaterThan(Datetime.now().addDays(-30))
  .filterOn('AccountId').equals(null)
  .any()
  .toList();


// get opportunities where the amount increased
List<Opportunity> filtered = Blinq.my(opportunities)
  .leftJoin(oldOpportunityMap, 'old)
  .filterOn('Amount').greaterThan('old', 'Amount')
  .toList();
```

##BlinqFilter Methods

### equals(value)
#### signature
`global Blinq equals(Object value)`

### equals(alias, fieldName)
#### signature
`global Blinq equals(String alias, String fieldName)`

### notEquals(value)
#### signature
`global Blinq notEquals(Object value)`

### notEquals(alias, fieldName)
#### signature
`global Blinq notEquals(String alias, String fieldName)`

### greaterThan(value)
#### signature
`global Blinq greaterThan(Object value)`

### greaterThan(alias, fieldName)
#### signature
`global Blinq greaterThan(String alias, String fieldName)`

### greaterThanOrEqualTo(value)
#### signature
`global Blinq greaterThanOrEqualTo(Object value)`

### greaterThanOrEqualTo(alias, fieldName)
#### signature
`global Blinq greaterThanOrEqualTo(String alias, String fieldName)`

### lessThan(value)
#### signature
`global Blinq lessThan(Object value)`

### lessThan(alias, fieldName)
#### signature
`global Blinq lessThan(String alias, String fieldName)`

### lessThanOrEqualTo(value)
#### signature
`global Blinq lessThanOrEqualTo(Object value)`

### lessThanOrEqualTo(alias, fieldName)
#### signature
`global Blinq lessThanOrEqualTo(String alias, String fieldName)`