```
User Model
  ID
  Username
  Pass_hash
  Email
  Name
    -F_name
    -L_name
  Role [admin | moderator | seller | buyer
  Skills 0{}?
  Status (ie.has the account been activated, banned, etc)
  Tags: {id, votes}
  
Posting Model
  ID
  Title
  Description
  Date
  Tags:[]
  User_ID
  Skill_IDs:[]
  Category:[]
  Active (ie.show if it should currently be displayed)

Category Model
  ID
  Shortname(for url purposes)
  Name
  Description
  Active
  
Property Model
  ID
  Type (ie.skills, sysytem configs)
  Key
  Value
  
Review Table
  ID
  Seller_ID
  Buyer_ID
  Title
  Description
  Active
  Posting_ID
  
Report Model
  ID 
  Seller_ID
  Buyer_ID
  Description
  Posting_ID
  Title
  Date
  Resolution
  Status
```