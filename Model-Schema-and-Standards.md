## __General Mock Data Standards__
1. All Keys should be lower cased when usde in json
2. Multiple worded keys use underscore casing (ie. seller_id not sellerID)
3. All numeric mock IDs should be negative
4. All Objects in this file should reflect the json file name
  * ie Posting = posting.json or User = user.json
5. All Dates should be in MM/DD/YY format with no leading zeros (ie 4/16/16 not 04/16/16)
6. Double quotes should be used with all strings
***

## __Mock Data Standards__

### User Model
```
  Objects : Type
    ID : String
    Username : String
    Pass_hash : String
    Email : String
    Name : Object
      {first_name, last_name}
    Role : String of Enum[admin | moderator | student]
    Skills : Arraylist of Strings
    Status : String of Enum[active| banned| inactive | under_review]
    Tags: Arraylist of tag properties
    Active: Boolean - indicates if user postings are visible
  Used For:
    * Loading a profile for a user
```

### Posting Model
```
  Objects : Type
    ID : String
    Seller_ID : String
    Category_ID : String
    Title : String
    Description : String
    Image : String
    Date : String
    Tags: ArrayList of Strings
    Skill : String
    Active : Boolean
  Used For:
    * Loading all the posts
```

### Category Model
```
  Objects : Type
    ID : String
    Shortname : String
       (should be lowercased and a singular word; used for urls )
       ie. rides for Ride Sharing or handmade for Hand Made
    Name : String
    Description : String
    Active : Boolean
  Used For:
    * Loading the list of all categories
```

### Property Model
```
  Objects : Type
    ID : String
    Type : String of Enum [systemConfigs, etc]
    Key : String
    Value : String
  Used For:
    * Finding generic backend information from the DB
```  

### Review Model
```
  Objects : Type
    ID : String
    Seller_ID : String
    Buyer_ID : String
    Posting_ID : String
    Title : String
    Description : String
    Active : String of Enum[under_review | live | hidden]
    
  Used For:
   * Load all reviews for postings
```

### Report Model
```
  Objects : Type
    ID : String
    Seller_ID : String
    Buyer_ID : String
    Posting_ID : String
    Description : String
    Title : String
    Date : String
    Resolution : String
    Status: String of Enum[under_review | complete]
  Used For:
    * Load all reports for postings
```