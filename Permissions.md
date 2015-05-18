Design goals:
- permissions for all basic chain actions
- native contracts for efficiency
- permissions over a set of administrative native contracts (snative)
- permissions for fine grained control of GenDoug (aka Kernel, Advisor, Gaurd, S, ... ?)

Every account on a chain has a set of BasePermissions:

```
Send - SendTx, CALL to non-contract account
Call - CallTx, CALL to a contract
CreateContract - CallTx to empty address, CREATE
CreateAccount - SendTx to non-existing account, CALL to non-existing account, (... ?)
Bond - BondTx, participate in the consensus
Root - Do anything (!)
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
  HasPermission(uint)
}
```

There are two main implementations of this interface:

```
// Permissions for every account determining basic interaction with chain
type BasePermissions struct{
  Value uint32
  Set uint32
}

// Permissions for administrative personnel with the same set of BasePermissions
// and arbitrary additional permissions on top. The admin also get a permission
// for each snative contract
type AdminPermissions struct{
  Base BasePermissions // [0, 32)
  SNative BasePermissions // [32, 64)
  Cert []uint32 // [64, inf)
  Set []uint32
}
```

We could use `common.BitArray` for simplicity at first, but there's probably no need for the thread safe overhead. 

Those with AdminPermissions are determined at genesis.json time, and can be updated in the life of the chain according to the rules of the GenDoug. 

Included in SNative are contracts for manipulating an accounts permissions, for adding/removing administrative permissions, ...

GenDoug can use the SNative permissions and the Cert permissions for finer grained control over a user's capabilities.








