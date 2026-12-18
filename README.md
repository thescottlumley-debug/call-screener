# ARIA call screener

ARIA answers the office line on Telnyx, finds out who is calling and why, and
decides what to do with the call. It runs as a Flask app (`app.py`) behind two
Telnyx webhooks: `/webhook` for Call Control voice events and `/sms` for
Scott's text commands.

## How calls are handled

1. **Whitelist and VIP numbers** go straight to Scott, day or night.
2. **Confirmed spam** is hung up on, and Scott gets a text.
3. **After hours** (`QUIET_START_HOUR` to `QUIET_END_HOUR`) and **Do Not
   Disturb**: ARIA takes a voicemail. After hours, the message goes to the
   team member it is about, and homeowners also get a text with the website.
4. **Everyone else** has a short conversation with ARIA, which then:
   - **routes** the caller to the team (below),
   - **forwards** approved contacts and emergencies to Scott,
   - **relays** other real callers to Scott by text, and Scott replies
     FORWARD, VM, SCHEDULE, or a team keyword,
   - **schedules** a callback, takes a **voicemail**, or **blocks** spam.

## Team routing

| Route | Who | Calls about |
|---|---|---|
| homeowner | Rep assigned to the property, through the PTD app | a property, back taxes, a tax sale, an offer, a returned call |
| ann | Ann | billing, invoices, bookkeeping, vendors |
| kylie | Kylie | closings, documents, title |
| casey | Casey | lenders, investors, capital partners |

Callers who ask for Scott by name stay on his text flow.

Homeowner calls are transferred to `PTD_APP_INBOUND_NUMBER` with the caller's
own number as caller ID. The PTD app's inbound routing ("assigned user
first") matches that number to the property and rings the assigned rep.

A transfer rings for `TRANSFER_TIMEOUT_SECS` (20 by default). If nobody
answers, ARIA comes back on the line, takes a voicemail, and emails it to that
person (or texts them if email isn't set up). If neither works, Scott gets the
message by text, so nothing is lost.

While a caller is on hold for Scott, he can text `ANN`, `KYLIE`, `CASEY` or
`WARROOM` to send that caller to the team member instead.

## Setup

All numbers, emails and keys go in environment variables. See
`.env.example`. Never commit real values: this repository is public. A route
with no number set is off.

## Run locally

```
pip install -r requirements.txt
python app.py
```
