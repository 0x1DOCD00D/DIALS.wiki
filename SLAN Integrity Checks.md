# SLAN Integrity Checks
Integrity checks on models or programs in such a domain-specific language can be performed along several dimensions that come directly from the DIALS diagram below.
![DIALS_Diagram.jpg](Images/DIALS_Diagram.jpg)

Below are the general integrity constraints that must be checked and validated by the DIALS compiler. 

1. Structural Consistency Checks  
   • Verify that all channels have properly defined endpoints, ensuring that every channel mentioned in a model is actually connected between two valid agents.  
   • Ensure that no agent references a non-existent channel or attempts to communicate on a channel that is never declared.  
   • Confirm that each agent is assigned a valid behavior (or state machine) and that no agent points to an undefined state or action. It is possible to automatically generate an empty behavior with a warning.  
   • Check that groups of agents are well-formed, meaning that membership is clearly specified and that no group references itself in a circular fashion. When a group references itself in a circular fashion, it means that in the model’s definitions of groups and their memberships, a particular group ends up being defined in terms of itself, directly or indirectly. For example, consider two groups, Group A and Group B. If Group A is defined as including Group B, and at the same time Group B is defined as including Group A, then each group’s definition depends on the other. This creates a loop or cycle in the group membership structure.

   A more direct scenario is if a group includes itself outright. For instance, if the definition of Group A says that one of the members is Group A itself, then it never finishes defining what Group A contains, since it keeps referring back to its own membership.    Such circular references are problematic because they prevent the model from having a clear, finite description of which agents belong to which groups. Without a well-founded structure (one that does not loop back on itself), it is impossible to resolve the group memberships and properly understand the organization of the system.

2. Type and Interface Checks  
   • If message types or structures are defined, verify that the types of messages sent and received via each channel are consistent and match the channel specification.  
   • Ensure that agent behaviors do not violate type constraints, such as sending a message of a type not accepted by the receiving endpoint.

3. Behavioral Coherence Checks  
   • Validate that each state machine defining agent behavior is complete and deterministic within its specification. For example, check that for every expected input or output event, there is a defined transition or handler.  
   • Check that each transition in an agent’s state machine leads to a valid, defined state and that there are no dead-end transitions or unreachable states.

4. Communication Safety Checks  
   • Confirm that each communication action (send or receive) is matched with a corresponding action on the other end of the channel.  
   • Check that no messages are sent on channels that the receiving agent cannot handle, avoiding potential deadlocks or runtime errors due to unexpected messages.

5. Liveness and Deadlock Analysis  
   • Perform static analyses to detect potential deadlocks, where agents are waiting indefinitely for messages that will never arrive.  
   • Check that there are no indefinitely blocked communications or states from which progress is impossible.

6. Resource and Naming Checks  
   • Verify that names of channels, agents, and groups are unique and do not conflict.  
   • Confirm that there are no dangling references to channels or agents that were once defined but removed, leaving orphaned connections.

By performing these types of integrity checks, the DIALS’  analyzer can help ensure that any model of a distributed system is well-formed, consistent, and free of common design errors before it is ever executed.

Some integrity checks that can be performed on the agent's state machine include the following.

1. Ensure that each state has a well-defined set of outgoing transitions, and no transition leads to a non-existent state.
2. Verify that for each expected event type (message, timeout, or a specified value being set), the corresponding transition is defined. This means that if a state expects a certain input event to advance, that event must indeed trigger a transition.
3. Check that there are no unreachable states, meaning every state should be reachable from the initial state through some combination of valid transitions.
4. Confirm that there are no dead-end states that do not lead to further transitions, unless such terminal states are explicitly intended by the model.
5. Verify that transitions triggered by timeouts, messages, or assigned values are well-structured and cannot lead to ambiguous results. For example, ensure that a single event cannot trigger multiple conflicting transitions from the same state. Conflicting transitions occur when two or more transitions from the same state can be triggered by exactly the same conditions, making it unclear which transition should actually be taken. Here are a few examples.
   - Conflicting message-based transitions  
     Suppose the agent is in State Waiting, and it is expecting a message on a channel called channelA. Consider the following transitions defined for State Waiting:  
     • On receiving MessageType X from channelA, transition to State Processing.  
     • On receiving MessageType X from channelA, transition to State Error.

     Both transitions trigger on receiving the same message type from the same channel while the agent is in the same state. This creates a conflict because the agent has no way to decide whether it should go to State Processing or State Error upon receiving MessageType X.

   - Conflicting timeout transitions:  
     Suppose the agent is in State Idle and a timer expires:  
     - On timeout event TimerExpired, transition to State Retry.  
     - On timeout event TimerExpired, transition to State Failed.
     Here, the identical timeout event (TimerExpired) triggers two different transitions from State Idle. Since both apply simultaneously, the agent cannot determine which transition to follow.

   - Conflicting value-based transitions:  
   Suppose the agent sets a certain variable in the previous state, and now in the current State Checking it evaluates that variable:  
     - If variable result is set to true, transition to State Approved.  
     - If variable result is set to true, transition to State Denied.

   Even though this example uses a condition rather than an input event, it still represents a conflict. The same condition (variable result is true) leads to two different possible next states, creating ambiguity. In each of these examples, the problem is that the same input trigger or condition leads to multiple possible transitions within the same state, resulting in a state machine that cannot unambiguously determine its next step.

6. If state transitions depend on certain values being set in a previous state, confirm that these values will always be assigned before reaching the dependent state.
7. Check for loops or cycles that could cause the state machine to become stuck waiting on conditions that never occur, leading to potential deadlocks.
8. Confirm that the ordering of timeouts, messages, and assigned values is coherent and consistent, preventing situations where a transition expects information that could never have been produced by the previous state.

In each agent a certain behavior is associated with some types of messages that this agent receives. Additional integrity checks can be performed on agents with respect to messages that can trigger their behaviors. Some additional integrity checks for message-triggered behaviors in agents include:

1. Message Type Validation  
   • Confirm that every message type that the agent expects is actually defined and known to the overall system.  
   • Ensure that the agent does not rely on undefined or obsolete message types.

2. Message Source Validation  
   • Verify that for every message type the agent expects, there exists at least one other agent or component in the model capable of producing that message type.  
   • Check that message channels and directions are consistent; for example, ensure that a given message type is only expected on a channel that has a matching sender endpoint.

3. Message Field and Format Consistency  
   • If messages have a structured format (with fields and data types), confirm that the agent’s handling logic aligns with the defined message schema.  
   • Ensure that the agent does not assume fields that do not exist or ignore required fields that must be processed.

4. Alignment with State Machine Triggers  
   • Verify that the message types the agent expects match the triggers that appear in the agent’s state transitions. For instance, if the agent’s state machine specifies that receiving MessageA triggers a transition, ensure that MessageA is indeed listed as a valid input message and can be received on the relevant channel.

5. Completeness of Message Handlers  
   • Confirm that the agent defines handling logic for all message types that it is expected to receive. Having a message type appear in a specification but never handled can cause ambiguous behavior.  
   • Ensure that each handled message type leads to a valid transition or action and does not leave the agent in an undefined state.

6. Absence of Orphaned or Unused Messages  
   • Check for message types that the agent declares as relevant but never actually uses or that are never produced by any other agent, thus eliminating pointless complexity.

By verifying these aspects, one ensures that each agent’s behavior aligns with the messages it can receive, preventing communication mismatches, unreachable transitions, or runtime errors related to unexpected or improperly structured messages.

Recall that a resource is essentially a storage agent that can be defined globally or locally. A resource can also generate numbers based on some assigned probability density function. Resources can be accessed via behaviors that store and retrieve numbers from these resources. Integrity checks on resources revolve around ensuring that each resource is well-defined, accessible, and used consistently within the model. Below are some possible integrity checks.

1. Resource existence and scope checks. Verify that each reference to a resource is matched by a definition of that resource. For example, ensure that a globally defined resource actually appears in the global resource list and that a locally defined resource exists within the scope of the agent or behavior that uses it.

2. Access permissions and ownership. Confirm that no agent or behavior tries to access a resource that it does not have permission to use. If the model specifies certain agents as owners of local resources, ensure that only those agents can access or modify the resource.

3. Probability distribution validity. When a resource generates numbers according to a specified probability density function, check that the function is well-defined and valid. For instance, confirm that the probability density integrates or sums to one, that no negative probabilities are assigned, and that the function parameters are within allowed ranges.

4. Consistency of data flow. If the model prescribes a certain sequence of operations (for example, first retrieving a number, then processing it, and then storing a result back), verify that the behaviors follow this sequence. Ensure that no retrieval occurs before the resource is initialized or that no overwriting occurs before the previously stored value has been used as intended.

5. Absence of resource conflicts. Check that multiple behaviors or agents do not simultaneously write conflicting values to the same resource without proper synchronization. If the model includes locking or serialization rules, confirm that these rules are followed so that data races or overwrites do not occur.

6. Handling of out-of-range or unavailable data. If a resource can sometimes fail to produce a number or if it can run out of data, confirm that the agent or behavior properly handles these cases, for example, by transitioning to an appropriate error state or waiting for the resource to become available again.

By ensuring that all references to resources are valid, that the resource values and probability distributions adhere to the specified constraints, and that the sequences of reading and writing to resources are followed as intended, these integrity checks help maintain consistency, correctness, and reliability in the model.