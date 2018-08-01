* Polkadot Governance mechanism (up to PoC-3)

  * **Create Council**

    1. _Submit Candidacy_
        * Token Holders may put themselves forward in a slot as a Potential Candidate for a Council Member seat and lose their deposit

    2. _Council Seat Slot Approval Voting Rounds by Token Holders_
        * Staggered Rotating Slot Approval Mechanism for Council Member seats (i.e. week 2 Token Holders Vote for Council Member that will be in seat 1, week 3 for seat 2, week 12 for seat x, etc)
          * Candidates for a seat/slot each are given votes
          * Winning Candidate is granted the seat and their deposits is taken away
          * Runners up (two of them) retain the deposited DOTs given to them by voters. In future Council Seat Approval Voting Rounds, these votes that were given to runners up remain, and Token Holders cannot vote more than once on them.
          * Losers lose the deposited DOTs given to them by Token Holder voters

        * Notes:
          * Council Members: comprise 12-26 of them that may not be Token Holders 
          * Council Members create Defaults (i.e. determine what to do when people do not show up to vote)
          * Council Member seats only last for 12 weeks.
          * Council Members may throw away their seat, be cycled out, or voted out
          * Council Members cannot vote themselves into a seat
          * Only a single Council exists

  * **Create Table of Referendum using "Public" Mechanism**

    1. _Pre-Referendum Proposals from the "Public" are Queued and that periodically the most Seconded (aka Sponsored) Proposals are elevated to the Table of Referendum_
        * Propose `propose` a "Public" Proposal (aka motion) by a Token holder account with testnet DOTs submitting a Democracy Extrinsic that is Queued
        * Second `second` (aka Sponsors) a Queued "Public" Proposal is an action performed by another Token holder Account with testnet DOTs 
        * Periodically (at x week intervals) the most Seconded (aka Sponsored) "Public" Proposals are taken off the Queue and elevated to the Table of "Public" Referendum and allocated a Referendum ID
        * Table of Referendem from "Public" Mechanism include:
          * "Positive" turnout bias (i.e. Yes votes)

        * Reference 6:58:57 - https://www.youtube.com/watch?v=VsZuDJMmVPY&feature=youtu.be&t=24734

  * **Create Table of Referendum using "Council" Mechanism**

    1. _Pre-Referendum Proposals from the Council are periodically elevated to the Table of Referendum_
        * Majority Voting (by Council Members only) on a "Council" Proposal which is elevated to the Table of Referendum when `n < y` votes (i.e. more Yes than No votes by Council Members)
        * Unanimous Voting (by Council Members only) on a "Council" Proposal which is elevated to the Table of Referendum when `n / sqrt(t) < y` (encouraging Council Members to turn-out to make a difference).
          * Only one `n` (No) vote (which is considered a Veto) is required to cancel the "Council" Proposal
        * Table of Referendem from "Council" Mechanism include:
          * "Negative" turnout bias (i.e. No votes)

        * Example
          * Use Case #1
            * Problem: Security firm uncovers an issue at last minute and it may be too hard for all voters to change Yes votes to No votes
            * Solution: 
              * "Council" Proposal is made to Veto (all council members must normally agree) a Referendum ID from the Table of Referendum (i.e. software for a chain)

        * Reference: 
          * Polkadot Adaptive Quorum Biasing Equations - 7:01:47 https://www.youtube.com/watch?v=VsZuDJMmVPY&feature=youtu.be&t=24734
          * Polkadot Adaptive Quorum Biasing Curve - 7:03:39 https://www.youtube.com/watch?v=VsZuDJMmVPY&feature=youtu.be&t=24734  

  * **Referendum Approval Voting:** 
    * Voting `vote` on a Referendum ID in the Table of Referendum (list of the most sponsored Proposals) during a Voting Period is performed by Token holder Accounts with testnet DOTs

    * Level of Approval once satisfied for a Referendum ID causes it to be accepted and instantly enacted autonomously

  * **Referendum Launch Period**
    * TODO

* Additional Reading
  * Polkadot Wiki Governance Overview - https://github.com/paritytech/polkadot/wiki/Governance