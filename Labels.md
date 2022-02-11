# Labels
## Principles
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

## Label Groups
### Standard
Standard labels commonly used in most repositories.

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
Describes the type of issue or pull request.

![github-labels-type](https://user-images.githubusercontent.com/802117/153522139-28823bd8-7de2-4fca-bb60-40760867507b.png)

### Work
Describes the kind of work involved in resolving the issue, using the [Cynefin framework](https://en.wikipedia.org/wiki/Cynefin_framework).

![github-labels-work](https://user-images.githubusercontent.com/802117/153522147-d69e76b8-7e87-438d-947c-5141bbc133dc.png)
