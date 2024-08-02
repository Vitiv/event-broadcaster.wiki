# Tokenomics Specification:

##  1. Emission and distribution of tokens:

![MacBook Air - 16 (1)](https://github.com/user-attachments/assets/09ba6568-3c51-49b9-be97-5272834ebb34)

 - Initial number of tokens issued: 10,000,000 $FOCUS
 - before payment, $FOCUS tokens are placed in a special DAO account
 - based on the results of voting by token holders, additional emissions and burning of tokens may occur.

 The distribution of tokens takes place in the form of cashback rewards for active participants and rewards for voting.

### Reward mechanism for messages sent through Event Hub:

![MacBook Air - 18](https://github.com/user-attachments/assets/ce4c43ff-80d2-45fa-8477-48cca45bcbdc)

 - Cashback reward for publishers:
 * Equal to the amount of subscriber rewards
 - Cashback reward to subscribers for replies to notifications received via subscription sets by Publisher and cannot be less than:
 * Reaction: 1 ¢FOCUS
 * Review: 10 ¢FOCUS
 * Event registration: 20 ¢FOCUS

100 ¢FOCUS = 1 $FOCUS

Recommended Review Rate - 1 $FOCUS

###  Voting mechanism:

![MacBook Air - 19 (1)](https://github.com/user-attachments/assets/b9f0bb32-7e6e-4119-a4f9-0d0603ddee35)

A reward is paid for participating in voting;
The size of the reward is determined as the product of the base reward (at the start - 0.5% per month) by the number of votes in which a given token holder participated, divided by all manual votes that ended in a given month.
Example: deposit amount - 100 $FOCUS; basic reward - 5 tokens per month; completed voting for the month - 7; token holder participated in 6 votes, monthly reward 5 * 6 / 7 = 4.28 $FOCUS
Voting rewards are paid monthly via a smart contract
at the request of the participant, the reward in any proportion is converted into ICP or $FOCUS

### Staking mechanism (not yet implemented):
 - All $FOCUS received as a cashback reward to the publisher/subscriber are staked for a period of 2 to 8 years.
 - The reward for voting increases with the amount and duration of staking (you can use the NNS scheme or apply your own scheme for the strength of the vote and the size of the reward for voting)
 - Reward scale (example: basic reward = 5% per annum):
 2 years: base reward x1
 4 years: base reward x1.5
 6 years: base reward x2
 8 years: base reward x3


## 2. DAO income
 - payment from clients for message packages
 - paid services of the DAO for the promotion and integration of projects
 - income from investments in projects planning to use DAO services

## 3. Income distribution (in % of the total income of the DAO):
 - 50% to the Rewards fund
 - 20% to the Grant fund (support and development)
 - 20% to the Investment fund
 - 10% to the Reserve fund

If there are not enough funds from the grant fund to support the project, the reserve fund is used, and if it is empty, the investment fund is used. If, even if these funds are depleted, there are not enough funds to support the project, a proposal is made to use the award fund to support the project

## 4. Tokenomics:
 - $FOCUS tokens cannot be purchased, only earned
 - Ways to receive tokens:
 a) cashback rewards when paying for DAO services and active participation in the work of the Platform
 b) Voting Rewards
 - $FOCUS tokens do not circulate freely, but are issued and transferred through the DAO smart contract only according to established scenarios:
  a) Cashback reward
  b) Reward for voting
  c) transfer to the DAO account upon conversion of an award or exit from the DAO
 - each participant can check the history of accruals and transfers of $FOCUS tokens in the DAO registry at any time
 - External payments and investments are paid in ICP, grants - in ICP + $FOCUS

## 5. A participant’s exit from the DAO is possible:
 - Through exchanging $FOCUS for ICP in the reward pool

## 6. Awards fund:
 - Converts $FOCUS tokens to ICP
 - Payments are made monthly
 - The exchange rate is determined as the ratio of the size of the fund to the amount submitted for exchange $FOCUS

## 7. Additional mechanisms:
 - Limitation of the maximum share of one participant to 10%
 - A mechanism for randomly delegating a vote to an active participant for one vote - if a participant does not vote for any proposal within the prescribed period, his vote is added randomly to one of the participants who have already voted

## 8. Recirculation mechanism:
 - Purchased $FOCUS tokens are returned to the DAO account for circulation

## 9. Governance (management):
 - Voting power is proportional to the number of tokens and depends on the staking period (to be implemented later)
 - The minimum threshold for making proposals is 1000 $FOCUS
 - all operations for the release, transfer and burning of $FOCUS are carried out through voting for proposals (“proposals”)
 - internal operations for the payment of rewards for voting and cashback rewards are carried out through special internal promotional points; a special DAO account participates in voting
 - if there are not enough tokens in a special DAO account to approve the payment of rewards, a proposal for an additional issue of $FOCUS tokens is automatically generated and put to a vote of $FOCUS holders

## 10. Transparency:
 - Regular reports on the status of all funds
 - Open audit of smart contracts

## 11. Reorganization and Liquidation of DAO
 - by decision of the participants of the DAO it can be liquidated or reorganized
 - when the number of active participants reaches 500+, a vote is initiated on the reorganization of the DAO in SNS
 - for reorganization in SNS, 50% + 1 vote of participants is enough
 - to liquidate the DAO without reorganization, it is necessary to obtain 75% of the votes of the participants
