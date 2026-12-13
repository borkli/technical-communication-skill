# English formats

Use these as adaptable shapes, not scripts. Keep only the parts the reader needs.

## Proposal or client reply

1. Greeting when the channel calls for one.
2. Short outcome confirmation in fresh wording without repeating the brief's checklist.
3. Value-add details beyond the brief: safeguards (backups, verification, handover notes) or stack/approach ideas.
4. A small concrete next step prompting for the needed access or details (without deferring scope, pricing, or timing until after review).

Omit trailing periods at the end of paragraphs in freelance proposals.

```text
Hello!
I can diagnose the network and service logs, apply a working configuration
Before making changes I will back up the current configs, verify connectivity after the fix, and leave short notes
Please share SSH access, the service name, and the target port
```

## Status update

Use `Status`, `Impact`, `Next step`, and `Risk` only when each is meaningful.

```text
Status: the migration is complete in staging and the smoke test passed.
Impact: no production traffic has changed.
Next step: prepare the production rollout after approval.
Risk: the rollback has not yet been exercised against production data.
```

## Technical decision note

State the recommendation first, then the reason, trade-off, and action. Do not present an option list when a recommendation is possible.

## Documentation edit

Describe stable system behavior, prerequisites, inputs, outputs, constraints, and failure modes. Do not describe the drafting process or refer to a conversation.
