Every account has a set of 4 base chain operation permissions Call, Send, Create, Bond, and Root. Each of these permissions will also have a global value and each account will have a flag to indicate if said account receives said global permission.

(Alternatively, each account has a pair of bits per permission which indicate the following:
0 - Account's perm value is false
1 - Account's perm value is True
2 - Account receives global value for perm
3 - Unused (should not be this value)
)

In addition to these base permissions, There are a number of additional permissions:

Chain modification and control is accessed through Native contracts.

Each Native contract should have an associated "Native Contract Permission" stored with the account which controls access to that NC (Native Contract - getting lazy). The format of the Native contract permission should be identical to the base chain permissions described above.

In order to access each NC and perform its action the caller must have either the correct NC perm or the Root base permission.


## Native Contracts we need (names subject to bettering):

**getPermValue(permname, account)**  
Returns: the permission value for the provided account, permname pair  
Default global NC perm value (GPV): True (Everyone should be able to access this perm by default as it is informational only)  

**setPermValue(permname, account, value)** - Sets permission value for account for permission permname.  
Returns: 0 - Failure (lack of permissions, perm doesn't exist etc) 1 - permission successfully set  
Default GPV: False  

**setPermGlobalValue(permname, value)** - Sets global value for permission permname   
Returns: 0 - Failure to complete, 1 - Successfully set  
Default GPV: False  

---------
If general "dynamic" perm creation allowed the above should work for those as well as the following

**addPerm(permname)** - Creates new "dynamic" perm  
Returns: 0 - Failure, 1 -  Success  
Default GPV: False  

**rmPerm(permname)** - Removes a "dynamic" perm (Optional)  
Returns: 0 - Failure, 1 -  Success  
Default GPV: False  

----------
Others

If we are building this lovely framework for secure access to chain properties we might as well expose some other core abilities right?

for example:

**deleteStake(account)** - Remove all stake (balance? not sure about the proper term) owned by account (adjust total stake accordingly)  

**setStake(account)** - allows setting to an arbitrary value.  

etc. Not sure there are that many more. But anything that someone might want to control the in course of administrating their chain should be considered for addition to this list. also any informational aspects not normally accessible through vm opcodes.