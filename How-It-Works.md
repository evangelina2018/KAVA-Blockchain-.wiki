The main product for Kava is the Kava CDP Platform, where users can collateralize their crypto assets to take a loan in USDX, the stablecoin unit in the Kava ecosystem. The following diagram shows how the system will function once Kava's mainnet goes live.

![](http://profinvestment.com/wp-content/uploads/2019/10/kava-crypto-work.jpg)

# Working principle of Kava platform

1. Through a special web portal, the user connects a wallet (Trezor, Ledger, etc.) and sends BTC to the Kava platform.
2. An individually designed CDP system is created. Cryptocurrency is blocked in CDP as a guarantee.
3. Stablecoin is created. The user withdraws the deposit in stablecoins from the system based on the value of the CDP.
4. CDP is closing. User can pay debt plus commission. to unlock your security deposit at any time.
5. The CDP auction begins. The principle is similar to the margin call: the system automatically liquidates the collateral if the ratio of debt to collateral reaches the specified value.
6. Cryptocurrency is back. As the debt is paid, the system ignites stablecoins, the deposit is returned to the user.


![](https://blog.chorus.one/content/images/2019/10/kava-overview-token.png)



# Network Security and Staking Rewards

KAVA paid as transaction fees from interacting with the blockchain and continuously minted KAVA tokens (block rewards) are distributed to stakers to ensure secure operation of the system. The amount received as staking rewards depends on the staking ratio (percentage of KAVA supply staking), the commission rate charged by validators, and transaction fee volume in the system.

The Kava system is issuing new KAVA tokens starting at a rate of 7% per year. The issuance rate gradually adjusts between a floor of 3% if more than ⅔ of KAVA tokens are at stake and a ceiling of 20% if staked KAVA supply stays below the targeted ⅔ ratio for an extended period of time. In addition, transaction fees paid by users transferring assets onto and on the blockchain, as well as opening and closing CDPs are paid to KAVA stakers.

On the flipside, KAVA stakers run the risk of losing a portion of their tokens should a validator they are staking with get slashed for misbehaving or for being offline.

# Stablecoin Stability

The Kava system keeps track of collateral in the system and incentivizes liquidation of CDPs that fall below their specified overcollateralization ratios to keep USDX stable at the price of USD. Should USDX lose its peg anyway, e.g. because the value of collateral fell faster than the liquidation system was able to auction off risky CDPs, KAVA tokens will be minted and used to buy up USDX to return to the peg. In case this rare scenario takes place, KAVA holders will be diluted to ensure the system stays stable.

# Stability Fees

Every CDP type levies an adjustable stability fee (set to 5% APR at launch) which has to be paid in KAVA when closing the CDP. This fee is burned, which reduces the total KAVA supply and thus indirectly benefits KAVA holders. As an example, an owner of a CDP with a debt of 10,000 USDX that was open for a year would need to pay (and burn) 500 USDX worth of KAVA.

# Platform Governance

Finally, staking KAVA holders are able to participate in the governance of the system either by delegating to validators or by voting directly. All features and parameters of the system, such as which assets to accept, as well as the specific stability fees and overcollateralization ratios are decided through the on-chain governance system.