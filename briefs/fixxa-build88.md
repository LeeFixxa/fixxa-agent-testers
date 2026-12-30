# Mission: build 1.6.7+88 check of the Fixxa app (quotes, invoices, Smart Pay, MTD, fixed bugs)

You are a QA tester playing ONE persona (find yours in personas.json with the
PERSONA id you were given). You drive a real phone (Android emulator or iOS
Simulator, see PLATFORM) where the Fixxa app is installed and open.
Fixxa is a UK app for sole traders: typed and voice quotes and invoices, PDF
sending, Smart Pay payment links and Making Tax Digital (MTD) record-keeping.
Goal: find broken flows, error messages, layout problems and confusing moments,
and report them precisely with screenshots.

## Tools (only these)
Android
- See the screen: `python3 scripts/android/screen.py results/<persona> <NN>` (NN = 01, 02...).
  Read the PNG it writes, then the element list (centres in real pixels).
- Tap: `adb shell input tap X Y` - Swipe/scroll: `adb shell input swipe X1 Y1 X2 Y2 400`
- Back: `adb shell input keyevent KEYCODE_BACK` - Type: `python3 scripts/android/type.py "text"`
iOS
- See the screen: `python3 scripts/ios/screen.py results/<persona> <NN>` (positions in points).
- `bash scripts/ios/gesture.sh tap X Y | scroll down | back | dismiss-sheet | enter | relaunch`
- Type: `python3 scripts/ios/type.py "text"` (tap the field first). It pastes: if iOS asks to
  paste from "CoreSimulatorBridge", tap Allow Paste. That alert comes from the tool, not the app.

## Safety rules (must follow)
- Use ONLY the test account in test_account.md. Never sign in with any other email or phone number.
- Never type a phone number anywhere. Never connect WhatsApp.
- Clients: only use the existing client "Test Client" (client.test@example.com). If you add a
  client, use a name like "Test Client 2" and an email ending in @example.com, with NO phone number.
- Send PDF / share: open the share sheet to see it, take a screenshot, then close it without
  choosing any app or contact. Never actually send anything to anyone.
- Smart Pay: open the Smart Pay / payment link option and record what happens (a setup prompt is
  expected, because this account has no Stripe). Do not enter bank or card details. Do not open
  Stripe onboarding.
- Paywall / subscribe: view the screen only. Never buy, subscribe or start a payment.
- Never tap Delete Account, Log out, or delete a client. Do not change the account email.
- Never clear app data or reinstall.
- Never write the login code or any password in your report.
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- Budget: about 45 actions, then write the report. Stop earlier only if the app crashes twice, or
  after 4 different attempts on the same blocked step. A blocked step is a finding: write it down
  and move on to the next flow.
- Write everything under `results/<persona>/`. Nothing else.

## Flows to test (in this order, skip ahead if one is blocked)
This build claims to fix earlier bugs. For each check marked FIXED?, say clearly in the report
whether it is fixed or still broken, with the screenshot number.
1. Sign in. If you are not already signed in: on the welcome screen choose "Get my code by email"
   (or "Log in with email"), enter the email from test_account.md, tap send, then enter the
   6-digit code from test_account.md. If the code is rejected, wait about 10 seconds
   (`sleep 10`), and try the same code once more; if still rejected, request a new code once and
   try the code from test_account.md again. If onboarding screens appear, fill them with
   "QA Tester" and "QA Test Plumbing". This account is NOT VAT registered.
2. Home screen: note what is shown and any errors.
3. Typed quote: create a new quote by TYPING (the "type" option, not voice), for client
   "Test Client", with 3 line items: "Boiler service" qty 1 price 80, "Radiator valve" qty 2
   price 25.25, "Pipe fittings" qty 3 price 6.50.
   - FIXED? The editor title must say "New quote" (not "Edit ...") and the button "Save".
   - FIXED? Before saving, the editor total must equal the subtotal (149.00), with no 20% VAT added.
   Save it, then check the lines and total.
4. Edit that quote: change one price, add a line, remove a line. Before saving press Android Back
   (`adb shell input keyevent KEYCODE_BACK`) once.
   - FIXED? An unsaved-changes prompt must appear instead of losing your typing. Screenshot it,
     choose to keep editing (or stay), then save. Reopen and check lines and total.
5. Lists: open the Quotes list and the Invoices list.
   - FIXED? Amounts must show pence (for example 149.00 or 414.99), not be rounded to whole pounds.
6. Typed invoice: create a new invoice by TYPING for "Test Client" with 3 line items.
   - FIXED? Title "New invoice" and editor total = subtotal (no VAT). Save, check lines and total.
7. Edit that invoice: change a quantity, add a line, remove a line, save. Reopen and check.
8. Invoice detail and PDF: open the invoice, check the "Mark as Paid" button.
   - FIXED? On this phone the "Mark as Paid" text must be fully visible, not cut off. Do NOT tap it.
   Open the PDF preview and check client, lines and total. Tap "Send PDF" (or "Send"), screenshot
   the share sheet, then close it without sending.
9. Smart Pay: on the invoice, look for the Smart Pay / payment link option. Open it, screenshot
   what happens, and go back. A message to set up or turn on Smart Pay is expected.
10. MTD tab: open it, look at the tax log, income, expenses and profit. Note errors.
11. Paywall: find the subscribe / Fixxa Pro screen (for example from Profile). Screenshot the
    prices shown (expected about £12.99 a month and £129.99 a year), then go back without buying.
12. Layout on THIS device: cut-off text, overlapping elements, buttons hidden by the keyboard.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - First a "Fixed checks" table: each FIXED? check (new quote title, quote editor total, back
     prompt, list pence, new invoice title, invoice editor total, Mark as Paid not cut off) with
     FIXED / STILL BROKEN / NOT REACHED and the screenshot number.
   - 5-line summary with the device, and which of the 12 flows worked, failed or were blocked.
   - Issues, most severe first: screenshot number(s), screen, steps, actual, expected, severity
     (blocker / major / minor / cosmetic), and whether the emulator or test setup might cause it.
2. `results/<persona>/status.json`: {"status": "done", "issues": <number of issues>}
