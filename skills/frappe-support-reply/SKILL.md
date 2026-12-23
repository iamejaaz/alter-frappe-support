---
name: frappe-support-reply
description: Solve a Frappe helpdesk ticket end to end and draft the short customer reply. Runs frappe-support-diagnosis for the verdict, reproduces on the matching version bench when the verdict depends on it, prepares the fix when it is a real bug, then writes a plain reply and posts it only after a yes. Use when given a helpdesk ticket link or number and asked to check it, solve it, reply to the customer or draft the reply.
---

# Support ticket: solve, then reply

Two jobs, in order. The diagnosis is for the person handling the ticket. The reply is for the customer. Never mix them: the reply carries none of the analysis.

## 1. Solve

Run the **frappe-support-diagnosis** skill on the ticket. It owns the verdict rules, the version triage and the repro. On top of it:

- **Answer the customer's latest open asks**, not the description. Long threads collect several problems. List each open ask and give each its own verdict. Skip asks staff already closed in the thread. If the latest message is a staff question the customer has not answered, the verdict is "waiting on the customer": draft no reply unless asked.
- **Version first, from facts.** Use the version fields on the ticket. When the ticket has none, derive the version from evidence (traceback paths, Python version, the UI) and say it is derived. Never ask the customer for something their own logs already show.
- **Reproduce on the matching bench** when the verdict depends on it. Mock external services (mail, storage, sign-in providers) and shorten timeouts to force the failure, instead of saying it needs a real account.
- **Staff replies in the thread are claims.** "Please update to the latest version" is not a fix until `git log <their commit>..upstream/<branch> -- <file>` shows a change.
- **Read the screenshots.** The real traceback is often only there. Generic log lines are not causes.
- **Get the thread facts right** before any verdict: who opened it, who closed it and why, what staff already tried.
- **Find the existing fix and its backports live** with `gh pr list --search "<number> in:title,body"`. Note which pull requests are still open, so any release day in the reply is backed by a merge.

## 2. Fix (real bugs only)

Start only after the person handling the ticket says yes.

- **The cause must fit the customer's own setup.** Check it against every fact the ticket shows. A cause that needs a condition you could not confirm on their side is a guess: settle it before any pull request or "fixed" reply.
- Reuse framework helpers before writing new code. Grep for an existing one first.
- Work on a branch off the customer's release line in a separate git worktree. Never switch the checkout of a bench that is in use.
- Keep the fix to what the ticket asks. Prove it: the same repro fails before the change and passes with it.
- The customer's line needs its own pull request. If the fix is on develop only, prepare the backport, and reply only once the pull request for their version exists.
- No ticket number, customer name or security detail in a public pull request.

## 3. Reply

Load **plain-writing** if it is installed. First read earlier staff replies on the same ticket and keep that format.

Shape:

```
Hello,
<1 to 3 plain sentences: the verdict and what they do next>
<the pull request link on its own line, when there is one>
```

- Add "Sorry for the delay." after the greeting only when this reply itself is late: the customer's latest message is more than about two working days old, or it is a chase nobody answered. Check the dates every time.
- **Fixed and released:** "The issue has been fixed. You can update your bench and site to receive the fix." Then the link.
- **Fixed, not released yet:** say which release it will be in only when you were given that date. Otherwise say it is fixed and will be in an upcoming release.
- **Security ticket, fix not released:** say the issue is confirmed and the fix is in review, and that you will update them on the ticket once it is released. No details.
- **Not a bug:** state the cause in one plain sentence. "Customization", "custom app" or "configuration" is as deep as it goes.
- **Need something:** "Could you please ...". One ask per sentence.
- **Several asks:** one short paragraph each, in the customer's order. No lists.
- One link per fix, and it is the pull request for the customer's version.
- Never: headers, bold, bullets, function or file names, thanks for the report, "let me know if you have any questions".

Show the exact reply and **post only after a yes**. A reply to a customer cannot be taken back.

## 4. Post

With `frappectl` (alias `fr`) signed in to the helpdesk site:

```sh
# reply.json: {"message": "<p>Hello,</p><p>...</p><p><a href=\"<pr>\"><pr></a></p>"}
fr api "document/HD Ticket/<id>/method/reply_via_agent" -X POST --input reply.json
```

Then read the ticket back, check its status says it was replied to, and report the new message name.

## Output

1. The diagnosis block from frappe-support-diagnosis, one verdict per open ask.
2. Pull request links, if any.
3. The draft reply, ready to paste.

Keep it short. The reader wants the verdict and the draft, not the trace.
