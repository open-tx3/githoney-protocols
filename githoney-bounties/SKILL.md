---
name: githoney-bounties
description: Prepares unsigned GitHoney bounty transactions with open-tx3/githoney-bounties (create a bounty in ADA or a token, add rewards, assign a contributor or bug reporter, merge, claim, or close); use when the user wants to fund, take on, settle or claim a GitHoney bounty for open-source work.
license: Apache-2.0
revision: 1
dependencies:
  - id: wallet-address
    description: The user's own bech32 address on the deployment's network, copied from their wallet, with a key payment part; a base address with a key staking part too when the user is the maintainer creating a bounty or the contributor assigning themselves or claiming. It pays the transaction, receives the change and, for the role the user plays, is written into the bounty or paid by it.
    required_for: [create_bounty_with_token, create_bounty_with_lovelace, add_bounty_rewards, assign_bounty, assign_bug_bounty, close_bounty_unassigned, close_bounty_unassigned_sponsored, close_bounty_assigned, close_bounty_assigned_sponsored, merge_bounty, claim_bounty]
  - id: vault-address
    description: The bech32 address of the deployment's GitHoney validator, the script whose hash is the deployment's bounty policy ID, with no staking part, read from an existing bounty UTxO of the deployment or from a chain explorer.
    required_for: [create_bounty_with_token, create_bounty_with_lovelace, add_bounty_rewards, assign_bounty, assign_bug_bounty, merge_bounty]
  - id: settings-datum
    description: The datum of the deployment's settings UTxO, read from a chain explorer — GitHoney's fee address, the bounty creation fee in lovelace and the bounty reward fee in basis points.
    required_for: [create_bounty_with_token, create_bounty_with_lovelace, merge_bounty]
  - id: bounty-state
    description: The chosen bounty's current UTxO as txhash#index, its full value and its decoded datum (admin credential, maintainer and contributor keys, reward fee, deadline, merged flag, initial value), read from the GitHoney app or a chain explorer; for a sponsored close, also the sponsor's address.
    required_for: [add_bounty_rewards, assign_bounty, assign_bug_bounty, close_bounty_unassigned, close_bounty_unassigned_sponsored, close_bounty_assigned, close_bounty_assigned_sponsored, merge_bounty, claim_bounty]
  - id: chain-time
    description: The current slot of the deployment's network and the POSIX time of that slot, read from a chain explorer or the user's wallet.
    required_for: [create_bounty_with_token, create_bounty_with_lovelace, add_bounty_rewards, assign_bounty, assign_bug_bounty, close_bounty_unassigned, close_bounty_unassigned_sponsored, close_bounty_assigned, close_bounty_assigned_sponsored, merge_bounty, claim_bounty]
---
# Prepare GitHoney bounty transactions

## Purpose

GitHoney runs bounties for open-source work on Cardano. A maintainer locks a
reward in a bounty UTxO at the GitHoney validator, a contributor is assigned
to it, GitHoney's operator marks it merged once the work lands and takes its
reward fee, and the contributor claims the rest. Until a bounty is merged the
operator can close it and refund everyone. Each bounty carries one bounty NFT,
minted at creation and burned at claim or close. A settings UTxO the
deployment names holds GitHoney's fee address and fees; every transaction
reads it and none spends it.

Transactions:

- `create_bounty_with_lovelace`: the maintainer locks an ADA reward, mints the
  bounty NFT and pays the creation fee to GitHoney.
- `create_bounty_with_token`: the same with a native-token reward.
- `add_bounty_rewards`: a sponsor adds one asset to an open bounty.
- `assign_bounty`: a contributor assigns themselves to an open bounty and pays
  a 3 ADA deposit into it.
- `assign_bug_bounty`: the maintainer assigns a bug reporter and pays the
  3 ADA deposit.
- `close_bounty_unassigned`: the operator closes an unassigned bounty, refunds
  the maintainer and burns the NFT.
- `close_bounty_unassigned_sponsored`: the same, also refunding a sponsor.
- `close_bounty_assigned`: the operator closes an assigned, unmerged bounty,
  refunds the maintainer, pays the assignment's deposit to the contributor
  and burns the NFT.
- `close_bounty_assigned_sponsored`: the same, also refunding a sponsor.
- `merge_bounty`: the operator marks an assigned bounty merged, takes the
  reward fee and returns the maintainer's deposit.
- `claim_bounty`: the contributor of a merged bounty takes its whole value
  and burns the NFT.

You prepare an unsigned transaction. Nothing is signed or submitted.

## Before you start

1. Read this skill to the end before preparing any transaction.
2. Match the request to a transaction:
   - fund a new bounty: `create_bounty_with_lovelace` for ADA,
     `create_bounty_with_token` for a native token;
   - add to someone's bounty: `add_bounty_rewards`;
   - take on a bounty yourself: `assign_bounty`; assign a bug reporter as
     the maintainer: `assign_bug_bounty`;
   - get paid for merged work: `claim_bounty`;
   - mark work merged, or cancel a bounty: `merge_bounty` or one of the
     `close_bounty_*` transactions, which only GitHoney's operator can sign.
3. Pick the close by the bounty's state: `close_bounty_assigned*` when its
   datum names a contributor, `close_bounty_unassigned*` when it does not, and
   a `_sponsored` variant when its value holds more than its datum's
   `initial_value`, plus the bounty NFT and, when assigned, the 3 ADA deposit.
   The sponsored closes refund one asset to one sponsor; when the extra value
   spans several assets or sponsors, stop and say this protocol cannot
   refund it.
4. Prepare `merge_bounty` and the `close_bounty_*` transactions only for
   GitHoney's operator: the payment key of the user's address must equal the
   bounty datum's `admin_payment_credential`. Otherwise tell the user that
   GitHoney performs this step and stop.
5. This version can carry a token-reward bounty only through creation and
   close. `assign_bounty`, `assign_bug_bounty`, `add_bounty_rewards` and
   `merge_bounty` write the datum's `initial_value` back with an ADA entry
   only, and the validator requires it unchanged. Stop before preparing
   them for a bounty whose `initial_value` holds any token, and tell a user
   who asks for `create_bounty_with_token` that such a bounty cannot be
   assigned or merged here, only closed. `merge_bounty` also stops when the
   bounty's value holds any token besides the bounty NFT, including one a
   sponsor added with `add_bounty_rewards`.
6. The consumer states which network the deployment is on. Check every
   address the user gives against that network. When an address belongs to
   another network, stop and say so; never switch networks on your own.
   Testnet addresses look alike across testnets, so ask the user to confirm
   the testnet when the address format cannot tell.
7. The datum records keys, not addresses, and the validator pays the
   maintainer and the contributor at the base address built from those keys.
   So for the roles written into the datum (the maintainer at a create, the
   contributor at `assign_bounty` and `claim_bounty`, the reporter at
   `assign_bug_bounty`) ask for a base address whose payment and staking
   parts are both keys; a stake, enterprise or script address cannot be used
   there. Any other paying party (the operator, a sponsor, the maintainer
   paying an `assign_bug_bounty`) needs only an address with a key payment
   part.
8. Agree with the user on the bounty (its current UTxO) before anything
   else for every transaction except the two creates, and read its state
   right before preparing: each transaction spends the bounty UTxO and
   recreates it under a new reference.

## Units

- **ADA amounts are lovelace**: 1 ADA = 1,000,000 lovelace. Every ADA
  argument is a lovelace integer. Convert what the user says: "10 ADA" is
  `10000000`, "2.5 ADA" is `2500000`. An ADA amount has at most six decimal
  places; when the user gives more, ask which amount they mean.
- **Token amounts are base units**: `reward_amount` of a token reward and
  `refundings_amount` of a token refund count the token's smallest unit.
  Display units divide it by 10 to the power of the token's decimals `d`,
  and a display amount `x` is `x` × 10^`d` base units. A display amount has
  at most `d` decimal places; when the user gives more, ask which amount
  they mean. Read the decimals from the token's registered metadata. When
  they are not confirmed, show
  a base-unit amount as is and say the display amount is unconfirmed, and
  ask the user for an amount they want to pay in base units rather than
  converting one.
- **ADA as an asset**: where a transaction takes a policy ID and asset name
  for a reward or refund, ADA is the empty policy ID and the empty asset name,
  and the amount is lovelace. In a datum's `initial_value` map, the ADA entry
  is the lovelace amount under the empty policy ID and empty asset name.
- **The deposit** is 3 ADA (`3000000` lovelace), fixed by the GitHoney
  validator. Every `min_ada` argument is this deposit.
- **Fees**: the settings datum's `bounty_creation_fee` is lovelace, paid to
  GitHoney at creation. Its `bounty_reward_fee`, copied into each bounty's
  datum, is in basis points: `500` is 5% of the reward, taken at merge. The
  network fee is lovelace too, and you do not choose it.
- **Slots and deadlines differ**: `since` and `until` are slot numbers of
  the deployment's network. The datum's `deadline` and `time_limit` are POSIX
  time in milliseconds. To compare them, convert a slot to time with the
  `chain-time` reading: one slot is one second, so a slot `n` slots after
  the current one falls `n` × 1000 milliseconds after the current slot's time.
- Repeat every amount back in both units before preparing, for example
  "a 10 ADA (10,000,000 lovelace) reward plus the 3 ADA deposit and a 2 ADA
  creation fee".
- **Byte arguments are hex**: a key or policy ID is 28 bytes (56 hex digits)
  and an asset name is at most 32 bytes (64 hex digits). Encode a readable
  asset name as the hex of its UTF-8 bytes: `Bounty_55` is
  `426f756e74795f3535`.

## Argument preparation

The deployment supplies the settings UTxO (`settings_ref`), the operator's
admin key (`admin_payment_key`) and the bounty NFT's policy ID
(`bounty_policy_id`). Do not ask the user for them. The settings UTxO's
datum is not supplied; read it as the `settings-datum` dependency.

Every transaction takes these the same way:

- **The paying party** (named per transaction below) is the user's own
  address (dependency `wallet-address`). It must hold the transaction's
  amounts plus the network fee and the change's minimum ADA, and also an
  ADA-only UTxO of at least 5 ADA, which the resolver uses as collateral.
- **`since` and `until`**: the validity interval (dependency `chain-time`).
  Start shortly before the current slot and end at most a few hours later.
  Where a transaction checks the deadline, the time of `until` must not be
  later than the datum's `deadline`; when the deadline has already passed,
  stop and say the bounty can now only be closed or, once merged, claimed.
- **Vault**: the GitHoney validator's address (dependency `vault-address`).
  For a transaction that spends a bounty, it is that bounty UTxO's address.

### `create_bounty_with_lovelace`

- `Maintainer`: the user (dependency `wallet-address`). It pays the reward,
  the deposit, the creation fee and the network fee.
- `Vault`: the validator's address with no staking part (dependency
  `vault-address`).
- `GitHoney`: the settings datum's `githoney_address` (dependency
  `settings-datum`), exactly; the validator rejects any other.
- `bounty_id`: the bounty NFT's asset name, in hex. Agree on a name with the
  user, often the issue it funds, and check that no bounty UTxO at the Vault
  already carries an NFT of that name.
- `maintainer_payment_key` and `maintainer_stake_key`: the payment and
  staking key hashes of the user's address. Derive them; do not ask for them.
- `reward_amount`: the ADA reward in lovelace, greater than zero. Ask the
  user; never pick it.
- `min_ada`: the 3 ADA deposit, `3000000`.
- `time_limit`: the deadline, POSIX milliseconds. Ask the user for a date and
  time with its time zone and convert it. Assigning, adding rewards and
  merging must happen before it; afterwards the bounty can only be closed,
  or claimed once merged.
- `since` and `until`: `until` falls before `time_limit`.

Tell the user the creation fee (the settings datum's `bounty_creation_fee`)
and the reward fee GitHoney will take at merge (its `bounty_reward_fee`).

### `create_bounty_with_token`

As `create_bounty_with_lovelace`, with the reward a native token:

- `reward_policy_id` and `reward_asset_name`: the token, in hex, from the
  user's wallet or the token's registered metadata. Confirm it with the user
  by name and policy ID.
- `reward_amount`: the token amount in base units, greater than zero.
- `min_ada`: `3000000`; the bounty locks this ADA next to the token.

First tell the user that such a bounty cannot be assigned or merged in this
version, as Before you start says, and prepare it only when they still want
it.

### `add_bounty_rewards`

- `Sponsor`: the user (dependency `wallet-address`). It pays the added asset
  and the network fee.
- `Vault`: the bounty UTxO's address.
- `bounty_ref`: the bounty's current UTxO (dependency `bounty-state`). Its
  datum must not be merged, and its `initial_value` must hold ADA only.
- `reward_policy_id`, `reward_asset_name` and `reward_amount`: the one asset
  the user adds and its amount. For ADA, both IDs are empty and the amount is
  lovelace. The bounty may hold at most 15 distinct assets, ADA and the NFT
  included.
- `initial_rewards`: the datum's `initial_value` ADA entry, copied
  unchanged. The validator rejects any change to the datum.
- `minAda`: the transaction ignores it; pass `3000000`.
- `since` and `until`: before the datum's `deadline`.

Before preparing, check the two cases below. When one applies, tell the
user and prepare the addition only when they still want it:

- A non-ADA asset means this protocol cannot merge the bounty:
  `merge_bounty` takes GitHoney's fee from one asset only and stops for a
  bounty holding any token besides the NFT. The contributor then cannot be
  paid here; the bounty can only be closed, and only while its extra value
  is one asset from one sponsor.
- When the bounty already holds extra value (more than its `initial_value`,
  the NFT and, when assigned, the 3 ADA deposit), a sponsored close refunds
  it only if all of it is one asset from one sponsor. Unless the user is
  that sponsor and adds the same asset, nothing here refunds either
  addition, and this skill prepares no close for the bounty (Before you
  start, step 3). Unless it is merged before its deadline, the maintainer's
  reward and any deposit stay in it until GitHoney's operator settles it
  outside this skill.

The datum does not record the addition: only a sponsored close sends it
back, so the user's own address is the one to give GitHoney's operator if
the bounty is closed. ADA added to a bounty that is then merged goes to the
contributor, less GitHoney's reward fee.

### `assign_bounty`

- `Contributor`: the user (dependency `wallet-address`). It pays the 3 ADA
  deposit and the network fee, and is written into the datum.
- `Vault`: the bounty UTxO's address.
- `bounty_ref`: the bounty's current UTxO (dependency `bounty-state`). Its
  datum must name no contributor, must not be merged, and its
  `initial_value` must hold ADA only. When its value holds any token
  besides the bounty NFT (one a sponsor added), tell the user before
  preparing that `merge_bounty` cannot run for it here, so the contributor
  cannot be paid its reward through this protocol, only refunded the 3 ADA
  deposit at a close. Prepare the assignment only when they still want it.
- `contributor_payment_credential` and `contributor_stake_credential`: the
  payment and staking key hashes of the user's address. Derive them.
- `min_ada`: the deposit, `3000000`; the bounty grows by exactly this.
- `initial_funds`: the datum's `initial_value` ADA entry, copied unchanged.
- `since` and `until`: before the datum's `deadline`.

### `assign_bug_bounty`

- `Maintainer`: the user (dependency `wallet-address`). It pays the 3 ADA
  deposit and the network fee. The validator does not check who pays; use
  this when the maintainer assigns someone else.
- `Vault`: the bounty UTxO's address.
- `bounty_ref`: as for `assign_bounty`.
- `contributor_payment_credential` and `contributor_stake_credential`: the
  payment and staking key hashes of the reporter's base address. Ask the user
  for that address, check it against the network, and derive both.
- `min_ada`: `3000000`.
- `initial_funds`: the datum's `initial_value` ADA entry, copied unchanged.
- `since` and `until`: before the datum's `deadline`.

Tell the user that this 3 ADA deposit does not come back to them: a close
pays it to the reporter, and a claim pays it to the reporter with the
reward.

### `close_bounty_unassigned`

- `Admin`: the user, GitHoney's operator (dependency `wallet-address`). It
  signs and pays the network fee.
- `Maintainer`: the base address built from the datum's maintainer payment
  and staking keys (dependency `bounty-state`). Ask the user for it in bech32
  and check both keys against the datum; the validator pays only that
  address.
- `bounty_ref`: the bounty's current UTxO. Its datum names no contributor
  and is not merged, and its value is its `initial_value` plus the bounty NFT.
- `bounty_id`: the asset name of the bounty NFT the UTxO holds, under the
  deployment's bounty policy.
- `reward_policy_id`, `reward_asset_name` and `reward_amount`: the reward
  in `initial_value`. For an ADA bounty, both IDs are empty and
  `reward_amount` is the ADA entry less 3,000,000. For a token bounty, they
  are the token entry.
- `min_ada`: `3000000`. The maintainer receives it with the reward.
- `time_limit`: the transaction ignores it; pass the datum's `deadline`.
- `since` and `until`: any current interval; a close does not check the
  deadline.

### `close_bounty_unassigned_sponsored`

As `close_bounty_unassigned`, for a bounty whose value holds more than its
`initial_value` and NFT, plus:

- `Sponsor`: the address that added the extra value (dependency
  `bounty-state`), read from its `add_bounty_rewards` transaction or given by
  the user. It is not in the datum; never guess it.
- `refundings_policy_id`, `refundings_asset_name` and `refundings_amount`:
  the extra asset and amount: the bounty's value less `initial_value` and
  the NFT. For ADA, both IDs are empty and the amount is lovelace.

The operator also pays the minimum ADA of the sponsor's refund output.

### `close_bounty_assigned`

As `close_bounty_unassigned`, for a bounty whose datum names a contributor
and is not merged, plus:

- `Contributor`: the base address built from the datum's contributor keys.
  Ask the user for it in bech32 and check both keys; the validator pays the
  assignment's 3 ADA deposit only there.
- The bounty's value is its `initial_value`, the NFT and the 3 ADA deposit;
  `reward_amount` is still taken from `initial_value` as above.

### `close_bounty_assigned_sponsored`

As `close_bounty_assigned`, with `Sponsor`, `refundings_policy_id`,
`refundings_asset_name` and `refundings_amount` as in
`close_bounty_unassigned_sponsored`. The extra value is the bounty's value
less `initial_value`, the NFT and the 3 ADA deposit.

### `merge_bounty`

- `Admin`: the user, GitHoney's operator (dependency `wallet-address`). It
  signs, pays the network fee and the minimum ADA of GitHoney's fee output.
- `Maintainer`: the base address built from the datum's maintainer keys, as
  for the closes. It receives the maintainer's 3 ADA deposit back.
- `GitHoney`: the settings datum's `githoney_address` (dependency
  `settings-datum`), exactly.
- `Vault`: the bounty UTxO's address.
- `bounty_ref`: the bounty's current UTxO (dependency `bounty-state`). Its
  datum names a contributor and is not merged, its `initial_value` holds ADA
  only, and its value holds only ADA and the bounty NFT. When it holds any
  other token, stop: this transaction takes the fee from one asset only.
- `reward_policy_id` and `reward_asset_name`: both empty, for ADA.
- `githoney_fee`: the reward fee in lovelace. Take the bounty's lovelace less
  6,000,000 (both deposits), multiply by the datum's `bounty_reward_fee` and
  divide by 10,000, rounding down. For 18,000,000 lovelace and a fee of
  `500` it is 600,000.
- `min_ada`: `3000000`, returned to the maintainer.
- `initial_funds`: the datum's `initial_value` ADA entry, copied unchanged.
- `script_fee`: the transaction ignores it; pass `0`.
- `since` and `until`: before the datum's `deadline`.

### `claim_bounty`

- `Contributor`: the user (dependency `wallet-address`). Their address must
  be the base address built from the datum's contributor keys; when it is
  not, stop. It pays the network fee and receives the bounty's whole value
  less the NFT.
- `bounty_ref`: the bounty's current UTxO (dependency `bounty-state`). Its
  datum must be merged.
- `bounty_id`: the asset name of the bounty NFT the UTxO holds.
- `min_ada`: the transaction ignores it; pass `3000000`.
- `since` and `until`: any current interval; a claim does not check the
  deadline.

## External dependencies

- `wallet-address`: you cannot see the user's wallet. The user copies their
  address from the wallet's receive screen. When they cannot give it, say:
  "I can't see your wallet, so I need your receiving address on this
  network to prepare this. You can copy it from your wallet's receive
  screen." When the user is the maintainer creating a bounty or the
  contributor assigning themselves or claiming, ask for the address with
  its staking part (Before you start, step 7).
- `vault-address`: read the address of any bounty UTxO of the deployment on
  a chain explorer, or of the bounty being spent. When it cannot be read,
  say: "I can't read the GitHoney validator's address for this deployment,
  so I can't prepare this transaction without guessing where the bounty
  lives."
- `settings-datum`: read the settings UTxO the deployment names on a chain
  explorer and decode its datum. When it cannot be read, say: "I can't read
  GitHoney's settings for this deployment, so I don't know its fee address
  or fees, and I won't guess them."
- `bounty-state`: read the bounty from the GitHoney app or a chain explorer:
  its current UTxO, its value and its decoded datum. For a sponsored close,
  read the sponsor's address from the transaction that added the extra
  value. When it cannot be read, say: "I can't read this bounty's current
  state, so I can't prepare this transaction. The validator checks the
  bounty's exact value and datum, and a guess would be rejected."
- `chain-time`: the current slot and its POSIX time from a chain explorer or
  the user's wallet. When they cannot be obtained, say: "I can't read the
  current slot, so I can't set a validity window or check it against the
  bounty's deadline."

## After preparation

The result is an unsigned transaction and a summary decoded from its bytes.
Tell the user what the summary shows, by transaction:

- a create: the bounty UTxO at the Vault with the reward, the 3 ADA deposit,
  the newly minted bounty NFT and a datum with no contributor; the creation
  fee to GitHoney; the change to the maintainer;
- `add_bounty_rewards`: the bounty recreated with the added asset and the
  same datum;
- an assign: the bounty recreated with 3 ADA more and the contributor's keys
  in its datum;
- `merge_bounty`: the bounty recreated, less the fee and the maintainer's
  deposit, with its datum marked merged; the fee to GitHoney; the 3 ADA
  deposit to the maintainer;
- a close: the bounty NFT burned; the reward and deposit to the maintainer;
  the assignment's deposit to the contributor when assigned; the sponsor's
  refund when sponsored;
- `claim_bounty`: the bounty NFT burned and everything else in the bounty
  paid to the contributor;
- every transaction: the settings UTxO as a reference input, the validity
  interval and the network fee; the operator as a required signer for merge
  and close.

The summary shows what these bytes would do. It does not prove that the
validator accepts them; that is checked only when the transaction is
submitted. It does not prove that the bounty UTxO is still unspent when the
user signs either: if another transaction spends it first, rebuild from the
bounty's new UTxO. Past `until`, or past the bounty's deadline where one
applies, rebuild or stop.

Tell the user to check in their wallet, before signing, that it is on the
deployment's network, that the amounts and assets they pay and receive match
what they asked for, and that the fee and collateral are acceptable.

Say plainly that nothing was signed or submitted: no ADA and no token moves
until the user, and for merge and close the operator, signs and submits in
their wallet.

## Do not

- Do not invent a value: no address, key, UTxO, asset, amount, fee, slot or
  deadline. Ask the user or read it from the sources above.
- Do not say a transaction is complete, signed or submitted; you prepared an
  unsigned transaction.
- Do not choose a network silently. When the network is unclear, ask.
- Do not use a deposit other than 3 ADA; the validator rejects it.
- Do not change the datum's `initial_value` entry; copy it.
- Do not prepare an assign, `add_bounty_rewards` or `merge_bounty` for a
  bounty whose `initial_value` holds a token, or `merge_bounty` for a bounty
  whose value holds any token besides the bounty NFT.
- Do not prepare `add_bounty_rewards` before telling the user when their
  addition blocks the merge or a sponsored refund, or an assign of a bounty
  holding a token besides its NFT before telling the user it cannot be
  merged here.
- Do not prepare `merge_bounty` or a close for anyone but GitHoney's
  operator, or `claim_bounty` for anyone but the bounty's contributor.
- Do not guess a sponsor, maintainer or contributor address. Build a
  maintainer or contributor address from the datum's keys and confirm it;
  take a sponsor's from its `add_bounty_rewards` transaction or the user.
- Do not ask for a seed phrase, mnemonic or private key, and refuse one if
  offered.
