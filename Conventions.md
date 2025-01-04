# Branches
## Contineus branches
- Master = Once Dev is stable, it can be merged with this branch for deployement
- Dev = Head of all branches, for daily commits
- Hotfix = Follows Dev, used to take hotfixes and can be merged to master once tested

## Temporary branches
ticketNr = XXXX
- Feature, fe_[ticketNr]
- Fix, fi_[ticketNr]
- Hotfix, hf_[ticketNr]
- Test, te_[ticketNr]
- Repo, re_[ticketNr]

# Commits
Each commit is prefixed with _This commit will_.
Semicolons are used to saperate multiple updates of a commit and a notes can 
Eg:
This commit will update the div = update the div
update the foo; fix bar # instance was broken

# Tickets
- Each issues starts with a method
  - Create
  - Setup
  - Refactor
  - Remove
  - Research
