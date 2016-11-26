# Document states and state transitions

The schema below describes the document state transitions for all system objects.

![](https://raw.githubusercontent.com/ledgersmb/LedgerSMB/master/doc/document-states.png)

The states `Reposted` and `Voided` and the associated state transitions don't apply to non-financial-transaction elements. The `Posted` state should be considered `Approved` for non-financial-transaction elements.

## Transition descriptions

### Create

### Save

### Edit

### Delete

### Post

### Void/Reverse
Serves to nullify the effect of a previous financial transaction. `Void` applies to AR/AP transactions whereas `Reverse` applies to GL and payment transactions.

This state transition affects the state of the current transaction *and* generates a new transaction, which explains the `Void` state transition from the initial state.

### Repost

This state transition affects the state of the current transaction *and* generates two new transactions; one voiding transaction and a reposting transaction, which explains the two state transitions from the initial state.

## Approval

The state transitions
* Post
* Void
* Repost

may be subject to approval (through workflow configuration) to enforce peer review. Because of that, approval isn't a state in the document's state diagram.

## Non-approval

When peer review isn't desired, the difference between the `Saved` and `Posted` states is irrelevant in the presence of a `Repost` state transition. Configuration may combine these into a single `Post` state transition.

## Deprecation

The above schema deprecates the 'save-as-new' state transition, because it requires in-place editing of an existing document, which holds a high risk of inadvertently overwriting the document being edited.

