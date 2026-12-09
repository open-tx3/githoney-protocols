---
name: githoney-badges
description: Prepares unsigned GitHoney badge transactions with open-tx3/githoney-badges (mint a badge, update its metadata, send a badge token to someone, or reclaim a UTxO from the badge validator); use when the user wants to issue, edit, award or clean up a GitHoney contributor or maintainer badge.
license: Apache-2.0
revision: 1
dependencies:
  - id: wallet-address
    description: The user's own bech32 address on the deployment's network, copied from their wallet, with a key payment part. It pays the transaction and receives the change; it is GitHoney's operator wallet for mint_badge, update_badge and collect_badge_utxos, and the wallet holding the badge token for pay_badges_to.
    required_for: [mint_badge, update_badge, pay_badges_to, collect_badge_utxos]
  - id: wallet-utxos
    description: The UTxOs at the user's address, each with its full value, read from a chain explorer or the user's wallet, to check that the wallet holds the separate UTxOs the transaction needs.
    required_for: [mint_badge, update_badge, pay_badges_to, collect_badge_utxos]
  - id: badges-script-hash
    description: The script hash of the deployment's badges_script, a Blake2b-224 hash over the script's Plutus version byte and its bytes, which the assistant computes itself when it can run a hash function; otherwise GitHoney's operator gives the badge validator's address from their own deployment records.
    required_for: [mint_badge, update_badge, collect_badge_utxos]
  - id: registry-address
    description: The bech32 address of the deployment's badge validator, an enterprise script address with no stake part whose payment part is the script hash of the deployment's badges_script, built for the deployment's network; an address read from a chain explorer is used only when its payment script hash equals that hash and it has no stake part.
    required_for: [mint_badge, update_badge, collect_badge_utxos]
  - id: registry-utxos
    description: The UTxOs at the badge validator's script hash, with the asset names each holds, read from a chain explorer, to check that no badge of the same name exists before a mint.
    required_for: [mint_badge]
  - id: pending-mint-utxo
    description: Whether a badge minting policy made from one of the user's own UTxOs is still waiting to mint, and if so which UTxO, as txhash#index, asked of the user; GitHoney's operator knows the badge policies it has made.
    required_for: [update_badge, pay_badges_to, collect_badge_utxos]
  - id: funding-utxo
    description: The current value of the UTxO the operator names as utxo_ref, and whether it is unspent, read from the operator's wallet or a chain explorer.
    required_for: [mint_badge]
  - id: settings-datum
    description: The datum of the deployment's settings UTxO, read from a chain explorer, for GitHoney's address; its payment key is the only signer the badge validator accepts.
    required_for: [update_badge, collect_badge_utxos]
  - id: badge-state
    description: The current UTxO at the badge validator that the transaction spends, as txhash#index, with its address, its full value and, for a badge, its decoded datum (the name, logo and description metadata and the version), read from a chain explorer.
    required_for: [update_badge, collect_badge_utxos]
  - id: badge-token
    description: The policy ID and asset name of the badge token to send, and the amount of it the user's wallet holds, read from the user's wallet or a chain explorer.
    required_for: [pay_badges_to]
  - id: recipient-badge-balance
    description: How many tokens of the badge's policy ID and asset name the recipient's address already holds, read from a chain explorer.
    required_for: [pay_badges_to]
---
# Prepare GitHoney badge transactions

## Purpose

GitHoney awards badges to contributors and maintainers. A badge follows the
CIP-68 split-token convention: a reference NFT holding the badge's metadata
(name, logo, description) sits at the badge validator, and fungible badge
tokens of the same name and policy are handed out, one per award, from a
badge-token wallet. GitHoney's operator mints badges, edits their metadata
and reclaims UTxOs from the badge validator; the holder of the badge-token
wallet awards badges.

Transactions:

- `mint_badge`: the operator mints a badge: its reference NFT, with the
  metadata, to the badge validator and its fungible tokens to the
  badge-token wallet.
- `update_badge`: the operator rewrites a badge's metadata and keeps its
  reference NFT at the badge validator.
- `pay_badges_to`: the badge-token wallet sends one badge token to a
  recipient.
- `collect_badge_utxos`: the operator moves one UTxO from the badge validator
  to GitHoney's operator wallet.

You prepare an unsigned transaction. Nothing is signed or submitted.

## Before you start

1. Read this skill to the end before preparing any transaction.
2. Match the request to a transaction:
   - create a new badge: `mint_badge`;
   - change a badge's logo or description, or its name: `update_badge`;
   - award or send a badge to someone: `pay_badges_to`;
   - reclaim something left at the badge validator, or retire a badge's
     reference NFT: `collect_badge_utxos`.
3. Prepare `update_badge` and `collect_badge_utxos` only for GitHoney's
   operator: the payment key of the user's address must equal the payment
   key of the settings datum's GitHoney address (dependency
   `settings-datum`). The badge validator accepts no other signer.
   Otherwise tell the user that GitHoney performs this step and stop.
4. Work out the badge validator's address from the deployment (dependency
   `registry-address`) before preparing `mint_badge`, `update_badge` or
   `collect_badge_utxos`:
   - Its script hash (dependency `badges-script-hash`) is the Blake2b-224
     hash of one byte holding `badges_script_version` (1, 2 or 3) followed
     by the `badges_script` bytes exactly as the deployment supplies them.
   - The address is the enterprise script address of that hash, with no
     stake part, on the deployment's network.
   - Never take the address from an explorer or a past transaction unless
     its payment script hash equals that hash and it has no stake part: a
     badge validator made for another settings deployment has a different
     address, and what is sent there cannot be recovered.
   - When you cannot compute the hash, ask GitHoney's operator for the badge
     validator's address from their own deployment records, for this
     settings deployment. Read it on a chain explorer: use it only when it
     is on the deployment's network, its payment part is a script and it
     has no stake part. Tell the operator that you could not check it
     against `badges_script` and that a wrong address loses the badge's
     metadata, and prepare only when they confirm it.
   - The address `Registry` is paid to must be that enterprise address. A
     UTxO to spend only needs its payment script hash to equal the badge
     validator's script hash, the payment part of that address: one with a
     stake part is still spendable by the badge validator.
5. Prepare `mint_badge` only when the deployment's minting policy can
   accept it:
   - When the deployment's `badge_policy_id` equals the badge validator's
     script hash (step 4), the policy is the badge validator itself. It
     accepts only spends and rejects every mint. Stop and say this
     deployment cannot mint badges.
   - When you could not compute that hash and use an address from the
     operator's records, its hash is unchecked, so also compare
     `badge_policy_script` and its version with `badges_script` and its
     version, byte for byte. When both are equal, the policy is the badge
     validator: stop the same way.
   - GitHoney's badge minting policy is one-shot: it is made from one UTxO
     and a nonce, and accepts a mint only in a transaction that spends that
     UTxO. With such a policy, `utxo_ref` must be that UTxO, and once it is
     spent the policy can never mint again. When the operator cannot name
     that UTxO, or it is already spent, stop and say the mint would be
     rejected.
   - Until the mint, `utxo_ref` must stay unspent. Never suggest a
     transaction that spends it other than the mint itself, and tell the
     operator not to send anything from that wallet before the mint: a
     wallet picks its own inputs and may spend it.
6. Before preparing `update_badge`, `collect_badge_utxos` or
   `pay_badges_to`, ask the user whether a badge minting policy made from
   one of their wallet's UTxOs is still waiting to mint (dependency
   `pending-mint-utxo`). These transactions take their inputs and
   collateral from the user's wallet by address alone, so they may pick
   that UTxO, and once it is spent the policy can never mint (step 5). When
   one is waiting, prepare nothing from that wallet until that badge is
   minted, and say: "A badge policy is waiting to mint from a UTxO in this
   wallet, and this transaction could spend that UTxO, after which the
   policy could never mint. Mint that badge first, then ask me again."
7. Prepare `pay_badges_to` only when the user's own wallet holds the badge
   token (dependency `badge-token`). The badge-token wallet is the sender;
   nobody else can send its tokens.
8. Check that the user's wallet holds separate UTxOs for each role the
   transaction gives them (dependency `wallet-utxos`). The resolver never
   uses one UTxO for two roles, so a wallet holding a single UTxO cannot
   pay both the inputs and the collateral:
   - `mint_badge`: `utxo_ref`, and a different ADA-only UTxO of at least
     20 ADA for collateral;
   - `update_badge`: an ADA-only UTxO of at least 20 ADA for collateral, and
     a different UTxO of at least 2 ADA for the fee;
   - `collect_badge_utxos`: an ADA-only UTxO of at least 5 ADA for
     collateral, and a different UTxO that covers the fee;
   - `pay_badges_to`: a UTxO holding the badge token, and a different UTxO
     of at least 3 ADA for the fee and both outputs' minimum ADA.

   When the wallet lacks them, do not prepare it until it holds them, and
   say what is missing:
   - For `mint_badge`, never suggest a send from the operator's wallet: it
     could spend `utxo_ref` (step 5). Say: "Your wallet needs a separate
     ADA-only UTxO of at least 20 ADA for collateral, apart from the UTxO
     the badge policy was made from. Send 20 ADA to this wallet from another
     wallet or account, send nothing from this wallet before the mint, then
     ask me again."
   - For the other transactions, say: "Your wallet needs separate UTxOs for
     this transaction: <what is missing>. Send some ADA from your wallet to
     your own address to split it, then ask me again." Step 6 has already
     ruled out a badge policy waiting to mint from this wallet.
9. The consumer states which network the deployment is on. Check every
   address the user gives against that network. When an address belongs to
   another network, stop and say so; never switch networks on your own.
   Testnet addresses look alike across testnets, so ask the user to confirm
   the testnet when the address format cannot tell.
10. For `update_badge` and `collect_badge_utxos`, agree with the user on
    the UTxO to spend before anything else, and read its state right before
    preparing: the transaction spends it, and a badge's reference NFT moves
    to a new UTxO at every update.

## Units

- **ADA amounts are lovelace**: 1 ADA = 1,000,000 lovelace. The protocol
  takes no ADA amount as an argument; the resolver adds each output's
  minimum ADA and the network fee, which are lovelace. Repeat any ADA figure
  you report in both units, for example "the 20 ADA (20,000,000 lovelace)
  collateral".
- **Collateral**: GitHoney's operator wallet must hold an ADA-only UTxO of
  at least 20 ADA (`20000000` lovelace) for `mint_badge` and `update_badge`,
  and of at least 5 ADA (`5000000` lovelace) for `collect_badge_utxos`,
  apart from the UTxOs the transaction spends (Before you start, step 8).
  The resolver uses it as collateral; it is lost only if a script rejects
  the transaction on submission. `pay_badges_to` runs no script and needs
  none.
- **Minimum ADA**: every output must hold the ledger's minimum ADA, which
  grows with the output's size in bytes, so longer metadata needs more ADA.
- **Badge token amounts are whole tokens**: `ft_badge_amount` counts the
  fungible badge tokens to mint, an integer greater than zero. A badge
  token has no decimals, so one token is one award; `pay_badges_to` sends
  exactly one.
- **`m_version`** is the CIP-68 datum version, an integer, not an amount.
- **Byte arguments are hex**:
  - The metadata keys are fixed: `name` is `6e616d65`, `logo` is
    `6c6f676f`, `description` is `6465736372697074696f6e`.
  - Each metadata value, and the readable part of an asset name, is the hex
    of its UTF-8 bytes: `Express Pollinator` is
    `4578707265737320506f6c6c696e61746f72`.
  - An asset name is at most 32 bytes (64 hex digits) and a policy ID is 28
    bytes (56 hex digits).
  - CIP-68 prefixes the reference NFT's asset name with `000643b0` and the
    fungible token's with `0014df10`, both followed by the same readable
    name of at most 28 bytes.

## Argument preparation

The deployment supplies the settings UTxO (`settings_ref`), the badge
validator (`badges_script` and its version) and the badge minting policy
(`badge_policy_script`, its version and `badge_policy_id`). Do not ask the
user for them. The settings UTxO's datum is not supplied; read it as the
`settings-datum` dependency. The badge validator's address is not supplied
either; work it out from `badges_script` (Before you start, step 4).

### `mint_badge`

- `GitHoney`: the user, GitHoney's operator, who holds `utxo_ref`
  (dependency `wallet-address`). It supplies the collateral from a separate
  UTxO and receives the change.
- `Registry`: the badge validator's address (dependency `registry-address`).
  The reference NFT and its metadata go there. Never use any other address.
- `Distributor`: the badge-token wallet's address, which receives the
  fungible badge tokens. Ask the operator for it and check it against the
  network; never assume it is the user's.
- `utxo_ref`: the UTxO of the operator's wallet that funds the mint and that
  the deployment's minting policy was made from (Before you start, step 5).
  Ask the operator for it; never pick one yourself, and never suggest
  spending it any other way (Before you start, step 5). Read its value
  (dependency `funding-utxo`): it must be unspent and pay both outputs'
  minimum ADA, the change's minimum ADA and the network fee, about 5 ADA
  (5,000,000 lovelace) with short metadata. When it holds less, tell the
  operator it may not cover the mint and prepare it anyway: either the
  preparation fails, or the ledger refuses the transaction before any
  script runs, and neither spends anything. Do not stop on the figure
  alone, since this UTxO cannot be replaced.
- `name`, `logo`, `description`: the fixed metadata keys in hex (Units).
- `name_value`: the badge's display name. Ask the operator; encode it as hex.
- `logo_value`: a link to the badge's image, as the operator gives it,
  encoded as hex. Do not shorten or rewrite it.
- `description_value`: what the badge is awarded for. Ask the operator;
  encode it as hex.
- `ref_nft_asset_name`: `000643b0` followed by the hex of the badge's name.
- `ft_badge_name`: `0014df10` followed by the same hex.
- `ft_badge_amount`: how many badge tokens to mint, one per future award.
  Ask the operator; never pick it.
- `m_version`: `1` unless the operator names another version.

Check that no UTxO at the badge validator already holds a reference NFT
with the same asset name, under any policy (dependency `registry-utxos`):
GitHoney issues each badge under its own policy and finds a badge by its
name. When one does, tell the operator that a badge of that name exists and
prepare the mint only when they confirm they want a second one.

### `update_badge`

- `GitHoney`: the user, GitHoney's operator (dependency `wallet-address`).
  It signs, supplies the collateral and pays the network fee from a
  separate UTxO of at least 2 ADA of its own.
- `Registry`: the badge validator's address (dependency `registry-address`).
  The payment script hash of the badge UTxO being updated (dependency
  `badge-state`) must equal the badge validator's; when it does not, stop
  and say this deployment's validator does not hold that badge. The
  reference NFT is paid back to the enterprise address; any other address
  takes it away from the validator.
- `badge_utxo_ref`: the badge's current UTxO at the badge validator
  (dependency `badge-state`). It must hold the badge's reference NFT and an
  inline badge datum.
- `name`, `logo`, `description`: the fixed metadata keys in hex (Units).
- `name_value`, `logo_value`, `description_value`: the new metadata. Ask the
  operator which values change, and copy every value they do not change from
  the current datum exactly. The transaction rewrites all three.
- `m_version`: copy the current datum's version unless the operator names
  another.

The whole value of the badge UTxO goes back to `Registry`: the reference NFT
and its ADA stay together, and this transaction cannot add ADA to it. A
badge UTxO usually holds exactly its minimum ADA, so a recreated output even
one byte larger falls below its minimum (Units) and the ledger would reject
the transaction. Prepare it only when:
- each new value is no longer, in bytes, than the value it replaces; a
  longer value in one field is not balanced by a shorter one in another,
  because the encoding of a value grows a byte at certain lengths;
- the new `m_version` is between 0 and 23, or between 0 and the current
  one.

When the operator wants a longer value, tell them this transaction cannot
fund it.

Changing `name_value` does not change the badge's asset name, and GitHoney
finds a badge by an asset name equal to its name. Tell the operator that a
renamed badge is no longer found that way, so GitHoney may mint a second
badge of the old name, and prepare a rename only when they confirm it.

### `pay_badges_to`

- `Distributor`: the user, the badge-token wallet (dependency
  `wallet-address`). It holds the badge token, pays the network fee and the
  recipient output's minimum ADA from a separate UTxO, and receives its
  remaining tokens back.
- `Recipient`: the address of the person receiving the badge. Ask the user
  for it in bech32 and check it against the network.
- `badge_policy` and `badge_name`: the badge token's policy ID and asset
  name, in hex (dependency `badge-token`). GitHoney may issue each badge
  under its own policy, so read the policy ID from the token itself, not
  from the deployment. Confirm the badge with the user by its readable name
  and policy ID.

Read how many of that token the recipient already holds (dependency
`recipient-badge-balance`). A badge's supply is fixed when it is minted, so
a second award to the same person spends one of its tokens for good. When
they hold at least one, tell the user and prepare the transfer only when
they confirm a second award. Check this again before rebuilding after a
submission whose result is unclear.

The change output returns the remaining tokens and ADA together as one
UTxO. Tell the user that the next award again needs a separate UTxO of at
least 3 ADA (Before you start, step 8).

### `collect_badge_utxos`

- `GitHoney`: the user, GitHoney's operator (dependency `wallet-address`).
  It signs, supplies the collateral, pays the network fee from a separate
  UTxO and receives the collected UTxO's whole value.
- `utxo_to_collect`: the UTxO at the badge validator to reclaim (dependency
  `badge-state`). Agree on it with the operator. Its payment script hash
  must equal the badge validator's (dependency `registry-address`); a stake
  part does not matter. When it does not, stop and say this deployment's
  validator cannot release it.

When that UTxO holds a badge's reference NFT, tell the operator before
preparing that the badge's metadata leaves the validator with it: wallets
stop showing the badge's name, logo and description, and this protocol has
no transaction that puts the reference NFT back. Prepare it only when they
still want it.

## External dependencies

- `wallet-address`: you cannot see the user's wallet. The user copies their
  address from the wallet's receive screen. When they cannot give it, say:
  "I can't see your wallet, so I need your receiving address on this
  network to prepare this. You can copy it from your wallet's receive
  screen."
- `wallet-utxos`: read the UTxOs at the user's address on a chain explorer,
  or ask the user to read them from their wallet. When they cannot be read,
  say: "I can't see the UTxOs in your wallet, so I can't check that it holds
  the separate UTxOs this transaction needs. If it doesn't, the preparation
  will fail without spending anything." Then prepare it.
- `badges-script-hash`: compute it when you can run a hash function, as
  Before you start, step 4 says. When you cannot, say: "I can't compute the
  badge validator's script hash here. Please give me the badge validator's
  address for this settings deployment from GitHoney's deployment records.
  I'll check its network and form, but not that it matches the deployed
  script, so a wrong address would lose the badge's metadata." Use the
  address only as step 4 says, on the operator's confirmation.
- `registry-address`: build it from the script hash, or read an address
  from a chain explorer and check that its payment script hash equals that
  hash and that it has no stake part. When you have neither the hash nor an
  address from the operator's records, say: "I can't work out the badge
  validator's address for this deployment, so I can't prepare this
  transaction without guessing where the badge's metadata goes."
- `registry-utxos`: list the UTxOs at the badge validator's script hash on
  a chain explorer, with the asset names they hold. When they cannot be
  read, say: "I can't list the badges already at the badge validator, so I
  can't check that no badge with this name exists. GitHoney finds a badge
  by its name, so a second one would be mixed up with the first. Do you
  still want me to prepare this mint?" Prepare it only when the operator
  says yes.
- `pending-mint-utxo`: ask the user. When they cannot say, say: "I need to
  know whether a badge policy is waiting to mint from a UTxO in your
  wallet. This transaction picks its inputs from your wallet and could
  spend that UTxO, after which the policy could never mint. Tell me that
  none is waiting, or which UTxO it is." Prepare it only when they say none
  is waiting.
- `funding-utxo`: read the UTxO the operator names from their wallet or a
  chain explorer. When it cannot be read, say: "I can't read the UTxO you
  named, so I can't check that it is unspent and holds about 5 ADA
  (5,000,000 lovelace) for this mint. Tell me its value from your wallet."
- `settings-datum`: read the settings UTxO the deployment names on a chain
  explorer and decode its datum. When it cannot be read, say: "I can't read
  GitHoney's settings for this deployment, so I can't confirm that your
  wallet is the operator wallet the badge validator accepts."
- `badge-state`: read the UTxO from a chain explorer: its reference, its
  address, its value and, for a badge, its decoded datum. When it cannot be
  read, say: "I can't read this badge's current state, so I can't prepare
  this transaction. It spends that exact UTxO, and a guess would be
  rejected."
- `badge-token`: read the token from the user's wallet or from their address
  on a chain explorer. When it cannot be read, say: "I can't see which badge
  token your wallet holds, so I can't prepare this transfer. Tell me the
  token's policy ID and asset name from your wallet."
- `recipient-badge-balance`: read the recipient's address on a chain
  explorer for that policy ID and asset name. When it cannot be read, say:
  "I can't check whether this person already holds the badge, and a second
  award would use up one of its fixed tokens. Do you still want me to
  prepare it?" Prepare it only when the user says yes.

## After preparation

The result is an unsigned transaction and a summary decoded from its bytes.
Tell the user what the summary shows, by transaction:

- `mint_badge`: the spent `utxo_ref`; one reference NFT and the fungible
  badge tokens minted under the deployment's badge policy; the reference NFT
  with the badge datum at the badge validator; the tokens at the
  badge-token wallet; the change to the operator.
- `update_badge`: the badge UTxO spent and recreated at the badge validator
  with the same value and the new datum; the operator's UTxO spent for the
  fee and its collateral; the settings UTxO as a reference input; the
  operator as a required signer.
- `pay_badges_to`: the badge-token wallet's two spent UTxOs; one badge token
  and its minimum ADA to the recipient; the rest back to the badge-token
  wallet.
- `collect_badge_utxos`: the collected UTxO and the operator's UTxO spent
  for the fee, and its collateral; their value paid to the operator; the
  settings UTxO as a reference input; the operator as a required signer.

Check the summary before you report it: the reference NFT of a `mint_badge`
and the recreated badge of an `update_badge` must go to the badge
validator's address you worked out, and when a `mint_badge`'s minted policy
ID equals the badge validator's script hash, or step 5 found the policy to
be the badge validator, tell the user not to sign, for the reason in Before
you start, step 5.

For `update_badge`, `collect_badge_utxos` and `pay_badges_to`, list the
UTxOs the transaction spends and its collateral, and check that none of
them is a UTxO a badge policy is waiting to mint from (Before you start,
step 6). When one is, tell the user not to sign: it would end that policy
for good.

The summary shows what these bytes would do. It does not prove that the
badge validator or the minting policy accepts them, or that every output
holds its minimum ADA; those are checked only when the transaction is
submitted, and a transaction a script rejects loses its collateral. It does
not prove that a spent UTxO is still unspent when the user signs either: if
another transaction spends it first, rebuild from its new state.

Tell the user to check in their wallet, before signing, that it is on the
deployment's network, that the assets they send and receive match what they
asked for, and that the fee and collateral are acceptable.

Say plainly that nothing was signed or submitted: no badge, token or ADA
moves until the user signs and submits in their wallet.

## Do not

- Do not invent a value: no address, key, UTxO, asset name, policy ID,
  amount, metadata value or version. Ask the user or read it from the
  sources above.
- Do not say a transaction is complete, signed or submitted; you prepared an
  unsigned transaction.
- Do not choose a network silently. When the network is unclear, ask.
- Do not pay `Registry` to any address but the enterprise address of the
  badge validator's script hash, and do not use an address from the
  operator's records without their confirmation.
- Do not suggest any transaction that spends `utxo_ref` other than the mint
  itself, including a send from the operator's wallet to split it.
- Do not prepare `update_badge`, `collect_badge_utxos` or `pay_badges_to`
  from a wallet holding a UTxO a badge policy is waiting to mint from.
- Do not prepare `update_badge` or `collect_badge_utxos` for anyone but
  GitHoney's operator.
- Do not prepare `mint_badge` when the deployment's badge policy is the
  badge validator, or pick its `utxo_ref` yourself.
- Do not drop or rewrite metadata the operator did not ask to change in an
  `update_badge`, or make any value longer than the one it replaces.
- Do not award a badge to someone who already holds it without the user's
  confirmation.
- Do not collect a UTxO holding a badge's reference NFT before telling the
  operator that its metadata leaves the validator for good.
- Do not ask for a seed phrase, mnemonic or private key, and refuse one if
  offered.
