# FinFlow – Fix list for v4.1 and v4.2 (Dec 15)

File: `finflow_v4_2.html` (built on `finflow_v4_1.html`). Upload to GitHub as `index.html`.
Only sync code changed. Data, layout and the localStorage key `finflow_dashboard_state_v1` are the same.

## v4.1 – setup and safety

| # | Problem | Fix |
|---|---|---|
| 1 | **Pull from Sheet** did nothing if you pasted the link but didn't press **Save** first. | Pull and Push now use the link in the box, even before Save. |
| 2 | After **Save**, nothing loaded until you pressed Pull. | Save now loads your Sheet data right away. |
| 3 | A failed sync showed no reason. | The message now says why (for example, HTTP error or network error). |
| 4 | A new copy (new browser or Home Screen app) sent FinFlow's **sample data** to the Sheet and reset every device. | A copy with only sample data always loads the Sheet and can never send sample data. |
| 5 | You had to paste the sync link in every new place. | New **Copy setup link** button. Open the link once in a new place and it saves the sync link and loads your data. The sync link is still not in the public file. |

## v4.2 – auto-sync between devices

| # | Problem | Fix |
|---|---|---|
| 6 | Other devices only saw new entries after a reload. The Home Screen app often never reloads. | FinFlow checks the Sheet when it comes back on screen (switching apps, unlocking, opening the icon). |
| 7 | A device left open stayed out of date. | It checks the Sheet every 60 seconds while open. |
| 8 | A background check could reset the screen while you type. | Checks wait while you're typing or a window is open, and don't redraw when nothing changed. |
| 9 | An entry made just before leaving the app could stay unsent. | When you leave the app, any unsent change is sent right away. |
| 10 | An entry added while a sync was running could be marked as sent without reaching the Sheet. | FinFlow remembers exactly which version it sent, so a newer entry is still sent next time. |
| 11 | After going offline and back online, it didn't always check the Sheet. | It checks the Sheet when the connection comes back. |

## How to test after uploading

1. On your PC, add one expense and wait for **Synced** at the top.
2. On your iPhone, open the Home Screen app (don't reload). Within a few seconds the new expense should appear.
3. Leave the iPhone app open, add another expense on the PC, and wait up to 60 seconds.

Not tested on a real iPhone or iPad yet. If step 2 or 3 fails, send a screenshot of the sync status at the top.
