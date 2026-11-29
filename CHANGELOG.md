# Stormzy's Nightmare Zone Pro - Changelog

## v1.11.2
- Missing gear is logged clearly, once per item: "We do not have [item] worn or at bank!"
- The unsaved-changes warning only comes when a setting really changed, and it names the changed settings.

## v1.11.1
- Barrel "Take" really stops after 3 failed tries (it kept clicking), and the log says what the game answered.
- Gear the bank doesn't have: logged once (with similar bank items) and the bot carries on without it instead of banking again and again.
- Coffer: with no coins but enough in the coffer for a dream it carries on instead of stopping; bank trips are counted per reason.

## v1.11.0
- Profiles: the dropdown at the bottom lists all saved profiles (folder Script Settings\Stormzy's NMZ).
  Pick one to load it. Save with the same name = overwrite, a new name = a new profile. Delete removes one.
- The script always starts with the profile that was used last.
- Closing the window with unsaved changes asks to save first (also when loading another profile).

## v1.10.8
- Buying potions: only the shortfall for the next dream (counted from inventory + barrels + bank), never extra stock.

## v1.10.7
- Dominic: the Yes/No after "I'll want N coins" is answered with Yes again (it said No, so the dream didn't start).
- Smarter potion stock: counts inventory + barrels + bank (no Check needed) and only goes to the rewards chest when
  that can't cover the next dream. Then it buys once for this dream + extra dreams (Coffer & Rewards tab, default 2),
  which wait in the barrels; the next dreams only need Take.
- Updates: the jar is overwritten in place again, so stopping and starting the script is enough (no client restart).

## v1.10.6
- Storing doses at a barrel: answers the "Yes, please." question (it looped before) and stops after 3 failed tries.
- The log now shows the chosen method at the start and why it stores doses.

## v1.10.5
- Test release: another "Check for updates" check.

## v1.10.4
- Setup tab: removed the travel explanation text.

## v1.10.3
- Test release 2: another "Check for updates" check.

## v1.10.2
- Test release: checks that "Check for updates" downloads and replaces NMZ-Pro-EpicBot.jar.

## v1.10.1
- Check for updates moved to the Debug tab.
- Updater: reads the GitHub release correctly and uses a simpler download method that works on every setup.

## v1.10.0
- New Method panel (Setup tab): presets "Overload + Absorption (1 HP AFK)", "Prayer potions + protection prayer",
  "Prayer potions + Overload", "Brews / normal HP", or "Custom" where every part can be ticked on its own
  (overload, absorption, rock cake, Rapid Heal flick, prayer potions, brews). A line under it explains what the bot will do.
- "Check for updates" button: downloads the newest NMZ-Pro-EpicBot.jar from GitHub into EpicBot\Scripts
  (replaced automatically after EpicBot closes when the jar is in use). The window also shows when an update is available.

## v1.9.0
- Rock cake starts only after the overload has taken exactly 50 HP.

## v1.8.9
- Rock cake failsafes: none while the overload deals damage, none in the last 30 s of an overload, none until a new overload is drunk.

## v1.8.8
- Dominic dialogue no longer gets stuck on the "I'll want N coins" line.
- Attacks a monster after ~20 s without combat XP; double check of the monster list; no world hop during a dialogue; Hardcore worlds skipped.

## v1.8.7
- XP/H resets per task when a skill comes back in the task list.
