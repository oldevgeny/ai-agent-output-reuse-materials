# Question bank design

The initial task is to build a schedule from a set of documents, recording each event's name, start date, venue, and stated admission terms. The follow-up task asks a different question about the same documents. In one condition, the agent works from the documents alone. In the other, it can also consult the completed schedule. Both conditions use the same criteria for a correct, well-supported answer.

The question types were defined in advance using the [Helsinki Linked Events specification](https://github.com/City-of-Helsinki/api-linked-events/blob/15d95d092cb1b21221a2f8d30584af2708e81ce4/linked-events.swagger.yaml), without selecting questions to match facts in a completed schedule. Each of the 24 question types is applied to each of 20 non-overlapping weeks. This yields 480 questions, not 480 independent observations.

| Split | Weeks | Questions |
| --- | ---: | ---: |
| Development | 10 | 240 |
| Validation | 4 | 96 |
| Test | 6 | 144 |
| **Total** | **20** | **480** |

Each week belongs to a single split. The test split covers different weeks but uses the same question types as the development split. It does not test whether an agent can generalize to unfamiliar question types.

The [two example questions](../examples/questions.csv) illustrate different reasons to return to the documents. A schedule can omit a session, or it can list every session but omit a detail the new question requires. A correct number alone does not show that the agent had enough evidence to rule out either problem.
