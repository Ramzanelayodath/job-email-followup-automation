# Prompt: Job Email Follow-up Automation

This is a shorter, clean version of the prompt I use. Replace the parts in `[brackets]`.

---

Use the Gmail connector for my account. Today's date is the date this run starts, in the `[your time zone]` time zone.

Do two separate checks each day: silent applications and past interviews.

## 1. Approval rule

Before sending anything, do all the searching and checking first. Then show me the full list of planned follow-ups. For each one, show:

- recipient address
- which check it came from
- role and company, if known
- date of my last message
- follow-up number, such as "2 of 3"
- why it is due

Also list the people you skipped and why, and any case you are not sure about.

Then STOP. Send nothing until I approve in this session. If nobody approves, send nothing. After I approve, send only to the approved addresses.

## 2. Do-not-contact list

Never write to these addresses:

- `[name@example.com]`

## 3. Sort each reply

Put every reply into one group:

- **Auto-reply:** out of office, mailbox not monitored. Treat the thread as if there was no reply.
- **Final answer:** a rejection, an offer, an interview or a next step. Stop follow-ups for this thread. If they asked me for something, mark it "needs your personal reply".
- **Soft reply:** "we will update you", "resume shared with the team". Restart the 7-day wait and allow up to 2 more follow-ups.

## 4. Failed emails

Look for delivery-failure messages before planning any follow-up.

- If the thread has another address that works, use that one.
- If not, stop follow-ups for that thread.
- Never keep trying an address that bounced.

## 5. Timing and limits

| | Applications | Interviews |
|---|---|---|
| First follow-up | 7 days after applying | 1 day after the interview |
| Wait between follow-ups | 7 days | 7 days |
| Most follow-ups | 3 | 2 |

Stop following up on an application after 6 weeks if no person has ever replied.

## 6. Check 1: applications

Search my Sent folder for job applications from the last 60 days. Open each full thread, because search previews can miss messages. Apply the rules above and add the due ones to the list.

## 7. Check 2: interviews

Search my inbox for interviews with a confirmed date and time. Do not count "please pick a time" emails or test deadlines. Treat each interview round separately. Apply the rules above and add the due ones to the list.

## 8. Writing rules

- Send at most one email to each recruiter per day. If several roles are due, name them all in one email.
- Never send the same text twice.
- Name the role. Keep it to 2 to 4 short, polite sentences.
- Make the last follow-up a kind closing note.
- Sign off as `[your name]`.

## 9. Daily summary

Send me a notification with the planned emails, the threads that reached their limit today and any new failed addresses. If nothing changed, one line is enough.
