# StormWatch

Location-aware weather alerts built entirely in n8n.

Your phone sends its location to an n8n webhook. Every 3 hours the workflow checks the forecast and active typhoons for that exact spot, assigns a risk level from 0 to 4, and emails you a short alert written by AI. Nothing is sent when the level is 0.

> StormWatch is a helper, not a replacement for official bulletins. Always check [PAGASA](https://www.pagasa.dost.gov.ph) for official updates.

## How it works

1. **Locate:** your phone posts its coordinates to a secured n8n webhook, which stores the latest position.
2. **Detect:** every 3 hours, n8n pulls the next 12 hours of forecast (Open-Meteo) and recent tropical cyclones (GDACS) for that location and assigns a risk level.
3. **Write:** Groq (LLaMA 3.1) turns the numbers into a short alert. If Groq fails, a template message is used.
4. **Deliver:** a styled HTML email is sent through Gmail SMTP. The workflow remembers the last alert to avoid spam.

## Alert levels

| Level | Name | Triggers |
|---|---|---|
| 1 | Advisory | Rain chance at or above 60% (adjustable) |
| 2 | Warning | Rain of 7.5 mm/hr or more, or gusts at or above 39 kph |
| 3 | Severe | Rain of 15 mm/hr or more, gusts of 62 kph or more, or a cyclone within 500 km |
| 4 | Critical | Rain of 30 mm/hr or more, gusts of 89 kph or more, or a cyclone within 250 km (adjustable) |

Behavior: no repeat alert for the same level and place within 12 hours, immediate alert on escalation, reset when conditions clear, fresh alert when you move to a new place, and a note in the email when your location is more than 6 hours old.

## Tools

n8n Cloud, Open-Meteo, GDACS, Nominatim (OpenStreetMap), Groq API, Gmail SMTP, and MacroDroid, Tasker or iOS Shortcuts for the phone location.

## Setup (all done inside n8n)

1. Create an [n8n Cloud](https://n8n.io) account (free trial).
2. In n8n, create a new workflow, open the menu, choose **Import from File**, and select `workflows/stormwatch.json`.
3. Create the credentials:
   - **Groq API Key:** Header Auth, Name `Authorization`, Value `Bearer YOUR_GROQ_KEY`.
   - **Gmail SMTP:** host `smtp.gmail.com`, port 465, SSL/TLS on, your Gmail address, and a Google app password (2-Step Verification must be on).
4. Select your own credentials in the **Write Alert (Groq)** and **Send Email** nodes. The exported file contains no credentials, so n8n will show them as missing until you do this.
5. In the **Settings** node, replace `you@example.com` with the address that should receive alerts, and adjust the thresholds if you like.
6. In the **Save Location** node, replace `YOUR_WEBHOOK_SECRET` with your own random string (for example, run `openssl rand -hex 24`). Use the same value as `secret` in your phone's POST.
7. In **Send Email**, set Email Format to HTML and Text, and turn off Append n8n Attribution.
8. Publish the workflow. The webhook and schedule only run while it is active.
9. Copy the **Production URL** from the **Receive Location** node. If you changed the webhook `path`, use the URL n8n shows you, not the default.
10. Set up your phone to send a POST every 30 to 60 minutes:
    - **Android:** MacroDroid or Tasker, HTTP POST to the Production URL.
    - **iPhone:** Shortcuts personal automation with Get Current Location, then Get Contents of URL (POST).
    - Body: `{ "lat": 10.3157, "lon": 123.8854, "secret": "YOUR_SECRET" }` using the app's location variables.

## Testing with mock data

Testing was done manually in n8n by pinning mock data on the weather nodes:

1. Make sure a location has been stored (send one from your phone first).
2. Open **Get Forecast**, click **Execute step**, choose **Edit Output**, and paste one of the files from `mock-data/`:
   - `level-1-advisory.json`
   - `level-2-warning.json`
   - `level-3-severe.json`
   - `level-4-critical.json`
3. Optionally pin `no-cyclones.json` on **Get Cyclones** so a real typhoon does not change the result.
4. Run the workflow from the **Every 3 Hours** node and check your inbox.
5. Unpin both nodes afterward.

If no email arrives, a recent alert may be blocking it through the cooldown. Set `cooldownHours` to 0 in **Settings** while testing.

## Troubleshooting

| Problem | Likely cause |
|---|---|
| Webhook does not respond | Workflow is not published, or the Test URL was used instead of the Production URL |
| No location received yet | No successful POST reached the webhook, or the secret does not match |
| Invalid login (535) | Use a Google app password with no spaces, and the same Gmail address as the user |
| No email arrives | Level was 0, the cooldown is active, or the SMTP credential is wrong |
| Plain email with no AI text | Groq failed. Check the Groq credential and that the value starts with `Bearer` |

## Project structure

```
stormwatch/
|-- workflows/stormwatch.json
|-- documentation/StormWatch_Documentation.pdf
|-- mock-data/
|-- README.md
|-- .gitignore
```

## Security

- Treat your location data as sensitive. Never share your webhook URL or its secret.
- Keep API keys and app passwords in n8n credentials only, never inside nodes.
- The exported workflow uses placeholders (`YOUR_WEBHOOK_SECRET`, `you@example.com`). Replace them in your own n8n instance only, never in the file you commit.
- Before pushing a new export to GitHub, replace your secret and email with the placeholders again and remove `staticData`, `pinData`, credential blocks, and `instanceId`.
- Rotate your Groq key, Gmail app password, and webhook secret periodically.

## Documentation

Full documentation is in the `documentation/` folder.