# Poll object

## Fields:

    'title'     : string

    'active'    : tinyint

    'anonymous' : tinyint

    'position'  : integer

    'type'      : string    - *Type of Poll

    'closed_at' : datetime 

    Available types of Poll:

    1. User can get only one Vote (like radio): `\\OrangeShadow\\Polls\\Types\\SingleVote`

    2. User can check some option (like checkbox) `\\OrangeShadow\\Polls\\Types\\MultiVote`

    3. User must specified order by priority `\\OrangeShadow\\Polls\\Types\\VariableVote`

    You can write your poll type extends from PollTypeAbstract 

## Methods:

    Get list of option
`options()` : _Illuminate\Database\Eloquent\Collection of  OrangeShadow\\Polls\\Option_

    Check is poll closed or not active
`isClosed()` : _boolean_

    Get options count 
`getOptionsCount()`: _integer_

    Get number of user who vote of poll
`getVoterCount()`: _integer_