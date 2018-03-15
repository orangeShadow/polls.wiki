## METHOD GET: /poll

Get List of polls

Query params for list filtering:
### QUERY
    id        : integer
    active    : tinyint
    anonymous : tinyint
    position  : integer
    title     : string
    closed_at : date
    closed_at_from:date
    closed_at_to: date

### RETURN JSON
```
{
  "current_page":1,
  "data":[
     {
       "id":1,
       "title":"Who is the best football player in the world?",
       "type":"OrangeShadow\\Polls\\Types\\SingleVote",
       "active":1,
       "anonymous":0,
       "position":1,
       "closed_at":null,
       "created_at":"2018-03-15 21:48:25",
       "updated_at":"2018-03-15 21:48:25"
     },...
  ],
  "first_page_url":"http:\/\/localhost\/pollpage=1",
  "from":1,
  "last_page":1,
  "last_page_url":"http:\/\/localhost\/poll?page=1",
  "next_page_url":null,
  "path":"http:\/\/localhost\/poll",
  "per_page":50,
  "prev_page_url":null,
  "to":2,
  "total":2
}
```

## METHOD POST: /poll 

Make a poll

### FORM-DATA PARAMS   
    active    : tinyint
    anonymous : tinyint
    position  : integer
    title*    : string
    type*     : string
    closed_at : date
    closed_at_from:date
    closed_at_to: date

field with * are required

### RETURN JSON
```
{
   "id":1,
   "title":"Who is the best football player in the world?",
   "type":"OrangeShadow\\Polls\\Types\\SingleVote",
   "active":1,
   "anonymous":0,
   "position":1,
   "closed_at":null,
   "created_at":"2018-03-15 21:48:25",
   "updated_at":"2018-03-15 21:48:25"
}
```

## METHOD GET: /poll/{id} 

Get a poll json

### RETURN JSON
```
{
   "id":1,
   "title":"Who is the best football player in the world?",
   "type":"OrangeShadow\\Polls\\Types\\SingleVote",
   "active":1,
   "anonymous":0,
   "position":1,
   "closed_at":null,
   "created_at":"2018-03-15 21:48:25",
   "updated_at":"2018-03-15 21:48:25"
}
```

## METHOD PUT: /poll/{id} 

Update a poll

### FORM-DATA PARAMS   
    active    : tinyint
    anonymous : tinyint
    position  : integer
    title*    : string
    type*     : string
    closed_at : date
    closed_at_from:date
    closed_at_to: date

field with * are required

### RETURN JSON
```
{
   "id":1,
   "title":"Who is the best football player in the world?",
   "type":"OrangeShadow\\Polls\\Types\\SingleVote",
   "active":1,
   "anonymous":0,
   "position":1,
   "closed_at":null,
   "created_at":"2018-03-15 21:48:25",
   "updated_at":"2018-03-15 21:48:25"
}
```

## METHOD DELETE: /poll/{id} 

Delete a poll

### RETURN JSON
```
{"success":true}
```