# Aircall

Members call people and companies, add numbers to dialer campaigns and send SMS through workflows.
The workspace bearer token authenticates requests to the [Aircall API](https://developer.aircall.io)
at `https://api.aircall.io`. One webhook supplies workflow triggers, call activities and notes.
Use `/v2/users` for the user list because Aircall deprecated the v1 endpoint.

## Calls and notes

- Keep the events subscribed at connection time in sync with the shared handler. Recordings and
  voicemails can arrive after `call.ended`. AI summaries require Aircall's AI Assist add-on.
- On `call.ended`, match people by the counterparty's number. Upsert `aircall_calls` by
  `aircall_call_id` before writing notes. A retry can safely repeat the upsert. Track successful
  notes per person so a partial failure doesn't duplicate them.
- Put the agent's plain email in `participants` and, on outbound calls, `caller`. This lets Attio
  resolve a workspace member before falling back to a person. Record references only match people.
  Keep the agent out of `linked_records`.
- Add activity attributes without renaming or retyping existing ones. Disconnecting leaves the
  schema in place. Repair missing definitions on the first write and retry once. Return 500 for
  transient failures so Aircall redelivers.
- Activity writes can create a person for the agent, so the Attio token needs record write access.
  Redact phone numbers and email addresses from Attio errors.

## Aircall limits

- The company shares 120 requests per minute. The client already retries 429s using `Retry-After`.
- Aircall has no permanent call page. Notes can link to the recording asset page when available.
  Direct recording and voicemail URLs expire within an hour.
