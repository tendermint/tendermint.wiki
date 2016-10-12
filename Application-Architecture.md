# Overview

This page is for developers looking to build a complete system with Tendermint.  It is assumed that you have read the wiki and understand the basic principles.  In particular, that you have read [[Application Developers]] on the TMSP <-> Validator Node connection and hopefully, also [played with a simple app connected to a tendermint](http://tendermint.com/guide/run-your-first-tmsp-application/).

However, a blockchain application is more than the consensus engine and the transaction logic (eg. smart contracts, business logic) as implemented in the TMSP app.  There are also (mobile, web, desktop) clients that will need to connect and make use of the app.  We will assume for now that you have a well designed transactions and database model, but maybe this will be the topic of another article.  This article is more interested in various ways of setting up the "plumbing" and connecting these pieces, and demonstrating some evolving best practices.

# Security

A very important aspect when constructing a blockchain is security.  The consensus model can be DoSed (no consensus possible) by corrupting 1/3 of the validators and exploited (writing arbitrary blocks) by corrupting 2/3 of the validators. So, while the security is not that of the "weakest link", you should take care that the "average link" is sufficiently hardened.

One big attack surface on the validators is the communication between the TMSP app and the tendermint core.  This should be highly protected. Ideally, the app and the core are running on the same machine, so no external agent can target the communication channel.  You can use unix sockets (with permissions preventing access from other users), or even compile the two apps into one binary if the TMSP app is also writen in go (@ebuchman says this is possible). If you are unable to do that due to language support, then TMSP app should bind a TCP connection to localhost (127.0.0.1), which is less efficient and secure, but still not reachable from outside.  If you must run the TMSP app and tendermint core on separate machines.  Make sure you have a secure communication channel (ssh tunnel?)

Now assuming, you have linked together your app and the core securely, you must also make sure no one can get on the machine it is hosted on.  At this point it is basic network security. Run on a secure operating system (SELinux?). Limit who has access to the machine (user accounts, but also where the physical machine is hosted).  Turn off all services except for ssh, which should only be accessible by some well-guarded public/private key pairs (no password). And maybe even firewall off access to the ports used by the validators, so only known validators can connect.

There was also a suggestion on slack from @jhon about compiling everything together with a unikernel for more security, such as [Mirage](https://mirage.io) or [UNIK](https://github.com/emc-advanced-dev/unik).

# Connecting your client to the blockchain

## Tendermint Core RPC

## Custom TMSP server

## Hybrid solutions