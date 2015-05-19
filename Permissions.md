Design goals:
- permissions for all basic chain actions
- native contracts for efficiency
- permissions over a set of administrative native contracts (snative)
- permissions for fine grained control of GenDoug (aka Kernel, Advisor, Gaurd, S, ... ?)

Every account on a chain has a set of BasePermissions:

```
type PermFlag uint16
PermRoot PermFlag = 1 << iota # Do anything (!)
PermSend             # SendTx, CALL to non-contract account
PermCall             # CallTx, CALL to a contract
PermCreateContract   # CallTx to empty address, CREATE
PermCreateAccount    # SendTx to non-existing account, CALL to non-existing account, (... ?)
PermBond             # BondTx, participate in the consensus
```

Root gives you every permission - it should only be used for development and for initializing a production chain. 

As a side note, notice that since all permission checks are done on transactions in the consensus, bonded validators have a final say on what happens. 

The `genesis.json` specifies some initial accounts, along with their permissions. It also specifies the "global permissions", which are stored in account with address 0x00000000000000000000, and which are given by default to new accounts.

Each account exposes a permissions interface:

```
type Account struct{
  ...
  Permissions Permissions 
}

type Permissions interface{
  HasPermission(PermFlag)
  HasRole(string)
}
```

There are two main implementations of this interface:

```
// Permissions for every account determining basic interaction with chain
type BasePermissions struct{
  Flags uint16
  // IsSet uint16  Half the bits are reserved
}

BasePermissions by itself has no roles.

// Permissions for administrative personnel with the same set of BasePermissions
// and arbitrary additional permissions on top.
type AdminPermissions struct{
  BasePermissions
  Roles []string
}
```

Those with AdminPermissions are determined at genesis.json time, and can be updated in the life of the chain according to the rules of the GenDoug. 

Included in SNative are contracts for manipulating an accounts permissions, for adding/removing administrative permissions, ...

GenDoug can use the SNative permissions and the Cert permissions for finer grained control over a user's capabilities.








