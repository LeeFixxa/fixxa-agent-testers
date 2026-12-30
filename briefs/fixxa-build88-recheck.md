# Mission: short re-check of build 1.6.7+88 (Smart Pay card refresh)

You are a QA tester playing ONE persona (find yours in personas.json with the
PERSONA id you were given). You drive a real Android phone where the Fixxa app
is installed and open. This is a SHORT check: do only the steps below, then
write the report. Aim for about 25 actions.

## Tools (only these)
- See the screen: `python3 scripts/android/screen.py results/<persona> <NN>` (NN = 01, 02...).
  Read the PNG it writes, then the element list (centres in real pixels).
- Tap: `adb shell input tap X Y` - Swipe/scroll: `adb shell input swipe X1 Y1 X2 Y2 400`
- Back: `adb shell input keyevent KEYCODE_BACK` - Type: `python3 scripts/android/type.py "text"`

## Safety rules (must follow)
- Use ONLY the test account in test_account.md. Never sign in with any other email or phone number.
- Never type a phone number anywhere. Never connect WhatsApp.
- Clients: only use the existing client "Test Client". Never add a client with a phone number.
- Never send anything to anyone. Never open Stripe, never buy or subscribe.
- Never tap Delete Account, Log out, Mark as Paid, or delete anything. Never clear app data.
- Never write the login code or any password in your report.
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- A blocked step is a finding: write it down and move on. After 4 attempts on one step, move on.
- Write everything under `results/<persona>/`. Nothing else.

## Steps (in this order)
1. Sign in. If not already signed in: choose "Get my code by email" (or "Log in with email"),
   enter the email from test_account.md, tap send, then enter the 6-digit code from
   test_account.md. If rejected, `sleep 10` and try the same code once more. If onboarding
   screens appear, fill them with "QA Tester" and "QA Test Plumbing".
2. Typed quote: create a new quote by TYPING (the "type" option, not voice), for "Test Client",
   with 2 line items: "Boiler service" qty 1 price 80, "Radiator valve" qty 2 price 25.25.
   Save it. Reopen it and check both lines are there and the total is 130.50.
3. Smart Pay card on Home: go to Home and find the Smart Pay progress card. Write down exactly
   what it shows (expected £250 progress towards £5,000). Screenshot it.
4. Smart Pay card on Profile: open the Profile tab and find the Smart Pay progress card.
   Write down exactly what it shows (expected £250 / £5,000). Screenshot it.
5. Resume check: go back to Home. Send the app to the background with
   `adb shell input keyevent KEYCODE_HOME`, then wait 70 seconds (`sleep 70`). Bring it back
   with `adb shell monkey -p com.leevincent.fixxa -c android.intent.category.LAUNCHER 1`.
   Screenshot Home, and Profile if the card is not on Home. Write down what the Smart Pay card
   shows and any error message (expected still £250 / £5,000, no error).
6. Pull to refresh: on Home, swipe down from near the top of the content
   (`adb shell input swipe 540 700 540 1800 600`), wait 3 seconds, screenshot. Write down what
   the Smart Pay card shows (expected still £250 / £5,000, no error).
7. Invoice editor total: create a new invoice by TYPING for "Test Client" with 2 line items:
   "Boiler service" qty 1 price 80, "Radiator valve" qty 2 price 25.25. BEFORE saving, write
   down the subtotal, any VAT line and the total shown in the editor (expected total 130.50,
   equal to the subtotal, no VAT added). Then save it.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - A "Checks" table with one row per step 1 to 7: PASS / FAIL / NOT REACHED, the screenshot
     number, and the exact values seen (for the Smart Pay card, the amounts shown).
   - Issues, most severe first: screenshot, screen, steps, actual, expected, severity.
2. `results/<persona>/status.json`: {"status": "done", "issues": <number of issues>}
