---
title: "Fortnightly #13: benched, merged, and the cases printed"
date: 2026-12-15
tweet: "Fortnightly #13: the owner PIN and the merchant logo are through their bench runs and merged. The bench found four things no test had, including a logo that printed badly until the receipt got its own image. The pilot cases are all printed; wiring looms are under way."
summary: "The owner PIN and merchant logo finished their bench runs and are merged in both repositories. The bench turned up a pairing gap, a silent stall, a flash write that fails once every time, and a logo that would not print, and each has a fix or a workaround. The pilot cases are printed and cleaned up, wiring looms are mid-assembly, and the display boards are still in the post."
tags: ["wave-2", "firmware", "hardware"]
version: "1.0.0-dev"
do_not_post: true
---

Last time the owner PIN was half-way through its bench run and the merchant
logo had never touched hardware. Both are now benched and merged, and the
terminal on the bench runs the same code as the repository. The bench earned
its keep: it found four faults that 85 host test suites and a thousand unit
tests had passed straight over.

## Finishing the PIN

The remaining checks all passed. A PIN changed in the Vault reaches the
terminal within about a minute, closes an open Settings session, waits
politely for a sale to finish, and clears a lockout. Re-pairing keeps the PIN,
and Forget removes it. The first lockout is now five minutes, not one, after
a minute proved too short to take seriously standing at the counter.

One check passed on the terminal and failed on the phone. A merchant who
starts a new set-up, then changes their mind, presses Back and sees the code
disappear. The terminal had gone back to its earlier pairing, as designed, but
the Vault went on refusing it for thirteen minutes, because the Vault only
restored the earlier pairing when the wizard was closed completely, three Back
presses away. Sales would have carried on. PIN changes, the logo and network
follow would not. One Back press now restores it.

## The logo, on paper

The logo worked first time on the screen and came off the printer in four
clean bands, adding about five seconds to a receipt. Then it met a real logo.
A coloured logo reduced to black and white by a single brightness cut-off
printed poorly, and a version redrawn in solid black printed well but vanished
on the terminal's black screen.

Two changes came out of that afternoon. There is now a second way to make the
print version, where anything that is not background prints black whatever
its colour. And the receipt can simply use its own image: the merchant picks
the colour logo for the screen and a black one for the paper. That is the one
that prints well. A third option, shading colours with fine dots, was built,
printed, judged bad and removed the same day.

## Two faults that are handled but not explained

Every logo sent to the terminal failed its first write to flash and succeeded
on the second, five times out of five. The retry used to come two minutes
later, so every logo arrived two minutes late. The write is now retried at
once and the merchant sees no delay. The first write still fails. The storage
is less than half full, so the obvious explanation is wrong, and the real one
is not known yet.

The other was quieter. After one Settings time-out the terminal stopped
checking in with the Vault for twelve minutes and said nothing about it. Its
free memory was fine in total but split into pieces, none big enough for the
check-in's own safety margin. Starting and cancelling a sale shuffled it back.
It has not happened again, so the trigger is still unknown. The terminal now
logs when a check-in is held back for memory, and goes ahead after two
minutes if a smaller but workable block is there.

## Reviewed twice

Pairing decides which device the terminal trusts, so the day's fixes went to
a security review before merging. It found nothing serious and three smaller
faults, all in the fixes themselves. A second review of those repairs found
one more. Each got a test that failed first.

## Cases and looms

The pilot cases are all printed and cleaned of their supports, at about nine
hours a print. Assembly has started: the wiring looms are part-way built. On
these prototypes the screen and the controller board are one combined unit,
and those are still on their way, so the cases and looms wait for them.

## Next

Fit the first unit when the display boards arrive, and run the bench checks
that were skipped: a power cut while a logo is being saved, a printer
unplugged mid-receipt, and a sale starting in the middle of a download. Find
out why that first write fails. Then the set-up scan screen, which still does
not say which code it expects.
