# SPEC.md · Find a library book (hi-fi prototype, AI 418 M3, Team SAI)

## Who it is for
Faisal, a UPM student who checks the library's online system before he goes, and has
found a book listed as available that was not on the shelf (M1: P2-3, P2-8, P2-9; P1-9).

## What "done" means
Faisal can do the main task from start to finish on a phone, in English or Arabic,
by typing or by voice: search a title, see which copy is on the shelf, and see where
it is. The error screen and the way back work. Both AI layers work without any API key.

## Requirements (from M2 Part 1)
- R1 See, before leaving home, which copies of a book are on the shelf now.
- R2 Tell a just-returned copy (on the returns trolley) from one on the shelf.
- R3 See when a borrowed copy is due back.
- R4 See how recent a copy's status is before trusting it.
- R5 Find where a copy is shelved: floor, shelf, call number.
- R6 Tell from the search alone that the library does not hold a title.
- R7 Every link and status is read as words by a screen reader.
- R8 Status never depends on colour alone; text contrast is at least 4.5:1.
- R9 The whole task works with a keyboard, with visible focus.
- R10 Arabic, right to left, read in an Arabic voice.

## Screens (one HTML file, routes by #hash)
1. `#search` · Search. A labelled box "Title or author", a Search button, a "Search by
   voice" button, a language switch. Empty search → message next to the box.
2. `#results` · Results. One card per book: title, author, and a status line in words
   ("1 of 4 copies on the shelf now, 1 more probably"). Back: "Change search".
3. `#book` · Copies (key screen). Every copy listed, the surest first. Each copy shows
   its status in words, when it was last scanned, and why we are sure or not sure.
   A switch turns the sorting and explaining off. Back: "Results".
4. `#where` · Where to find it (done). Floor, shelf and call number, drawn as the label
   on the book's spine. "Copy the location". "Tell us it is not on the shelf".
5. `#nomatch` · Error. "No book matches '…'", the typed words kept in the box.
   Either "Did you mean this book?" or "The library does not hold…". Back: "Back".
Every screen has an Arabic right-to-left version with Arabic-Indic digits and
Gregorian dates with Arabic month names. Shelf codes and call numbers stay in Latin
letters, left to right, because that is what is printed on the spine.

## AI layer 1 · conversational (voice search)
- The browser's speech recognition (Web Speech API), `en-US` or `ar-SA` to match the
  screen language. No key, no server of ours.
- What is heard goes through the same matcher as typed text: it ignores case, accents
  and Arabic spelling variants, and matches Arabic or English titles and authors.
- Unsure: a low-confidence result asks "Did you say '…'?" with Yes and No. A near
  miss shows "Did you mean this book?".
- Wrong: every result of a voice search shows "I heard '…'. Not what you said?" with
  Try again and Type instead.
- Not understood, microphone blocked, or no speech support: a message says what
  happened and offers Try again and Type instead. Typing always works.

## AI layer 2 · adaptive (how sure is the shelf status)
- A rule on each copy's scan history changes the screen:
  - scanned onto the shelf less than 3 days ago → "on the shelf now"
  - last scan 3 or more days ago, or 2 or more days for a book often read inside
    the library → "probably on the shelf, not sure"
- The screen adapts: copies are sorted surest first, the surest is marked "Best bet",
  and each shelf copy shows a reason that starts with the scan time (Lab 10 change)
  and a confidence line ("Usually right to within…" / "Not sure, because…").
- Wrong: "Not on the shelf?" on each shelf copy reports it. The copy moves down as
  "reported not on the shelf", the desk is told (simulated), and Undo restores it.
- Off: the switch "Sort and explain by how sure we are" shows the plain catalogue
  status in copy order.

## Data
Simulated, six titles. Times are worked out from the real clock when the page opens,
so "today" and "in 3 days" are always true for the participant.
- White Nights: A on the shelf (scanned about 2 hours ago), D on the shelf but last
  scanned 4 days ago, C returned 25 minutes ago, B borrowed (back in 3 days).
- Crime and Punishment: both copies borrowed; first back in 10 days.
- The Brothers Karamazov: not held.

## Not in this prototype
Login, reserving a copy, fines, a real catalogue connection, staff screens.

## Changes after the usability study (M3 Part 5, 3 December 2026)
- F1 · After a search, show "Searching for …" for a moment, then say "Search done: … found".
  The no-match screen shows its result in a framed box, and offers "Change the search"
  (back to Search with the words kept) and "New search" instead of a second search box.
- F2 · Every screen except Search has "New search" in the top bar.
- F3 · The switch is now "Put the surest copy first, with reasons", with one line under it
  that says what On and Off do, or that there is nothing to sort when no copy is on the shelf.
The version used in the five sessions is the branch v1-tested (commit 9de5db3).
