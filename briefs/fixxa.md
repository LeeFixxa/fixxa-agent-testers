# Mission: sanity check the Fixxa app (quotes, invoices, Smart Pay, MTD)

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
1. Sign in. If you are not already signed in: on the welcome screen choose "Get my code by email"
   (or "Log in with email"), enter the email from test_account.md, tap send, then enter the
   6-digit code from test_account.md. If the code is rejected, wait about 10 seconds
   (`sleep 10`), and try the same code once more; if still rejected, request a new code once and
   try the code from test_account.md again. Note anything confusing. If onboarding screens appear,
   fill them with "QA Tester" and "QA Test Plumbing".
2. Home screen: note what is shown, any errors, and the layout on this device.
3. Typed quote: create a new quote by TYPING (choose the "type" option, not voice), for client
   "Test Client", with 3 or more line items (for example: "Boiler service" qty 1 price 80,
   "Radiator valve" qty 2 price 25, "Pipe fittings" qty 3 price 6.50). Save it. Check all lines
   and the total are right.
4. Edit that quote: add a line, change the quantity or price of one line, remove one line, save.
   Reopen it and check the lines and total.
5. Typed invoice: create a new invoice by TYPING for "Test Client" with 3 or more line items.
   Save it. Check lines and total.
6. Edit that invoice: add a line, change a quantity or price, remove a line, save. Reopen and check.
7. Voice create: try creating a quote or invoice by voice. The emulator or simulator may have no
   microphone: note exactly what happens (permission prompt, error, nothing).
8. Invoice PDF: open the invoice preview/PDF and check it shows the right client, lines and total.
   Tap "Send PDF" (or "Send"), screenshot the share sheet, then close it without sending.
9. Smart Pay: on the invoice, look for the Smart Pay / payment link option. Open it, screenshot
   what happens, and go back. A prompt to set up Smart Pay is expected.
10. MTD tab: open it, look at the tax log, income, expenses and profit. Note errors or empty states.
11. Paywall: find the subscribe / upgrade / Fixxa Pro screen (for example from Profile or a
    subscription banner). View it, screenshot prices shown, then go back without buying.
12. Settings and profile: open the Profile tab, look at business details, and any settings such as
    VAT, bank details, logo, Smart Pay, Fixxa Credits and Mates Rates. Do not save changes unless
    needed; do not log out or delete.
13. Appearance: if the app has a dark mode or theme setting, try it. Otherwise note the theme this
    phone uses. Check contrast and readability.
14. Layout on THIS device: cut-off text, overlapping elements, buttons hidden by the keyboard,
    notch or home bar, large text sizes, small screens.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - 5-line summary with the device, and which of the 14 flows worked, failed or were blocked.
   - Issues, most severe first. For each: screenshot number(s), screen, steps to reproduce,
     actual result, expected result, severity (blocker / major / minor / cosmetic).
   - Say for each issue whether it might be caused by the emulator/simulator or test setup
     (for example no microphone, blocked hosts) rather than the app.
   - Device-specific layout problems (same format, shorter).
2. `results/<persona>/status.json`: {"status": "done", "issues": <number of issues>}
