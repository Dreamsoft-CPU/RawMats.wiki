# Guidelines on GitHub
## Development Style
The project will follow feature branch development, where features shall be merged to the development branch as a whole, before being merged to the main. Feature branches should not be long-lived, and should only last less than 30 days without being pushed to the development branches.
## Merging
### Production Branch
The main branch will serve as the production branch, meaning that this will be the branch to be deployed on our hosting services. Making changes to this branch will require reviews from all members on the development team. There will be no direct commits on this branch, as enforced by our rules.

### Staging Branch
The staging branch will serve as the phase where tests and its following dependencies are removed. This is where actions are applied before it is finally merged to the main production branch.

### Development Branch
The development branch will be where all feature branches will be merged to. Features will require 2 reviews before being merged to the development branch. All tests will be conducted here as well, as this is where the setup files and testing dependencies are found.

## Branching
### Feature Branches
These are where most coding go. Direct commits to these branches will be allowed and will follow the format
`dev/<feature-name>`

Feature branches should only be based off the development branch, but branching from other feature branches are allowed but are to be kept clean and short-lived. Branches from feature branches should only be kept for 7 days at most.

## Commits
### Conventional Commit Format
Formats can be found [here](https://www.conventionalcommits.org/en/v1.0.0/#specification).

The most common would example would be
`feat: add <insert here>`
Verbs are to be kept in present form.

