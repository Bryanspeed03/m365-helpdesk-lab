# Microsoft 365 Help Desk Lab

I set up a Microsoft 365 Business Premium trial for a fake company, Davila IT Lab, and worked through six common help desk tickets. The users are made up (Steve Rogers and Natasha Romanoff). For each one I played both sides: the user with the problem and the IT person fixing it.

Some of these didn't go to plan. I left those parts in, because that's where I learned the most.

**Tools:** Microsoft 365 admin center, Microsoft Entra ID, Exchange admin center, Outlook on the web, Microsoft Authenticator

| # | Ticket | What it covers |
|---|---|---|
| 1 | [New hire](#ticket-1-new-hire) | Creating a user, licenses |
| 2 | [Forgot password](#ticket-2-forgot-password) | Password reset |
| 3 | [New phone](#ticket-3-new-phone) | MFA |
| 4 | [Team inbox](#ticket-4-team-inbox) | Shared mailbox, permissions |
| 5 | [Someone quit](#ticket-5-someone-quit) | Offboarding |
| 6 | [Can't log in](#ticket-6-cant-log-in) | Sign-in logs |
| + | [Deleted by accident](#bonus-deleted-by-accident) | Restoring a deleted user |

---

## Ticket 1: New hire

**Problem:** Steve Rogers starts today. He needs an account and email, with no admin access.

**Fix:** I added him in Active users with the username `steve.rogers` and gave him a Business Premium license. Later I did the same for Natasha.

**How I knew it worked:** Both users showed up with a license, and I signed in as each of them and opened their inbox.

**What I learned:** I closed the page before saving Steve's temporary password, so he couldn't sign in. That turned into ticket 2.

![Steve in the user list with a license](images/ticket1-user-list.png)
![All three users](images/ticket1-all-users.png)

## Ticket 2: Forgot password

**Problem:** Steve can't sign in because he doesn't have his password.

**Fix:** I reset his password from Active users and signed in with the new one.

**How I knew it worked:** I got into his inbox.

**What I learned:** Save the temporary password before closing the window. At a real job I would also make sure the person asking is really Steve before resetting anything, because people pretend to be employees to get into accounts.

![Password reset](images/ticket2-password-reset.png)
![Steve's inbox](images/ticket2-steve-inbox.png)

## Ticket 3: New phone

**Problem:** Natasha got a new phone, and her old one is gone. She can't approve her two-step login.

**What I checked:** Natasha wasn't asked to set up MFA when she first signed in, so I turned it on for her account. After she "lost" her phone, I looked at her authentication methods in Entra. The old phone was still listed.

**Fix:** I got her set up again with Microsoft Authenticator.

**How I knew it worked:** I signed in as her and opened her inbox.

**What I learned:** Deleting the account from the Authenticator app did not take the phone off her Microsoft account. IT has to clear it from the admin side. Bigger companies usually turn on MFA for everyone with Conditional Access instead of one user at a time.

![MFA turned on for Natasha](images/ticket3-mfa-enabled.png)
![Natasha's authentication methods in Entra](images/ticket3-auth-methods.png)

## Ticket 4: Team inbox

**Problem:** Steve and Natasha both need to read and answer email sent to `missions@`, using their own logins.

**Fix:** I made a shared mailbox and gave both of them two permissions in Exchange:

- **Read and manage (Full Access)** lets them open the mailbox
- **Send as** lets them reply as missions instead of as themselves

**How I knew it worked:** I sent a test email to missions, and the reply came back from Missions, not from the person who wrote it.

**What I learned:** The mailbox didn't show up by itself in Outlook on the web. I had to add it to each user's folder list. A shared mailbox also normally doesn't need its own license.

![Permissions on the missions mailbox](images/ticket4-delegation.png)
![Reply sent as Missions](images/ticket4-reply-as-missions.png)

<img src="images/ticket4-mailbox-added.png" alt="Missions mailbox in Steve's Outlook" width="300">

## Ticket 5: Someone quit

**Problem:** Natasha's last day is today. She shouldn't be able to get into anything, but Steve needs to read her email, and the company wants her license back.

**Fix, in this order:**

1. Blocked her sign-in
2. Converted her mailbox to a shared mailbox
3. Gave Steve Full Access to it
4. Checked that Steve could read her email
5. Took her license away

**How I knew it worked:** Natasha got a locked account message when she tried to sign in, and Steve could open an email that was sent to her.

**What went wrong:** Steve got an error the first time he tried to open her mailbox. I checked that his permission was saved and that the mailbox was shared. Both were fine, so I waited instead of changing more things. It worked about an hour later.

**What I learned:** The license goes last. Taking it away before saving the mailbox could lose her email.

![Sign-in blocked](images/ticket5-sign-in-blocked.png)
![Natasha's mailbox converted to shared](images/ticket5-converted-mailbox.png)
![The error Steve got at first](images/ticket5-access-error.png)
![Steve reading Natasha's email](images/ticket5-steve-reads-email.png)
![Natasha can't sign in](images/ticket5-natasha-locked-out.png)

## Ticket 6: Can't log in

**Problem:** Steve can't sign in, and he's sure his password is right. (I blocked his account on purpose to set this up.)

**What I checked:** His sign-in logs in Entra, before changing anything. The failure reason was "The user account is disabled," error code 50057.

**Fix:** I unblocked his sign-in.

**How I knew it worked:** He could sign in again. Outlook took longer to let him back in than the sign-in page did.

**What I learned:** Check the log first. The message Steve saw said his account was "locked," which could sound like a password problem, but a reset wouldn't have fixed it. At a real job I'd also find out why the account was blocked before unblocking it, since it could have been on purpose.

![What Steve saw](images/ticket6-steve-locked-out.png)
![The reason in the sign-in log](images/ticket6-sign-in-log.png)

## Bonus: Deleted by accident

**Problem:** While working on ticket 4, I saw a user called missions in Active users, didn't know what it was, and deleted it. It was the account behind the shared mailbox.

**Fix:** I restored it from Deleted users. It gave me an error at first, but a few minutes later the user was back.

**How I knew it worked:** The mailbox was back in the Exchange admin center with both members still on it.

**What I learned:** A shared mailbox has its own user account. Check what an account is before deleting it.
