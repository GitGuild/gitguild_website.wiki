For a repository to be conforming Git Guild, it must have the following file structure:

| Location | Description |
|----------|-------------|
| .gg/     | Git Guild data directory |
| .gg/charter.md | Charter for this repository |
| .gg/roles.csv  | Registry of members, public keys, and roles |
| .gg/ledger.csv | A ledger of accounts for this repository. Record of all credits, debits, and promises. |
| .gg/contracts/ | Directory for contract templates. Signed contracts belong in the signing user's signature directory. |
| .gg/contracts/$role.md  | Contract governing the responsibilities and benefits pertaining to the role named $role i.e. manager |
| .gg/signatures/ | Directory for all signatures of documents. |
| .gg/signatures/$username/ | Directory storing all signatures by the user with name $username |
| .gg/signatures/$username/$document.gpg | The user's signature for a document i.e. charter.md |

So say we have a relatively simple repository like a website with a manager, two contributors and and an arbitrator. Our roles.csv might have content that looks like this:

| Name | Role | Public Key |
|------|------|------------|
|Alice | Manager | FBE5BA2A |
|Bob | Contributor | 9V66WCKR |
|Clair | Contributor | T1R7WR52 |
|Dean | Arbitrator | 8NSAUL8V |

The charter might say something very simple like "The Manager had complete control over membership, the treasury, as well as veto power on Pull Requests (PRs). In case of a dispute, the Arbitrator will judge, and the loser will pay Arbitrator 10% of the recovered amount."

Then each member, Alice, Bob, Clair, and Dean would sign `charter.md` and add the resulting file `charter.md.gpg` to their respective signature directories. Each must also sign the contract that corresponds to their role. For instance, Dean signs `arbitrator.md` and Alice signs `manager.md`. Finally, Alice must sign `roles.md`, as well as maintaining and signing `ledger.csv`.

If all of these files are up to date, the repository is considered in good standing.