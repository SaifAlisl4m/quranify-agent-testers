# Brief: explore Quranify (Arabic RTL Quran listening app)

The app under test is **Quranify** (Android package `com.bmo.quranapp`), an
Arabic, right-to-left Quran **listening** app. Dark theme only, gold accents.
There are no accounts, no ads and no purchases: everything works immediately.

The whole interface is in Arabic and flows right to left. Judge it as an
Arabic-speaking user would: text, icons, back arrows and progress must be
mirrored correctly, and nothing may be cut off or overlap.

## What a new user should be able to do

1. Open the app and reach the home screen with no sign-in and no setup.
2. Pick any surah from the list (there are 114) and start listening to it.
3. Use the player: pause and resume, skip forward and back, seek with the
   progress bar, change playback speed if offered, and stop playback.
4. Go back from the player and pick a different surah.
5. Find a reciter (قارئ) and switch the voice to another reciter.
6. Mark a surah as a favourite and find it again in the favourites.
7. Use search to find a surah by name.
8. Open settings and change an option, then check the change took effect.
9. Press the device Back button inside the app: it must go back one step,
   not close the app (unless already on the home screen).
10. Start a surah download if a download button is offered, and watch its
    progress: it must move beyond 0%.

## Report especially

- Any screen where Arabic text is clipped, overlapping, reversed in the
  wrong direction, or mixed with English that should be Arabic.
- Any button that does nothing, any spinner that never ends, any progress
  that stays at 0%.
- Any place where sound starts by itself without the user pressing play.
- Anything that loses the user's place, favourites or settings after
  leaving and reopening the app.

Do not try to create accounts or buy anything: the app has neither.
