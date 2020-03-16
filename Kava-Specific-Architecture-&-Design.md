There are 4 modules that make up the Kava platform's core architecture, namely, Price-feed, Auction, CDP, and Liquidator.
 

# Price-feed

The Price-feed module implements a simple price oracle where a group of white-listed oracles post prices for various assets in the system. Standard oracle software will be operated by Kava validators. The median price of all valid oracle prices is taken as the current price in the system and any validator found reporting prices outside of two standard deviations from the median price can be slashed. Addition and removal of assets and oracles is controlled by governance proposals.

# Auction

The Auction module implements three distinct auction types that control the supply of bad debt and surplus in the CDP system.

1. **Forward Auction**: A standard auction where a seller takes increasing bids for an item. Each bid increases the price, as well as the duration of the auction. This auction type is used when there is a surplus of collected fees in the system. The surplus is converted to stablecoins and sold for governance tokens.

2. **Reverse Auction**: An auction where a buyer solicits decreasing bids for a particular item or lot of items. This auction type is used when governance tokens are sold (minted) in exchange for stablecoins, to cover shortfalls after failed collateral auctions.

3. **Forward Reverse Auction**: An auction where a buyer solicits increasing bids for a lot of goods, up to some ceiling. After the ceiling is reached, each bid lowers the amount of goods being sold for the ceiling price. This type of auction is used when collateral is seized from a risky CDP and sold for stablecoins to cover the debt.

# CDP

The CDP module is a factory for creating CDPs and storing the global state of the debt system. It allows users to create, modify, and close CDPs for any collateral type in the Price-feed module. It also sets the global parameters of the system, which can be altered by governance proposals. These parameters include the global debt limit (the total amount of stablecoins that can be in circulation), the debt limit for each collateral type, and the collateralization ratio for each collateral type.

# Liquidator

The Liquidator module tracks the status of CDPs based on prices in the Price-feed module. It is responsible for seizing collateral from CDPs whose collateralization ratio is below the threshold set for that collateral type. Collateral seized will then be sent to the Auction module.In the event of a CDP falling below the required collateral ratio, that CDP will be seized by the Liquidator module. When a lot of collateral has been seized due to liquidations, that collateral is auctioned by the Auction module for stablecoins using a forward reverse auction. In normal times, this auction is expected to raise sufficient stablecoins to wipe out the debt originally held by the CDP owners, along with a small liquidation penalty.In the event where collateral auctions fail to raise the requisite amount of stablecoins, KAVA tokens are auctioned by the Auction module for stablecoins using a reverse auction until the global collateral ratio is reached. In this way, the KAVA token serves as a lender of last resort in times of under-collateralization.