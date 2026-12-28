# Job Email Follow-up Automation

A daily AI workflow that checks my Gmail, finds job applications and interviews that need a follow-up, and prepares a list for me to approve. It sends nothing until I say yes.

Built with a Claude scheduled task and the Gmail connector. There is no code to deploy. The logic is in [`prompt.md`](prompt.md).

## The problem

When you apply for many jobs, it is hard to remember who replied, who did not, and when to write again. Doing this by hand is slow. It is also easy to write too often, or to write to someone who has already said no.

## How it works

```mermaid
flowchart TD
    A[Runs every morning] --> B[Read Gmail threads]
    B --> C{Any reply?}
    C -->|Rejection, offer or next step| D[Stop follow-ups]
    C -->|Email bounced| E[Use another known address or stop]
    C -->|Will update you soon| F[Restart the 7-day wait]
    C -->|No reply| G{Follow-up due and under the limit?}
    G -->|No| H[Skip today]
    G -->|Yes| I[Add to today's list]
    I --> J[Send me the list]
    J --> K{Do I approve?}
    K -->|Yes| L[Send the approved emails]
    K -->|No| M[Send nothing]
```

It makes two separate checks:

1. **Applications:** job applications I sent that have no answer yet.
2. **Interviews:** interviews with a confirmed date that have no answer since.

## Main rules

| Rule | Applications | Interviews |
|---|---|---|
| First follow-up | 7 days after applying | 1 day after the interview |
| Wait between follow-ups | 7 days | 7 days |
| Most follow-ups | 3 | 2 |
| Stops because of age | After 6 weeks with no reply | Not used |

## Safety features

- **I approve first.** The workflow builds the full list, then stops and waits.
- **It has limits.** Each thread has a fixed maximum, so nobody gets endless emails.
- **It understands replies.** It sorts each one as an auto-reply, a final answer or a "we will update you" message.
- **It handles failed emails.** It does not keep writing to an address that bounced.
- **It avoids duplicates.** A recruiter with several open applications gets one email, not many.
- **It has a do-not-contact list.** Anyone on it is always skipped.

## Tools

- Claude (scheduled task)
- Gmail connector
- Push notifications for the daily list

## Files

| File | What it is |
|---|---|
| [`prompt.md`](prompt.md) | The instructions Claude follows |
| [`sample-report.md`](sample-report.md) | An example of the daily list, with made-up data |

## Use it yourself

1. Connect Gmail to Claude.
2. Create a daily scheduled task.
3. Copy the text from `prompt.md` and replace the parts in `[brackets]`.
4. Check the first few lists carefully before you approve anything.

## Where else this can be used

The same pattern can work for other business follow-ups, such as unpaid invoices, sales quotes or supplier replies: read the thread, check the rules, prepare a message, ask a person, then send.

## Privacy

This is a clean public version. All real names, email addresses and companies were removed.
