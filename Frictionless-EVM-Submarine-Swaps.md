[Originally written 2018/11/13]

*Note, this document was written before hackathon and actual implementation differs*

This document will briefly go over our research journey so far and proposed implementation.

Two users, Alice and Bob, wish to make a trade. Alice has LNBTC (Lightning Network BTC), and Bob has RBTC (Rootstock Bitcoin).

To enable this trade in without any third party escrows, a system is proposed that enables them to swap atomically.

## Submarine Swaps

A submarine swaps is similar to an on-chain atomic swap, but uses the lightning network as one of the parties; allowing for LNBTC <-> BTC atomic swaps.

https://blockonomi.com/submarine-swaps/

Limitations: does not work with EVM chains.

## EVM Submarine Swaps 

Research uncovered an EVM-compatible submarine swap implementation created by Jason Wong, which does on-chain verification; it validates a `paymentHash` (the hash of `preImage`) to prove that a payment invoice has been paid.

https://medium.com/@jason.hcwong/atomic-on-chain-ltc-to-off-chain-btc-swap-811565f86166

https://rinkeby.etherscan.io/address/0x3427f002e69500189b4c6c11dca68b9447f98ad3#code

Limitations: Requires both users to have ETH (or RBTC).

## Frictionlessness EVM Submarine Swaps

A big win for the system would be to enable Alice to get RBTC without already having RBTC; to receive RBTC by simply sending LNBTC to Bob. 

An implementation that enabled this was discussed in detail, and [outlined here](https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=RSK_LN.xml#R7VvbkqM2EP0aV5KH3QLEzY9j7yapyiY1NU4lm0cZZFu1AjlCvuXrI4HARpIzHhfYniLzMAONLnBOq0%2B3YEZgmu1%2FYnC9%2BpWmiIw8J92PwKeR57mO64s%2F0nJQFt9xK8uS4VTZjoYZ%2FgfVXZV1g1NUtBpySgnH67YxoXmOEt6yQcbort1sQUl71jVcIsMwSyAxrX%2FilK8qaxw4R%2FvPCC9X9cyuo67MYfJtyegmV%2FONPLAof6rLGazHUu2LFUzp7sQEPo%2FAlFHKq6NsP0VEglvDVvX78czV5r4ZyvklHbyqwxaSjXr0J4ITpG6OH2pAxH2u5eEmI08Jp2wEJlvEOBaQfYFzRJ5pgTmmuWgyp5zTTDQg8sKkAWRKiez36QjJcQwx6VL25XQtrCueEXHiikO64QTnaNrw7AjjguZc%2BYwb1ufqXhUCcmC0PwuK20AtfBjRDHF2EE1UB6%2Fm%2BaCd746%2BAJRpdeIGobJB5X3LZuQjA%2BJAkWAnBBiETOh82HQEd6SjDkjmAnFWYlzPIXK%2BHOdLeT%2BQEMTLGxP35TmT36cGcwIG3sa04Ix%2BQzUdOc2RxBATopmgIiURsCFmYSvDaSqnmexWmKPZGiZyzp0I0cJWco5SC2W%2BRpnXAWXi52PQJs0xSYsDkzSvC9LMqFYuIkXZy3B5CfzXWfEtS6kTVszQZrDQRsOG1wlBOlhd%2BK3TxgdYQo3r9RVrfDPWZAIQEVFCmMmHz%2BeF%2FPMkDER665y14Av%2F3si8oQTmQ1EiI5qKbGy9L%2BGpr4ujJW8Ae%2FhF0AWvrqPxCkxe3b4cPzB5TVOGChmMvpfR6IcBMxG7N2QifD0EoTx9khWEhJDAosBJmwe0x%2FzryfFfEishdufQQqlRamhYienphiV1K2DH7wSfwAJPbWOIQI637SltmKkZnimWAeYcPX6swV7dqup1WlhoAwWhzrM2EIdsibgxUElh89iXsRo9vrAEmrD4wCIswJIPdSIssQHQl98%2Bygb5llbJ7IJKKVnK%2FGgokSjQXd23UdJXJBoblLzMfpHIC2gg3zCzBB8OEWFkIcLthwjPLPCulgSnL0mIHkkSAj0kXSoJXqjz3Jsk1E%2F5yJJg4OresNao8XjkTOgcfvdx%2B9DvKBMK9IE6dHuzxP4DMbyQqDVFZPVbWJ7h4TQHGIrcNCG%2F5sOWijk96b5n1viPH5jGtwxMZrH8ghIk1nFRJ6hNzfz%2FJsgbHT%2FSNmVDi%2BT0tSnrdVF752LSr6cnXWhOFX9P1%2Be9NEeXilAH%2FtpUK4z605x3WH2H8S0jmll9v93xe64wvIeqMGLnWreP2wNFbn9ubxbwM8GiDCd70WYwoqIX72F8w531OnN7dWOrfo%2FiWF6lDJWpyFZv9sbUOyzIo%2FCGKgHMgrysz9ruetavB%2BTHBk1WMe9puxBc8BL73vsm4KH2TeLxlWKuJ8ORPlB3Yg7eQVWu57DxLT9NAGZVfrXb95XDgruWbrrbj699cepF2vrp78UpMEvyF7RFULZZM%2FQBZ%2FIz2cEIi54gxdEtEySzjJ4SiDMp9eK55bbXpqg%2BM6y%2BX1N7YbCsOc6zde%2BwZawL225rb2HLLL0ndP6dxO0glqPENE%2FIkFzcibUtwLFNRupP9Tp3crNo%2Fi8ZUZimsFiVoLjnvTV8g2zcSyJ87cWD6%2BjbE5dqhD6S19krJXF6%2FOeDqvnxXzzA538B).

### Overview

The process can be defined by the following main stages;

1. Deployment
1. Deposit (for spam prevention)
1. Swap Creation
1. Payment
1. Redemption

As well as handling Time Lock Expiry & Withdrawal (to allow Bob to withdraw his unused or expired funds from the contract if desired).

### Main System Lifecycle

We assume that Alice has access to a LN Light Client (such as Eclair) and has generated a RSK address (`0xA`) via the web ui (see below). We assume that Bob has installed the web service (see below), and has also generated an RSK address (`0xB`).

1. Registry contract (`0xR`) is deployed by LNCM, it:
	- Allows anyone to publish a specific version of the swap contract with them as the owner
	- Lists created contracts and stats about them
1. Bob invokes a method on `0xR`, which deploys his swap contract (`0xS`), he advertises:
	- Minimum Amount
	- Exchange Rate
	- Time Lock
	- His Web Service URL
1. Bob deposits funds into `0xS`
1. Alice finds `0xS` via the registry and connects to his web service (within the UI)
1. Alice requests a deposit invoice from Bob, to reserve a swap of `amount`
1. Bob returns Alice an LN `deposit invoice` and a JSON payload containing signed information from `0xB`:
	- A hash of the `deposit invoice`, to prove his identity to Alice
	- The details of the transaction he intends publish to `0xS`, for Alice to confirm pricing
1. Alice pays the `deposit invoice`
1. Bob generates the `payment invoice` and notes it's (importantly, unique) `preImageHash`
1. Bob invokes a method on his `0xS` that:
	- Returns Bob a `txId`
	- Can only be called by `0xB`
	- Ensures `preImageHash` has not been used before
	- If `0xA` doesn't have enough gas to redeem, sends a small amount of RBTC to `0xA`
	- Sets up a new swap with `0xA` for `amount` using `preImageHash`. The swap will:
	- Only pay out to `0xA` if the `preImage` is passed to it (it will hash it and check against the `preImageHash`)
	- Lock bob's funds up for a pre-defined lock period, and unlock the funds thereafter (if the swap does not go through)
	- Rewards anyone who publishes the `preImage` with a small fee
	- Updates some public statistics for `0xC`
1. Bob sends Alice a JSON payload containing the following signed information:
	- `txId`
	- Lightning Invoice
1. Alice waits for `txId` to be mined, then verifies that the `preImageHash` matches the `payment invoice`
1. Alice pays the `payment invoice`, revealing the `preImage`
1. To complete the swap, the following outcomes are possible
	- In 99% of cases, Bob, knowing that Alice now has the `preImage`, is incentivised to publish the `preImage` himself and complete the transaction, and is rewarded with a fee
	- Should for whatever reason Bob decides to not publish the redemption transaction himself (although he is incentivised to do so), Alice has enough gas to do this herself (or get anyone else on the network to do it on her behalf, see 'questions to answer' below).
1. Once the `preImage` is consumed by `0xC`, it send Alice her RBTC

Additionally, Bob has the option at any time to top up or sweep `0xC` of any unlocked funds.

### Interfaces & Infrastructure

To implement this lifecycle, several components will be deployed by LNCM, including:

- RBTC Node (we set up a public node https://rsk.lncm.io, but it could be any, including local)
- Smart Contract System + Registry Deployment
- React Web UI Frontend for Alice, deployed to https://lncm.github.io/rsk-hackathon-ui, allows her (or anyone) to:
	- Read data from RBTC node
	- Browse the registry (`0xR`)
	- Talk to Bob's Web Service (over HTTPS REST)
	- Handles the crypto verification (for messages, checking invoices, etc.)
	- Prompts her to pay invoices as they are received
	- In the case that bob does not publish redemption transaction, it signs and publishes it automatically
- Backend Server Software for Bob
	- Lightning Network Node (local)
	- Node app that handles:
		- HTTPS Endpoints to talk to Alice
		- Signs Messages using `0xB`
		- Communicate with a RBTC node to read and publish transactions
		- Communicate with a LN Node to generate invoices

Ideally, the backend server can be easily deployed.

### Questions to Answer

- Who wants to do what?
- What stats to track / show in registry
- What bob can update with his contract (ownership transfer, url, etc.)
- What are the best 'magic numbers' to plug into the system as defaults (they should be overridable)
	- Fees (e.g. for rewarding redemption)
	- How long is the deposit invoice valid for
	- Lock-up time
	- etc.
- What's the best way to handle the 'Alice has to publish redemption tx' UX for the demo, and real life?
	- In real life, Alice doesn't need to import her keys at all in most cases and should just be able to set her recipient address from the get-go. Only when bob fails to redeem should she be prompted to enter keys or could be presented with a rawTx to sign and publish elsewhere.
	- For the demo, Alice would simply paste in the `preImage` from eclair wallet, and the web ui automatically handles the redemption for her. This isn't secure enough a production app, but for the sake of hackathon, we should probably just require her to generate/import keys from a mnemonic, as it makes demoing easy (less secure). At this point in the demo, after people have received RBTC, we could make a joke about the mnemonics they used were all pre-generated by us...

### Optimisations & Improvements


- More functionality for the registry, such as unregistering, administration, ranking, reputation, etc.
- We could allow bob to override the advertised swap parameters on a per-swap basis, to facilitate 'mates rates', etc.
- To save a bit of gas, we can allow bob to skip the hash step when redeeming the swap.
- Batch creation (batching multiple set-up steps to on gas)
- Add support for ERC20 / other token standards
- Deploy to other chains
- Explore other communication channels between Alice and Bob (WebRTC, p2p protocols?)
- Can improve the deposit step by allowing Alice to retrieve her funds if bob disappears? What's the best schema for to returning the deposit to Alice (in RBTC), if she can prove Bob is trying to cheat her (some kind of time-lock step)?

### Code / APIs

A lot of the contract code can be composed from https://github.com/OpenZeppelin/openzeppelin-solidity/tree/master/contracts

#### Communications Protocol

Bi-directional communication that is compatible with browsers is easily achieved using [WebSockets](https://en.wikipedia.org/wiki/WebSocket). [WebRTC](https://en.wikipedia.org/wiki/WebRTC) has the advantage of inbuilt NAT traversal using STUN but is said to be harder to work with.

TBD, let's define the more technical details on-site?

We can go into specifics about