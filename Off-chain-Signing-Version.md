[Originally written 2018/11/14]

### Making it sexier with crypto

By using the same general model, but using a bit of crypto magic (modifying how the swap is verified), it is possible to enable:

- Enhanced privacy
- Instant, single transaction settlements
- Less gas consumption (?)
- Not waste gas on unused swaps
- Reduced lock-up time on unused swaps
- [TODO] Alice to retrieve her deposit (providing 100% trustless interactions)

From bob's point of view, by doing the set up and verification steps off-chain, he can increase privacy, save gas, have more liquidity, and have swaps be settled immediately once payment is received. Additionally, unresolved swaps (spam) are never published. 

From alice's point of view, after sending her LNBTC to bob, Alice can can expect to receive her RBTC in the next block.

The updated model uses a 'trusted price oracle' schema, described here: https://old.reddit.com/r/ethereum/comments/6qsjvb/digix_dev_update_31st_july_digixcore_20/?st=joehzv6w&sh=1fb11679

"rather than feeding an on-chain oracle, digix is just producing a "stream" of signed messages that anyone can then use when purchasing to set the price. The smart contract only needs to know what addresses it trusts to sign pricing data"

Essentially, Bob simply needs to sign a pre-commitement message to Alice saying "If you have preimage (X), you will get your RBTC", which Alice can then send to the contract, which will execute this faithfully.

### The Proposed Implementation

Here's a rough flow of the adapted version.

- Bob `0xB` creates a contract (`0xC`) that he deposits 10RBTC into. `0xC` will operate only when it consumes a **signed message** (typically by Bob). Note that this is different to a regular EVM transaction, where the sender of the transaction is usually considered the authority; in this case, it is the message signer.
- `0xC` has logic in place that guarantees certain limitations as to what bob can do, which will protect Alice, such as: "Can only spend 10% of his collateral per hour" and "Bob can never use the same preimage" and "Punish bob if he breaks these rules (by burning his collateral to the tune of double the bogus swap)"
- Alice pays bob a small fee to generate an LN invoice that lasts a few hours.
- Bob generates an invoice for the requested swap amount, extracts its hashed preimage, a creates a message that says: "[Alice], if you can prove you have the preimage to [this invoice], my [contract] will give you [X RBTC] - signed, bob".
- This invoice can last for however long or short as bob wishes (using LN's built in TTL), during which time, he is making sure to reserve this collateral for Alice. However, once payment has been made, there doesn't *have* to be a time limit for Alice to publish this to the chain (there probably should be).
- At this point, with the signed message in hand, Alice knows that as long as she pays the invoice before it's TTL runs out, she can then publish the message on-chain and retrieve those funds.
- The contract will obey any message **signed by bob**,
 as long as it follows these (or more) limitations, regardless of who has broadcast this signed message, so as long as Alice is in possession of the signed message + preimage, she is sure that she can receive her funds. It will also reward the sender of the message with some additional reward, to incentivise 'watchers'.
- Because of this, Bob is incentivised himself to publish the message as soon as Alice makes the payment, so in most cases, Alice doesn't do anything on-chain.
- Any number of swaps can be made in this manner, Bob can top-up the contract at any time.
- The contract has a "wind down" function, where bob can retrieve all (or part) of his collateral (equal to the maximum TTL of a swap, defined in the contract).

TODO: More strictly define these terms, and visualize the steps.

### Further Research

- What are the best 'magic numbers' to plug into the system (punishments and incentives).
- We can improve the deposit step by allowing Alice to retrieve her funds if bob disappears. What's the best schema for to returning the deposit to Alice (in RBTC), if she can prove Bob is trying to cheat her (some kind of time-lock step)?
- Security Ramifications of new implementation
- We should model the gas cost involved in implementing this model vs the previous model, but conveniently, recent updates to solidity have drastically reduced the expensive string-concatenation step of this process: https://ethereum.stackexchange.com/questions/729/how-to-concatenate-strings-in-solidity/56337#56337

### Issues

If bob wanted to hurt alice at the expense of his own bitcoin, this system cannot prevent that. For this reason, we'll ignore this version for now, although there may be potential workarounds, the previous version is good enough for the hackathon.