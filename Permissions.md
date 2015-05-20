Design goals:
- permissions for all basic chain actions
- native contracts for efficiency
- permissions over a set of administrative native contracts (snative)
- permissions for fine grained control of GenDoug (aka Kernel, Advisor, Gaurd, S, ... ?)

Every account on a chain has a set of BasePermissions:

```
type PermFlag uint64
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

Each account exposes a permission struct:

```
type Account struct{
  ...
  Permissions *AccountPermissions 
}
```

Account Permissions consists of Base permissions (which cover basic interaction with the chain and the native contracts) and a set of Roles.

```
// Permissions for every account determining basic interaction with chain
type BasePermissions struct{
  Flags uint64
  SetBit uint64 // unset bits default to global values
}

BasePermissions by itself has no roles.

// Permissions for administrative personnel with the same set of BasePermissions
// and arbitrary additional permissions on top.
type AccountPermissions struct{
  BasePermissions
  Roles []string
}
```

It is assumed that the first 32 bits of the BasePermissions are for base chain permissions (Send, Call, etc.) while the second 32 bits are permissions for the SNative contracts.








