* Polkadot Governance mechanism (up to PoC-3)

  * Code Environments

    * Substrate Execution Environment
      * External APIs
        * getStorage(bytes): bytes
        * setStorage(bytes, bytes)
      * Special storage entry - `:code` returns WASM code for the Runtime (STF). Binding Governance (on-chain protocol upgrades) achieved by changing it so the next block will have a different runtime
      * API Endpoints into Runtime
        * execute_block(Block)
        * authorities(): SessionId[]
        * initialise_block(Header)
        * apply_extrinsic(Extrinsic)
        * finalise_block()

  * Entities

    * Authorities (DOT holders) have ultimate authority in the system
      * Responsibilities
        * Create a Council through an Approval Voting mechanism
        * "Public" Proposal (motions) submission or Sponsoring "Public" Proposals using 'Public' Mechanism
          * Sending a Proposal that calls the `setCode` API endpoint method is protected and may only be performed by a super user as it is intended to change the runtime / STF (State Transition Function) for on-chain protocol upgrades (binding governance).
          * Handling Abstention Votes in "Public" Referenda. Publicly submitted referenda, being public, can include malevolent actions. Here the onus must be placed on the proponents and so we bias any abstention votes against the motion, in favour of the (assumed safe, since its functional enough to administer this vote) status quo.
          * Publicly submitted proposals must have more than 50% even when the abstention votes are biased against their favour.
        * Vote upon the most Sponsored (with positive turnout bias) "Public" Proposals from the 'Public' Mechanism that are elevated periodically every period T to the Table of Referenda
        * Vote upon "Council" Proposals in the Table of Referenda (from the 'Council' Mechanism). If votes reach level of approval they are instantly enacted/executed autonomously

    * Council
      * About: On-chain entity of Council Members in a Council are a small subset of the Authorities (12-26 off), but they may not necessarily be DOT holders
      * Responsibilities:
        * Create Defaults (i.e. Action to take when Nobody turns up to Vote)
          * Abstention Votes in Referenda (i.e. the stake of stakeholders that did not vote) can be counted in multiple ways:
            * Split in exactly the same ratio of the explicit votes;
            * Split increasingly more favourably towards the "against" votes, the lower the turnout
            * Split increasingly more favourably towards the "approve" votes, the lower the turnout.
        * Create "Council" Proposals with either
          * Majority Voting (by Council Members only) on a "Council" Proposal which is elevated to the Table of Referendum when `n < y` votes (i.e. more Yes than No votes by Council Members)
            * Handling Abstention Votes in Majority Voting with no veto. Majority Council Agreement signals a sensible, but not uncontroversial protocol change, perhaps an irregular state transition. For this, we make no presumptions over the abstainers and instead split them exactly as the explicit voters decide.
            * Proposals submitted by simple majority council agreement must win only a simple majority of explicit votes;
          * Unanimous Voting (by Council Members only) on a "Council" Proposal which is elevated to the Table of Referendum when `n / sqrt(turnout) < y` (encouraging Council Members to turn-out to make a difference, usually for uncontroversial proposals where it is unlikely that any Council Member would reject it, the use Inverted AQB Referendum).
            * Note that only one `n` (No) vote (which is considered a Veto) is required to cancel the "Council" Proposal.
            * Handling Abstention Votes in Unanimous Voting. Unanimous Council Agreement signals a largely technocratic and uncontroversial protocol change. For this reason we assert that the "burden of proof" should fall on those against the motion and thus we bias any abstention votes in favour of the motion.
            * Proposals submitted by unanimous council agreement need have more than 50% approval when the abstention votes are biased in their favour;
            * Example
              * Use Case #1
                * Problem: Security firm uncovers an issue at last minute and it may be too hard for all voters to change Yes votes to No votes
                * Solution: 
                  * "Council" Proposal is made to Veto (all council members must normally agree) a Referendum ID from the Table of Referendum (i.e. software for a chain)
        * Table of Referendem from "Council" Mechanism include:
          * "Negative" turnout bias (i.e. No votes)
        * All motions are inherently executable.
        * Vote upon Table of Motions (both Council Motions and Public Motions), if they are DOT holders (allows for fair representation by all DOT holders)
        * Cancel a Tabled Motion by Unanimous Vote (expected to only be used when uncontroversial to cancel it). If cancellation is controversial and there is at least one dissenter, then it will be left to stakeholders to determine its fate.
        * Veto (not a Yes or No vote) or Postpone a Council Motion may be performed by a Council Member only once (usually if motion is a bad idea and stakeholders need to reconsider it). It causes them to instantly lose their seat such that they can't vote on "Council" Proposals until re-elected. If after a cool-down period the same "Council" Proposal is resubmitted, they may not veto it a second time.
        * Only a single Council exists
        * Council Member Seats are of a fixed quantity.
        * Council Member Seats have a fixed Term Limit of 3-6 months.
        * Council Members cannot vote themselves into a Seat
        * Council Members may through away their set, by cycled out during a Council Election, or be voted out by a Referendum.

  * Processes

    * Adaptive Quorum Biasing (AQB)
      * Purpose: Avoid the need for Strict Quorums since they have undesirable properties such as being too arbitrary and participation may change over time.
      * About: Adaptive Quorum Biasing Curve and Equations that are used for enforce maximum democratc requirements, since anyone can vote, and determines whether a particular Motion is carried forward given a particular: number of votes, voter turnout.
      * Approach:
        * Positive Turnout Bias (Standard) - high voter turnout means higher the likelihood of approval since a less % proportion of Yes votes to No votes that are required to carry the vote forward
          * Equation: `aye * sqrt(turnout) > nay`
            * where aye (positive/approval/yes votes)
            * where nay (no votes)
            * where turnout is a fraction
        * Negative Turnout Bias (Inverted) - fewer voter turnout means fewer approval votes required to carry (inverse of Positive Turnout Bias)
          * Equation: `aye > nay * sqrt(turnout)`
          * Example: If you want a strong default in favour of yes votes then use Negative Turnout Bias since a lower % turnout requires a higher amount of no votes before the motion would be rejected (i.e. 10% turnout requires over 75% of no votes before the motion is rejected)
      * Graph of Adaptive Quorum Biasing (AQB) https://youtu.be/VsZuDJMmVPY?t=25413
        * Standard AQB Referendum uses Positive Turnout Bias
        * Inverted AQB Referendum uses Negative Turnout Bias
        * Examples:
          * 100% turnout requires 50% aye votes to carry (whether using Positive Turnout Bias or Negative Turnout Bias)
          * 50% turnout requires over 50% of aye votes to carry (when using Positive Turnout Bias)
          * 10% turnout requires over 75% of aye votes to carry (when using Positive Turnout Bias)

    * Council Elections
      * Continuous Election Process using a Staggered Rotating Slot Approval Voting Mechanism to elect a new Council Member (from a set of registered Candidates) to a Council Member Seat that is made available at a rotation frequency that is determined based on the configured Council Term Length and total number of Council Member Seats
        * Example: If Term is 12 months, with 24 Seats, then every 2 weeks there is a newly available Council Seat and there is a Rotating Approval Vote for it.
      * Candidates bond themselves into a registered Slot with DOTs.
      * Approval Voting tally for the available Candidate Slot by is performed by Authorities, by total stake.
      * Candidate bond is returned if they win and are voted into the Seat, otherwise forfeit their bond/deposit.
      * Next tally of available Seat Rotation Council Election comprises Candidates that were top two runners-up from the previous Council Election. Runners up (two of them) retain the deposited DOTs given to them by voters. In future Council Seat Approval Voting Rounds, these votes that were given to runners up remain, and Authorities cannot vote more than once on them.

    * Stake-Weighted Approval Voting Mechanism
      * Vote for as many Candidates as you want. Candidates with highest amount of votes carry forward.
      * Example:
        * Voting for all Candidates is same as voting for none of them 

    * Super-Majority Approval
      * required for a Public Referendum (Vote on a Proposal that has been elevated to the Table of Motions) to carry it unless there is 100% turnout to vote (in which case 50% carries). The lower the % turnout to vote, the greater the % required to be 'Yes' voters (see Graph of AQB)

  * Example

    * Polkadot Initial Governance Mechanism (up to PoC-3)

      * Create Council
        * Submit Candidacy for a Council Member Seat by an Authority
        * Council Seat Slot Approval Voting Rounds by Token Holders

      * Update "Public" Table of Referendum using "Public" Mechanism
        * Pre-Referendum Proposals from the "Public" are Queued and periodically the most Seconded (aka Sponsored) Proposals are elevated to the Table of Referendum
          * Propose `propose` a "Public" Proposal (aka motion) by an Authority submitting a Democracy Extrinsic that added to a Priority Queued by total stake. The proposer stakes a deposit (above a minimum). The stake pays for storage requirements.
          * Sponsorship `second` (aka second) a Queued "Public" Proposal is performed by another Authority who stakes a deposit value of the same size.
          * Periodically (at x week fixed intervals) the most Seconded (aka Sponsored) "Public" Proposal is taken off the Queue and elevated to being a "Public" Referendum on the Table of Referendum and allocated a Referendum ID. All deposits on the proposal that was elevated are returned to depositors, and those depositors are registered as voting in approval of it.
          * Table of Referendum from "Public" Mechanism include:
            * "Positive" turnout bias (i.e. Yes votes)

      * Update "Public" Table of Referendum using "Council" Mechanism
        * Pre-Referendum Proposals from the Council are periodically elevated to the Table of Referendum

      * Referendum Approval Voting: 
        * Voting `vote` on a Referendum ID in the Table of Referendum (list of the most sponsored Proposed Motions) during a Voting Period is performed by Authorities (DOT holders)

        * Level of Approval once satisfied for a Referendum ID causes it to be accepted and instantly enacted/executed autonomously

  * References
    * Polkadot Wiki Governance Overview - https://github.com/paritytech/polkadot/wiki/Governance
    * 6:58:57 - https://www.youtube.com/watch?v=VsZuDJMmVPY&feature=youtu.be&t=24734