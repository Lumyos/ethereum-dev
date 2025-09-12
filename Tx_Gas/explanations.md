# Understanding Ethereum Transaction Fees

Below is a breakdown of a simple transfer on the Sepolia testnet. We'll use it to understand how transaction costs are calculated on Ethereum.

![tx exemple](trx_sepolia_transfer.png)


---

## What is Gas? 

Think of **gas** as the unit of measurement for the computational work required to perform an operation on the Ethereum network. Every small operation, known as an **opcode**, has a specific gas cost. You can see a full list of opcodes and their gas costs on sites like [evm.codes](https://www.evm.codes/).

The total **Gas Used** by a transaction is the sum of the gas costs of all its opcodes.
* A simple ETH transfer, like the one in our example, always costs a fixed **21,000 Gas**.
* More complex operations, like interacting with a smart contract, consume much more gas.

The **Gas Limit** (630,000 in this case) is a safety measure. It's the **maximum** amount of gas you allow a transaction to consume. If an operation runs into an issue, like an infinite loop in a smart contract, the gas limit ensures it won't drain all the ETH from your wallet.

---

## The EIP-1559 Fee Model

Since the EIP-1559 update, the price you pay per unit of gas is not a single bid but is determined by two main components.

#### 1. Base Fee
This is the **minimum price per unit of gas** required for a transaction to be included in a block. It's set by the network protocol and fluctuates based on network congestion.
* **Key Feature**: The Base Fee is **burned** (destroyed), removing it from the total ETH supply.
* In our transaction, the `Base Fee` was **0.00002514 Gwei**.
    *(Note: A **Gwei** is a smaller denomination of ETH, where 1 ETH = 1,000,000,000 Gwei).*

#### 2. Priority Fee (Tip)
This is the **tip** you add on top of the Base Fee to incentivize validators to include your transaction in the next block. A higher tip generally means a faster confirmation.

---

## The Final Calculation

As a user, you don't set the Base Fee, but you control your spending by setting two parameters:
* **Max Priority Fee**: The maximum tip you are willing to pay. (`0.0011 Gwei` in our example).
* **Max Fee**: The absolute maximum total price (Base Fee + Tip) you are willing to pay per gas unit. (`0.001147826 Gwei` in our example). This is your budget ceiling.

The actual tip paid (`Used Tip`) is calculated as follows:
**`Used Tip = min(Max Priority Fee, Max Fee - Base Fee)`**

Let's apply this to our transaction:
1.  First, calculate the available budget for the tip:
    `Max Fee - Base Fee = 0.001147826 - 0.00002514 = 0.001122686 Gwei`

2.  Next, find the minimum of your `Max Priority Fee` and the available budget:
    `min(0.0011 Gwei, 0.001122686 Gwei)`

3.  The result is **0.0011 Gwei**. This is the `Used Tip` that was paid to the validator.

The final **Gas Price** you actually paid per unit of gas is:
**`Gas Price = Base Fee + Used Tip`**
`Gas Price = 0.00002514 Gwei + 0.0011 Gwei = **0.00112514 Gwei**`

Finally, the **Total Transaction Fee** is:
**`Total Fee = Gas Used × Gas Price`**
`Total Fee = 21,000 × 0.00112514 Gwei = 23,627.94 Gwei (or 0.00000002362794 ETH)`

---

## Burnt Fees & Savings

* **Burnt Fees**: This is the portion of the fee removed from circulation.
    `Burnt = Gas Used × Base Fee`
    `21,000 × 0.00002514 Gwei = **527.94 Gwei** (or 0.00000000052794 ETH)`

* **Transaction Savings**: This is the difference between the maximum you were willing to pay and what you actually paid.
    `Savings = (Max Fee - Gas Price) × Gas Used`
    `(0.001147826 - 0.00112514) × 21,000 = **476.406 Gwei** (or 0.000000000476406 ETH)`