# Brief: the login flow, nothing else

Read AGENT_BRIEF.md first: its tools, rules and final report all apply.
Only the mission changes. You do not explore the app: this run covers the
login flow only.

- Out of scope: everything behind the login. Once you are signed in (or once
  the login fails), do not open any other feature: go back and log out, and
  when the login flow is done, write the report.
## Test account (the team gives it to you)

- Address: FILL_IN_TEST_ACCOUNT (for example tester@example.com)
- Password: FILL_IN_TEST_PASSWORD
- Use only this account, never a real e-mail. If the two fields above are not
  filled in, no account exists yet: sign up first with the test address pattern
  of AGENT_BRIEF.md, then log out and test the login from there.

## Expected behaviour (the team's definition of "correct")

- Wrong password: FILL_IN (for example: an error message on the login screen,
  the fields stay filled, you are not signed in).
- Empty fields: FILL_IN (for example: the button is disabled, or both fields
  show a validation message).
- Correct credentials: FILL_IN (for example: you reach the main screen and it
  greets the account by name).
- Log out, log in again: FILL_IN (for example: the address is remembered, the
  password is not, and you are signed in again).

Report each difference from the above as an issue, with screenshots and steps,
like any other bug.

- Your mission, as your persona:
  1. Reach the login screen the way a new user would.
  2. Log in with a wrong password: note the error message and the screenshot.
  3. Log in with empty fields: note what happens.
  4. Log in with the test account. Then log out and log in once more: does the
     app remember the address, keep you signed in, or forget you? Note it.
  5. Check the login screen on THIS device: cut text, buttons hidden by the
     keyboard, large text sizes, dark mode contrast, translation, and the
     accessibility line of `screen.py` when it prints one.
- Budget: about 30 actions, then write the report. Stop earlier only if the app
  crashes twice, or after 4 different attempts on the same blocked step.
- Final report: the same files as in AGENT_BRIEF.md (`report.md`, `findings.json`).
