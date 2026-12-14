# Inside Sales: activation and early cancellation signals

Dashboard for the Inside Sales team: new customer activation, welcome calls and early cancellation signals.

The page loads its numbers live from a Google Apps Script data service, which reads the source Google Sheets
with the owner's access. Every request needs the team's access key. This repository holds no data and no key:
each person enters the key once (it is saved in their browser), or opens a link ending in `#key=…`.

If the page says the key did not work, ask the dashboard owner for the current key.
