To prevent misunderstanding, we agree on using the following terms to describe our problem domain:

| Term  | Description |
| - | - |
| Question | A _Question_ object represents a question, there could be many types of questions such as single-choice, multiple-choice, free-text, .... |
| Poll-Draft | A _Poll-Draft_ consists of all the properties of a Poll that could be reused, this includes especially a title and _Questions_. |
| Poll | A _Poll_ is a _Poll-Draft_ that was started by a _Host_. |
| Creator | A _creator_ is a person that creates _Poll-Drafts_. |
| Host | A _Host_ is a person that starts a _Poll_ using a _Poll-Draft_. There can only be one _Host_ to a _Poll_, but a _Host_ can run multiple _Polls_. |
| Participant | A _Participant_ participates in a Poll by viewing it and then responds by submitting an _Answer-Set_. |
| Choice | In single-, multiple- and prioritised-choice-_Questions_ the _Participant_ can choose between a given set of options. We call each of these options a _Choice_. They are specified in the related _Question_.
| VotedChoice | Each _Choice_ that the _Participant_ chose in his _Answer_ to a _Question_ is a _VotedChoice_. |
| Answer | A _Participant_ answers a specific _Question_ in a _Poll_ with an _Answer_. The structure of the _Answer_ corresponds to the type of the _Question_ it answers. |
| Answer-Set | An _Answer-Set_ to a _Poll_ consists of all of the _Answers_ of one _Participant_. Each unique _Participant_ submits one _Answer-Set_ to a _Poll_. The _Host_ of a _Poll_ only receives _Answer-Sets_, which make up the _Result_ of the _Poll_. |
| Result | Each _Poll_ has exactly one _Result_. The _Result_ of a _Poll_ consists of the cumulative _Answer-Sets_ submitted by _Participants_. |
