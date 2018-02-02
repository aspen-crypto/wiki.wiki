### A Distributed Cash System

Bitcoin is the first digital currency that has found a mass market.  However it does not provide the distributed capabilities a cryptocurrency will need to handle universal use.  This paper provides a proof-of-position to allow for the distribution of the network across smaller network shards.  This allows for the blockchain to work in a decentralized manner that allows for splitting the network into smaller subparts while maintaining critical functions, like ability to transfer.  This is a critical function needed  to maintain the problem of the increasing scale of the crypto market.


# Introduction

Bitcoin provides an important framework for the future of currency, allowing for currency that exists above any central authority [1].  Bitcoin’s biggest technological advancement that allowed for this was its system of decentralized consensus, allowing for the creation of an append-only public ledger, and a system of trust between internet machines [1].  Ethereum expanded upon this development with the introduction of smart contracts, that allowed for computers to trust each other and provide payments in order to execute online transactions above just a simple currency [2].  This enables the usefulness of the internet of things, allowing machines to act as individuals executing actions and work based on payment from other machines.  This blockchain innovation has expanded its usefulness, however the core blockchain technology lacks true network distribution.  
A distributed network allows for nodes to act as the communication layer, permitting transactions to occur between network nodes, even when the network is split [3].  In this way, a cryptocurrency can behave more like it’s real world counterpart, enabling transactions on isolated networks.  This expands the usability of cryptocoins, and builds a network that is more capable of dealing with the global scale that a currency replacement would need.
If the city of Los Angeles were suddenly separated from the rest of the internet, Bitcoin, Ethereum and any other blockchain-based currencies would no longer be viable, and the city would have to revert to the Dollar or some other form of physical currency. If current cryptocurrencies maintain the “decentralized but not distributed” standard, they cannot reliably replace centralized currencies as they build a large dependence on the network existing as a whole that would create an unprecedented need for access.  This leads many average investors to behave as if a distributed coin is a holding place for money to be later converted back into a centralized currency.  However, if a cryptocurrency adopted a distributed model, it would be better suited to act as a permanent currency, and could lead to a longer stake hold from the average user.
This system expands the core blockchain technology, and would provide a new ground for technological advances to continue from.  Ethereum provides smart contracts to the original blockchain, which expands on the decentralized trust system to use it to enable computer to computer interactions.  Allowing computers to exchange services, or currency for other services enables a new wave of applications to exist.  However these benefits still face the flaw of distribution, needing a whole network to enable these transactions to take place.  This prevents the technology from creating impactful change as there is no method for breaking into smaller subnetworks, and providing transactions in more local networks.


Figure 1. Centralized, Decentralized, and Distributed Networks

#     Transactions

In a system that allows shards to participate in transactions with each other, there must be a system in place for nodes to prove “network location”.  This provides a system for miners to prove that a network transaction is valid and prevent cross-shard double spending attacks.  Proof of position allows for an expansion on work to scale blockchains, with blockchain shards, and parallel chains [4].  In distributed system blockchains exist as a network of shards, moving transactions between smaller node networks and the larger chain when such action is possible.  This allows for the existence of smaller parallel blockchains which facilitate transactions between smaller sub-networks, that can be confirmed as a parallel chain when added back to the network.


## Transactional Rhizomes

A distributed network fundamentally requires the ability for network splits, this is handled by Aspen through the use of sub-blockchains and network shards.  When part of the network becomes separated from the parent chain, that part of the network generates a new “coin”, the genesis block of which grants every wallet in the sub-network with a proportional 1:1 quantity of the new coin the amount that is recorded on the main blockchain before the split. When the parent network again becomes accessible, the transactions made with the new coins are adding in parallel to the ledger as if made with the original coin. Thereby the new coin is backed by the central currency, the same way non-cryptographic currencies were backed by gold.
    This creates a framework of parallel blockchains being added to the ledger as the network breaks apart into rhizomes, and as they are reassembled into one chain.  This scheme also prevents cross chain double spending through a system of proof-of-position, allowing the parallel chains to be verified by miners in a similar way to a normal blockchain, verifying each transaction and ensuring that the parallel network respects network rules and provides proof-of-position for each transaction.


##  Preventing Cross-Rhizome Double-Spends

Cross chains double-spending is prevented through the novel application of a proof-of-position, that allows for network nodes to prove their network location based on the blockchain before any split.  This allows for miners to prove that a transaction in a rhizome is valid based on whether the node sending the file was located in that network at the time of the split.  This allows for the network to verify which rhizome a transactor was on and enables the network to prevent cross network double spends.  As nodes go offline and the network reshapes the proof-of-location will change, as nodes provide a list of network neighbors which the miners cross-check to build out simple network maps, this allows for loss of neighbors that would allow a network split.


![](https://drive.google.com/file/d/1wdzQXqY-rzdgxi8zD-zBzvuOCf-3kDFf/view?usp=sharing)
Figure 2. Whole Network & Split Network Maps

Additionally, the network provides a deterministic approach for new network nodes, that means generated addresses have a pre-defined proof-of-position, as a countermeasure to new addresses acting as a means of bypassing the stringent network location verification.  This pre-defined network location can be broken through transacting in the network, as this is the method that allows for movement of network nodes.  This enables any address to be in any location, meaning that the starting location should only prevent malice on the network and not decrease accessibility.  Position in the network is malleable, however, this movement can only take place through transactions on the blockchain and can only move an address to a new network location on the network the address is currently on.
	This malleability allows for the network to reshape when network splits occur, as network nodes will seek to optimize their location in the network.  This reshaping will create condensed clusters of machines based on real-world locations, creating fault tolerance as network nodes learn to compensate for network splits.  This will create concentrated groups of nodes based on real-world locations, that will reach out with tendrils into the main network when the network allows it.  Network nodes will also follow a system of shuffling to prevent precise geotagging of transactional nodes on the network.


#     Parallel Blockchains

The traditional blockchain works as a continuous chain of transactions, that could be followed all the way back the genesis block.  This structure provides necessary support for a distributed currency system, however it lacks the flexibility necessary to be extended into a  distributed system. The approach taken to enable this structure to be distributed is to allow a system of parallel chains which help to create pre-mined sets of sub chains which just have to be verified to be added to the main chain.  This verification is a system of checking for cross chain double spends, which would be an indication of a falsified chain, as traditional mining nodes would not allow this due to the proof-of-position system.  These parallel chains would be tied together by adding both of the resulting hashes of the chains to the head of the next block tying the chains together.  Another benefit to the parallel chains is enabling subnetwork microtransactions in which two or more nodes seeking to exchange coins create their own sub chain that can later be implemented into the main chain.  This removes the limits imposed by traditional blockchain technology.

## Parallel Chain Structure

The structure of distributed chain mimics that of a traditional blockchain, however it allows for another transactional network to exist concurrently with the main chain.  Both of these parallel chains have the same root hash, but have a different set of transactions occurring in each.  A parallel chain is accepted to the main chain by appending the final hash output of the parallel chain to the current final hash of the main chain and then hashing the string.  This is then has a nonce added to complete the hash to the current difficulty, which acts as proof that the parallel chain has been accepted.

Figure 3. Parallel Blockchain

A transaction occurring on two parallel chains could allow for a double spend as each chain would only be aware of the transaction occurring on it.  This problem is solved with the application of proof-of-position, which enables parallel chain to ensure transactions can only occur on one half.  Network nodes have a position and miners build network maps to ensure that on network splits, only nodes on one network can transact, thus preventing transactions from occurring on multiple parallel chains.


##  Ensuring Parallel Chain Integrity

Parallel chains could allow for a double spend attack that some seller may only know about at some indeterminately distant time when the network becomes whole again.  This flaw would result in a halting of all network confirmations until a nodes current network was no longer part of a transactional rhizome.  This problem is solved through the novel application of proof-of-position, however the network also needs a method of determining the integrity of parallel chains seeking to be accepted as part of the main blockchain.
	This is achieved in a similar method to when nodes are accepting new blocks, each transaction is check to ensure it is not a double spend, and to confirm that the signature attached is valid.  When a part of the network is seeking to be reattached to the main chain, miners confirm all of the transaction including check to ensure that each piece of the network respects the proof-of-position rules, ensuring that all the transactions are valid on and between both of the chains.  Once a node has confirmed the validity of a parallel chain, they accept it as new blockchain and begin to broadcast this, along with working on the next block.  Once the node has this parallel chain confirmation sent back to it, by another network node that nodes stops echoing the new chain.  This prevents the nodes from continuously echoing the same node, and sets and end point to this spread.



# Proof-of-Position

Network nodes must provide a network location when broadcasting transactions to the network to enable network splitting.  Having network positions enables each subnetwork to only approve transactions that are occurring across the current chain, and not across different rhizomes.  The proof-of-position is incorporated into each transaction, and the signature includes this value as a method for ensuring the transacting node approves of the current network location.  Network location affects transactions when the network is split, and thus it is important to insure that nodes are only moving as they want to.  Nodes will naturally tend towards being located next to nodes that are physically near them, in order to ensure the maximum distribution potential.   However nodes may choose to stay in their genesis position, moving randomly when the node loses neighbors this would allow a node to maintain positional anonymity, at the cost of distributed benefits.  A compromise to this for a node may be to move close to real world neighbors, but still provide some randomness to this movement in order to decrease the ability to pin a real world location to an address, this done on a large scale could lead to increased difficulty pinning any location to a real world location other than general area.


## Network Movement

Nodes may see being located next to a real world neighbor as a benefit as it increases the chances that a transactional rhizome is able to form when internet connection is lost to local areas.  Nodes can naturally tend towards real world neighbors, or randomly float around to prevent location pinning, or nodes may do a combination of the two providing some anonymity while still enabling some distributed benefits.  When a node is seeking to transfer money, they must also provide their current proof-of-position which includes a percentage of their current neighbors, along with their current number of neighbors.
	Network nodes will naturally move towards each other as nodes seek to increase their distribution potential.  Many nodes will see this movement as a balancing act, moving closer to real neighbors while maintaining enough randomness to prevent precise locating.  Nodes start wita genesis position, which is a deterministic algorithm that enables new addresses to trade even if the network starts in pieces.  This genesis position is required to prevent new addresses from being able to transcend the positional check applied to 


# Distributed Model

Enabling a distributed coin involves enabling low cost contribution from all the nodes.  While enabling every node to participate won’t directly translate to complete adoption, as smaller partial nodes will still pop up on lower power machines, it will enable the highest fault tolerance and incentivise a large percentage of nodes to participate in network approval.  Solutions to low power mining have been thoroughly researched as a result of the popularity around Bitcoin, and due to the amount of altcoins trying to stand out as different, algorithms like CryptoNight that enable CPU mining to stay relevant [6] and other stand out mining designs.  However one of the most promising avenues is proof-of-stake, which enables virtual mining and can allow much slower computers to contribute to the security of the platform [7].  Proof-of-stake is an alternative to the mining model, preventing the mass amount of wasted power and computation that a proof-of-work system creates.  Proof-of-stake enables nodes to stake an amount of their coins in an attempt to approve transactions on the network, and benefit from the transaction fees.  This model creates a low cost, power efficient system for achieving distributed consensus, and combined with transactional rhizomes, and the fault tolerant nature of the Aspen network, enables a distributed blockchain to be approved with quickly changing network difficulty, and preventing new coins from flooding the system in parallel chains.


## Distributed Computation

BitTorrent is a decentralized file storage system that offers no financial reward to the nodes that host files.  This protocol still receives wide use in decentralizing files as it acts as a method of reducing server load on file, this is beneficial in enabling files with small funding behind them for hosting to be dispersed across the web.  BitTorrent requires the use of the HTTP protocol for hosting a tracker for the Torrent file itself, which often prevents BitTorrent from working on intranets.  However, if the HTTP tracker is hosted on an intranet the protocol for BitTorrent will still function.  This isn’t truly distributed due to the reliance on local hosting for the HTTP tracker, and means that BitTorrent is incapable of handling network segmentation.  This ability of handle network segmentation is what separates truly distributed platforms from systems that allow for decentralization of some originally central system.  IPFS is another system of decentralized file movements, combining many of the benefits other file systems including BitTorrent.  

# Generating Coins

Traditional mining rewards pose a problem when the network can be broken into smaller sub-chains, a malicious set of network nodes could create their own offline parallel chain in order to obtain all of the block rewards. Game theoretically, the most efficient solution to this problem would be to make it comparatively unprofitable to mine off the main chain, not only disincentivizing network segmentation for personal gain, but incentivizing network reunification, because the largest network is the most profitable. The implementation of such would require some way to know the relative size of the networks. Since the blockchain already assumes a nearly equal distribution of computational power (at least such that no single actor has more than 50% of the computational power in the network) the total amount of computational power in the network, which can be implied through the adjusted network difficulty, can be used to assess the network’s size. Thusly, the block reward of the network can be proportional to the adjusted difficulty of the network to incentivise network consolidation.


# References

    [1]    Nakamoto, S. (2008). Bitcoin: A peer-to-peer electronic cash system.

    [2]    Buterin, V. (2014). Ethereum: A next-generation smart contract and decentralized application platform. URL https://github. com/ethereum/wiki/wiki/% 5BEnglish% 5D-White-Paper.

    [3]    Cohen, B. (2006). BitTorrent specification. BitTorrent. org, Tech. Rep.

    [4]    Bano, S., Al-Bassam, M. U. S. T. A. F. A., & Danezis, G. E. O. R. G. E. (2017). The Road to Scalable Blockchain Designs. USENIX; login: magazine.

    [5]    Benet, J. (2014). Ipfs-content addressed, versioned, p2p file system. arXiv preprint arXiv:1407.3561.

    [6]    van Saberhagen, N. (2014). Cryptonote v 2.0, 2013.

    [7]    King, S., & Nadal, S. (2012). Ppcoin: Peer-to-peer crypto-currency with proof-of-stake. self-published paper, August, 19.


http://www.cam.ac.uk/research/news/study-highlights-growing-significance-of-cryptocurrencies


