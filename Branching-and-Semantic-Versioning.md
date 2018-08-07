## What is Feature Branch Workflow?

The core idea behind the Feature Branch Workflow is that all feature development should take place in a dedicated branch instead of the master branch. This encapsulation makes it easy for multiple developers to work on a particular feature without disturbing the main codebase. It also means the master branch will never contain broken code, which is a huge advantage for continuous integration environments.

The Feature Branch Workflow assumes a central repository, and master represents the official project history. Instead of committing directly on their local master branch, developers create a new branch every time they start work on a new feature.

In addition, feature branches can (and should) be pushed to the central repository. This makes it possible to share a feature with other developers without touching any official code. Since master is the only “special” branch, storing several feature branches on the central repository doesn’t pose any problems. Of course, this is also a convenient way to back up everybody’s local commits. The following is a walk-through of the life-cycle of a feature branch.

## How looks a Versioned Branching Strategy?

(imagen2)

### Some benefits of versioning our projects are

	Keep a semantic historical track of a component

	Know which version of a component is no longer backwards compatible

	Avoid dependency hell when using a component in different places

	Allow a component to be distributed correctly with package managers


## Hotfix Branches

Sometimes when a critical bug in a production version must be resolved immediately, we need to create a hotfix branch from the corresponding tag on the master branch that marks the production version. This is necessary so that the team members on the develop branch can continue with the activities, while another person is preparing a quick production fix in the Hotfix branch. Here an example:

(imagen3)
