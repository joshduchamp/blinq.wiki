# BlinqFilter Class
This class is used to create a condition to filter a collection on. The class is instantiated from the Blinq `filterOn(fieldName)` method.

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


// get opportunities where the amount increase
List<Opportunity> filtered = Blinq.my(opportunities)
  .leftJoin(oldOpportunityMap, 'old)
```

```