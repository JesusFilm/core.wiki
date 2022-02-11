# Commit Messages

Your commit messages should be structured according to [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/).

The Conventional Commits specification is a lightweight convention on top of commit messages. It provides an easy set of rules for creating an explicit commit history; which makes it easier to write automated tools on top of. This convention dovetails with SemVer, by describing the features, fixes, and breaking changes made in commit messages.

Husky and commit-lint are installed to enforce the commit messages above.

# Labels
GitHub Labels are used for both Issues and Pull Requests (PR), therefore the label context should be agnostic.

- An Issue/PR without labels should not require labels to solicit attention, therefore the default state should be label-less.
- Issue/PR labels should only provide important context; priority, effort, and the state of solution and/or decision-making.
- High Priority, sure, but Low Priority is a joke; go label-less instead.
- Labels and their associated colors should have a logical connection that is intuitive at-a-glance.
- Labels should be lowercase. It’s easier to type and less competitive with Label-names.
- Prefixes matter. Labels get chaotic without them. The chosen are;
  - effort = relative effort involved, Fibonacci from 1 to 13
  - priority = designate immediacy; now, 2day or soon
  - state = describe decision; approved, blocked, inactive or pending
  - type = describe type; bug, chore, discussion, docs, feature, fix, security, testing
- The only labels without prefixes are; breaking, good first issue, and help

## Label Groups
### Standard
Standard labels that are commonly used in most repositories.

![github-labels-standard](https://user-images.githubusercontent.com/802117/153521860-eddd062a-ae72-4380-a9b7-c87488886099.png)

### Effort
Describes the relative effort to complete an issue or pull request.

![github-labels-effort](https://user-images.githubusercontent.com/802117/153522105-03219c4e-d9b1-4f65-b973-af0624a54e25.png)

### Priority
Priority labels, but focused on describing the immediacy of attention required.

![github-labels-priority](https://user-images.githubusercontent.com/802117/153522109-5dde18d4-41af-4f43-80d4-be5ea62f5a89.png)

### State
Describes the decision state of the issue or pull request.

![github-labels-state](https://user-images.githubusercontent.com/802117/153522129-a227436e-3521-42f3-aa18-32d399be6189.png)

### Type
Describe the type of issue or pull request.

![github-labels-type](https://user-images.githubusercontent.com/802117/153522139-28823bd8-7de2-4fca-bb60-40760867507b.png)

# Pull Requests (changelist)

The primary purpose of code review is to make sure that the overall code health of the Jesus Film Project's codebase is improving over time. All of the tools and processes of code review are designed to this end.

We've adopted [The Standard of Code Review](https://google.github.io/eng-practices/review/reviewer/standard.html) put forward by Google. Two documents worthy of your time are:

* [Reviewers: How to do a code review](https://google.github.io/eng-practices/review/reviewer/)
* [Authors: getting through code review](https://google.github.io/eng-practices/review/developer/)

## Naming your PR

* Short summary of what is being done.
* Complete sentence, written as though it was an order.

Try to keep your name short, focused, and to the point. The clarity and utility to the reader should be the top concern.

By tradition, the name of a PRis a complete sentence, written as though it were an order (an imperative sentence). For example, say "Delete the FizzBuzz RPC and replace it with the new system.” instead of "Deleting the FizzBuzz RPC and replacing it with the new system.”