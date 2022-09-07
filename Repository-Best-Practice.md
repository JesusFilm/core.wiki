The Software Development Life Cycle Jesus Film uses is [Shape Up](https://basecamp.com/shapeup). As our SDLC we make several references to it in our documentation. If you have not already, it is encouraged to read through that before consuming the following material.

# Branches

When starting on a new feature, bug-fix, refactor you must create a new branch to commit your work to. Once you've completed the work and made several commits. You'll then need to raise a PR to merge that work back into the main branch.

## Naming your branch

Your branch should take the following format: YY-CY-FN-type-summary where:
* `YY` is the short-form year
* `CY` is the cycle number with a leading zero if necessary
* `FN` is your first and last initial
* `type` is the type of issue being addressed (see the label group types below)
* `summary` is a two to four word dash-separated summary of the issue being addressed

For example 22-01-TN-fix-wrong-user-names.

Periodically old branches not being worked on will be deleted. We use the YY-CY to determine if it should be removed.

### Feature branches

Features branches take on the format: feature/YY-CY-FN-summary
* `feature/` denotes it's a feature branch
* `YY` is the short-form year
* `CY` is the cycle number with a leading zero if necessary
* `FN` is your first and last initial
* `summary` is a one to four word dash-separated summary of the issue being addressed

For example feature/22-06-ZL-templates.

# Commit Messages

Your commit messages must be structured according to [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/).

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
| Standard                                                     	| Effort                                                                                  	| Priority                                                                        	| Type                                                                                                                                                                               	|
|--------------------------------------------------------------	|-----------------------------------------------------------------------------------------	|---------------------------------------------------------------------------------	|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|
| Standard labels that are commonly used in most repositories. 	| Describes the relative effort to complete an issue or pull request.                     	| Priority labels, but focused on describing the immediacy of attention required. 	| Describe the type of issue or pull request.                                                                                                                                        	|
| * breaking<br>* good first issue<br>* help                   	| * effort: 1<br>* effort: 2<br>* effort: 3<br>* effort: 5<br>* effort: 8<br>* effort: 13 	| * priority: now<br>* priority: soon<br>* priority: 2day                         	| * type: build<br>* type: chore<br>* type: ci<br>* type: docs<br>* type: feat<br>* type: fix<br>* type: perf<br>* type: refactor<br>* type: revert<br>* type: style<br>* type: test 	|

See label descriptions here: https://github.com/JesusFilm/core/labels

# Pull Requests

The primary purpose of a pull request is to make sure that the overall code health of the Jesus Film Project's codebase is improving over time. All of the tools and processes of a pull request are designed to this end.

Your code must pass all checks before it will be reviewed.

We've adopted [The Standard of Code Review](https://google.github.io/eng-practices/review/reviewer/standard.html) put forward by Google. Please note that when Google refer to CL (changelist) we take it to mean PR (Pull Request). Two documents worthy of your time are:

* [Reviewers: How to do a code review](https://google.github.io/eng-practices/review/reviewer/)
* [Authors: getting through code review](https://google.github.io/eng-practices/review/developer/)

## Naming your PR

* Primary type with colon should be at start of PR name.
* Short summary of what is being done.
* Complete sentence, written as though it was an order.

Try to keep your name short, focused, and to the point. The clarity and utility to the reader should be the top concern.

By tradition, the name of a PRis a complete sentence, written as though it were an order (an imperative sentence). For example, say "chore: Delete the FizzBuzz RPC and replace it with the new system.” instead of "Deleting the FizzBuzz RPC and replacing it with the new system.”

## Labelling

It is important that you monitor your PR and apply the appropriate labels as described above.

## Projects

As a mono-repo, there are many projects contained in this repository. You must add the appropriate user-facing project tag that your PR is primarily affecting. There are some times however when your PR is more general in nature. For these PRs you can tag them with the core project.

## Milestone

As per Shape Up we make use of cycles and cooldowns and make references to these as milestones. You must add the related milestone tag to your PR. For Example `2022 - 02 Cycle` or `2022 - 02 Cooldown`.

## Assignee

You must tag the person responsible for merging this PR. Typically this is going to be the Author (if the author is a Senior Engineer) or a Senior Engineer in your cycle pitch team.

## Code Review

As a reviewer doing a code review, you must make sure that:

* The code is well-designed.
* The functionality is good for the users of the code.
* Any UI changes are sensible and look good.
* Any parallel programming is done safely.
* The code isn’t more complex than it needs to be.
* The developer isn’t implementing things they might need in the future but doesn’t know they need now.
* Code has appropriate unit tests.
* Tests are well-designed.
* The developer used clear names for everything.
* Comments are clear and useful, and mostly explain why instead of what.
* Code is appropriately documented (generally in g3doc).
* The code conforms to our style guides.
