### Supporting centralized exchanges while mitigating risk of theft

Here's just a dump from IRC, for future reference.

> The idea is to have the blockchain keep a most-recent snapshot of the balances of a provider, signed by the users.  When placing an order the user signs a "waiver" and gives it to the central provider.  The "waiver" basically defines the bounds on what my balance(es) can be after executing all or some of my orders.  E.g. if I deposited 100BTC into Bitstamp & only put an order to trade 1BTC, I should never end up with less than 99BTC.  This works better for coins that can handle multiple debt instruments like Ripple.  Anyways, the server periodically (e.g. daily) updates the network with a snapshot of all the "waivers".  Essentially it's offshoring transactions to a centralized server, like a sidechain with a non-public blockchain.  Users must not use an exchange that fails to update the main blockchain with an updated waiver from the user.  (Maybe there's a way to make this more automatic using zk-snarks or something).

> Signature aggregation might be important here to compress all those signatures.  For a central exchange with a million users, you'll need maybe 16MB to keep track of all the waivers for one instrument, minus the signatures.  The signatures would require 32MB or 64MB, but with signature aggregation this could be reduced to a constant number of bytes.

> I forgot to mention that, the service provider should have a public deposit address recognized in the blockchain as special.  Your first "waiver" is simply a transaction that sends money to this special address.

> So, with this and Ripple-style debt instruments, you can largely mitigate the risk of centralized exchanges while still allowing for centralized processing (e.g. matching).