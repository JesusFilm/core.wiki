# Principles
The presets were designed according to the following thoughts and principles:

GitHub Labels are used for both Issues and Pull Requests (PR), therefore the label context should be agnostic.

- An Issue/PR without labels should not require labels to solicit attention, therefore the default state should be label-less.
- Issue/PR labels should only provide important context; priority, effort and the state of solution and/or decision-making.
- 'High Priority', sure, but 'Low Priority' is a joke; go label-less instead.
- Labels and their associated colors should have a logical connection that is intuitive at-a-glance.
- Labels should be lowercase. It’s easier to type and less competitive with Label-names.
- Prefixes matter. Labels get chaotic without them. The chosen are;
  - effort = relative effort involved, fibonacci from 1 to 13
  - priority = designate immediacy; now, 2day or soon
  - state = describe decision; approved, blocked, inactive or pending
  - type = describe type; bug, chore, discussion, docs, feature, fix, security, testing
  - work = describe situation; chaotic, complex, complicated or obvious
- The only labels without prefixes are; breaking, good first issue, greenkeeper, help and semantic-release


Standard
Standard labels commonly used in most repositories.

Describes the relative effort to complete an issue or pull request.

Priority labels, but focused on describing the immediacy of attention required.	Describes the decision state of the issue or pull request.	Describes the type of issue or pull request.	Describes the kind of work involved in resolving the issue, using the Cynefin framework.
Standard Labels	Effort Labels	Priority Labels	State Labels	Type Labels	Work Labels