---
title: "Fortnightly #12: one code to set up, a PIN to lock it"
date: 2026-12-01
tweet: "Fortnightly #12: a BlackBox terminal now sets itself up from one QR code shown by the Vault: Wi-Fi, pairing, receiving address and shop name. Then the bench showed anyone at the counter could change where the money goes, so Settings now has an owner PIN."
summary: "A merchant can now go from a new phone to a working terminal with one scanned code. The Vault gained a set-up wizard and a pilot questionnaire, the terminal follows the Vault between mainnet and testnet, and a bench finding led to an owner PIN on Settings. A merchant logo for the screen and the receipt is built and waiting for its bench run. The first of six pilot cases is off the printer."
tags: ["wave-2", "firmware"]
version: "1.0.0-dev"
do_not_post: true
---

The Kenya pilot puts terminals in shops where nobody from the project is
standing by. Until this period, setting one up meant typing a Wi-Fi password
on a 3.5 inch screen, scanning a pairing code, then scanning a receiving
address, in the right order. This period was about making that one step, and
then about what the bench showed once it worked.

## One code

The Vault now has a set-up wizard. It creates the merchant wallet, asks for
the shop's name, lets the merchant pick the shop Wi-Fi from a scanned list,
and shows one QR code. The terminal scans it, joins the Wi-Fi, finds the phone
on the network, fetches the merchant's profile over the pinned connection, and
shows the receiving address in groups of four for the merchant to confirm.
Nothing is stored until Confirm is pressed. Cancel, a failure or a power cut
part-way leaves a working terminal exactly as it was.

The pairing key the wizard mints can ask the Vault to send, but anything above
one shannon needs approval on the phone. The terminal still holds no spending
key.

The bench found what the tests could not:

- A set-up code is about 950 characters. The scanner's serial buffer was 256
  bytes, so the tail of the code was lost whenever the main loop paused
  mid-scan. It is now 2,048.
- One failed Wi-Fi attempt is often a missed beacon. The terminal now reports
  "wrong password" or "network not found" only when two attempts in a row end
  the same way, and it names the network it tried.
- Android 13 and later refuse Wi-Fi scan results without the location
  permission, and reported that as an empty list. The wizard now asks for the
  permission and says so when it is refused.
- The Vault's QR was drawn at a fractional pixel scale. The scanner head read
  it far more reliably at whole pixels with a proper quiet zone.

## The terminal follows the Vault's network

A merchant who switches the Vault to testnet to try something used to leave
the terminal taking mainnet sales to an address the wallet was no longer
watching. The terminal now asks the phone every 30 seconds which network it is
on, and re-encodes its own receiving address when the answer changes. It
followed both ways on hardware.

The security review tightened this before it merged. As first written, any
mainnet address would have been moved to testnet on the phone's word,
including a cold-wallet address scanned by hand. Now only an address the Vault
itself vouched for at set-up is followed, and any change made by hand ends the
following.

## A PIN on Settings

With set-up working, the bench showed the obvious thing. Anyone standing at
the terminal could open Settings, scan a different receiving address, and take
the day's sales to their own wallet.

Settings now asks for a six-digit owner PIN, chosen in the Vault's wizard. The
Vault owns the PIN and sends the terminal only a salted, stretched check
value, never the digits. A merchant who forgets it reads it or changes it in
the Vault, behind the phone's fingerprint. A new PIN reaches the terminal by
itself within about a minute and ends any open Settings session. Taking a sale
never asks for it.

Five wrong tries start a wait. The first build made that one minute; on the
bench that felt too short for a real shop, so it is now 5 minutes, then 10,
20, 40, and an hour. A power cut restarts the wait rather than clearing it.

The PIN check takes 46 ms on the ESP32-S3. On the bench so far: set-up with a
PIN, the gate, wrong tries and lockout, and a PIN change from the Vault while
locked out all pass. Changing the PIN mid-sale, re-pairing and Forget are
still to run, so this is not merged yet.

## A logo of their own

The receipt already prints the shop's name. The Vault can now take a picture
from the phone, convert it to a one-bit image sized for the printer, and offer
it to the terminal, which shows it on the loading screen and Home and prints
it under the BlackBox logo. The terminal will not store a logo while a sale is
in progress. This is built and reviewed in both repositories and has not yet
had its bench run, including the print test.

## The questionnaire

The pilot team wanted answers from merchants as well as numbers from
terminals. The Vault has a Pilot feedback screen with the trial questionnaire,
saved as a draft as the merchant types. The usage Worker checks each
submission against the same schema, stores it, and commits submissions and the
daily usage export to a private GitHub repository once an hour, so the team
reads files rather than calling an API. It runs on Cloudflare's free plan.

## The first pilot case

The first of the six pilot cases is printed. Each one is a nine-hour print,
so the other five will come off the printer over the next week or so while
the parts to fill them are on their way.

## Also this period

- Power-on used to leave the terminal usable but sluggish for about 70 seconds
  while the sales log loaded, with taps landing on the wrong screen. It now
  shows a loading screen with a progress bar measured from the load itself.
- Opening Merchant Wallet twice in a few seconds ran two balance fetches, each
  with a 16 KB stack and its own encrypted connection, and the third did not
  fit in memory. There is now one fetch task, on 12 KB.
- In the Vault, turning off StrongBox deleted the hardware key protecting the
  secret that pairings are minted from, with no way back. The secret is now
  moved to the app's own encrypted storage first, and the key is deleted only
  if that worked.
- The Vault's gateway restarts whenever the app comes to the front with a
  terminal paired, so a phone restart no longer strands the terminal.

## Next

Finish the owner PIN bench, run the logo bench, and merge all three pieces:
security fixes, logo, PIN. Then the set-up scan screen, which today does not
say which code it expects. Balance and history straight from the light client,
and the terminal side of the staff PIN, are carried over from last time.
