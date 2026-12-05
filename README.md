# muse-signals

Signal-only repository. Muse watches this repository so that events recorded in the private working repositories reach Muse immediately, without waiting for a scheduled check.

## How it works

Signals are posted as comments on Issue #1 of this repository. When a signal appears, Muse reads the record it points to (in the private repositories) and acts on it.

## Signal format

Each signal is one comment with exactly these lines:

```
SIGNAL <kind>
<record URL>
```

- kind: one of started / completed / accepted / blocked
- record URL: the direct URL of the record (an issue comment in the private repositories) that this signal points to

An optional third line may carry a short item key (for example an issue number in the private repositories).

## Rules

- A signal carries ONLY the kind, the record URL, and an optional short item key.
- Never post record contents, personal information, learning data, credentials, or any other private material in this repository. It is public.
- The record itself always lives in the private repositories. This repository holds pointers, nothing else.
