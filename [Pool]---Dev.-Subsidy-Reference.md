## Introduction
As described in the announcement, ZIXX contains a mechanism to ensure continuous development through the generation of a subsidy created after a block is mined. To ensure a fair distribution between all the available development accounts, a deterministic mechanism was put in place to elect a winner based on the block height.

One of the positive aspects of this approach, as stated above, is the mitigation of payment preference, however there are also a set of drawbacks, amongst them an addition to the logic of mining pools, and having a specific _extra_ transaction added to a newly mined block.

As to simplify configuration on the pool side and to ensure that changes to this logic are propagated gracefully amongst all the peers using the latest daemon/wallet, we have provided the meta-information associated with this transaction through the _getblocktemplate_ RPC call, as shown below.

## Implementation & RPC Changes
During the nominal operation of a generic mining pool, the _getblocktemplate_ method is regularly used to retrieve information about the candidate block to be mined. The return value of this method - a JSON entity - contains several entries which indicate the state of superblocks, which masternode to pay, and if said payment should be enforced. Following up on the same approach, we have added flags to describe how to address the subsidy. Those flags are:

    "subsidy_enabled": {boolean - whether the subsidy is in place},
    "subsidy": {
      "address": {string - the address which shall receive the subsidy},
      "amount": {number - the amount of XZX to be paid, in the same unit as the other COIN values}
    } 

**Please note**: as specified in the announcement, the _amount_ to be paid to the account defined by the _address_ tag is to be subtracted from the total mining subsidy. At the time of writing - and for the foreseeable future - it corresponds to 10% of the block subsidy. 80% should be paid to the masternodes and the remaining 10%, as well as transaction fees, are destined to the miner.

## Example - testnet
An example retrieved from the **testnet** shows the subsidy at the bottom:

    {
      "capabilities": [
        "proposal"
      ],
      "version": 536870912,
      "rules": [
      ],
      "vbavailable": {
      },
      "vbrequired": 0,
      "previousblockhash": "0000004caee5eb7045d6684e62e7779001f1aaf3df45ff8ca76f3225c8b7e0e2",
      "transactions": [
      ],
      "coinbaseaux": {
        "flags": ""
      },
      "coinbasevalue": 500000000,
      "longpollid": "0000004caee5eb7045d6684e62e7779001f1aaf3df45ff8ca76f3225c8b7e0e227",
      "target": "00000057a29a0000000000000000000000000000000000000000000000000000",
      "mintime": 1526676982,
      "mutable": [
        "time", 
        "transactions", 
        "prevblock"
      ],
      "noncerange": "00000000ffffffff",
      "sigoplimit": 20000,
      "sizelimit": 1000000,
      "curtime": 1526677376,
      "bits": "1d57a29a",
      "height": 5512,
      "masternode": {
      },
      "masternode_payments_started": true,
      "masternode_payments_enforced": true,
      "superblock": [
      ],
      "superblocks_started": false,
      "superblocks_enabled": false,
      "subsidy_enabled": true,
      "subsidy": {
        "address": "yTpTYqeUKhMHw6mDi8HY49DTUqA67HqnwE",
        "amount": 50000000
      }
    }

In this particular case, the dev. subsidy to be paid to _yTpTYqeUKhMHw6mDi8HY49DTUqA67HqnwE_ is 0.5 XZX.

## Reference implementation
To simplify the process of rolling out those changes, we have provided a reference implementation for NOMP compatible pools. The changes made are present in the [repository](https://github.com/zixxcrypto/zixx-node-stratum-pool), and there is supporting documentation on that page.