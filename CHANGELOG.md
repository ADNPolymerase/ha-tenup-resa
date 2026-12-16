# Changelog

## 2.4.0

### Fixed

Ten'Up rebuilt its member area on Next.js and moved the session to another
cookie. `SHARED_SESSION_JAVA`, the row the integration asked for until now, is
still set by the site and now earns a 401 on every call, so every install
stopped on "session is not logged in" and pasting a fresh cookie changed
nothing.

The session is read from `TENUP_SESSION` from this version on. Its value is no
longer a bare UUID but an opaque token, and the field takes it exactly as the
cookie view hands it over.

`SHARED_SESSION_JAVA` and `JSESSIONID` join `SHARED_SESSION_DRUPAL` among the
cookies that are recognised and named. Paste one of them, its bare UUID
included, and the form says which row to take instead of leaving a copying
mistake to surface two screens later as a session that expired on its own. The
figure in the setup steps and both READMEs point at the new row.

## 2.3.0

### Changed

Ten'Up is in the HACS default store: downloading it no longer needs a custom
repository. Search for it in HACS and it is there. The READMEs say so, and keep
the custom repository as a fallback for anyone whose HACS has not caught up yet.

Nothing changed in the code: this release carries the documentation only.

## 2.2.0

### Fixed

A court the club wants two players on could be offered as a one-click booking,
and the booking was then refused with "this slot wants 2 players" and nothing to
act on. How many players a slot wants was cached against its time band alone,
while Ten'Up answers for a court and a band together: a club whose courts do not
share the same rule had one court inherit another one's answer, and the answer
was kept for good. The court is now part of what is cached, and entries written
without it are dropped rather than migrated, so the real number is learned again
on the next refresh.

A refused booking now records what the club just asked for, on that slot and on
every other cell of the same configuration. A club that changes its mind about a
court is picked up at once instead of refusing every booking until the cache is
cleared by hand.

### Changed

On that refusal the card opens the "who are you playing with?" dialog instead of
showing a message there was no way to act on. A refusal that has nothing to do
with the number of players is still reported as before.

## 2.1.5

### Documentation

The link to the other language at the top of both READMEs is now a button with
a flag on it, the same one the other cards use, so it is visible at a glance
instead of being lost in a line of small print.

## 2.1.4

### The club search works again

The 2.0.0 rewrite dropped `async_search_clubs` from the client and left the
config flow calling it, so anything other than an eight digit club code raised
an error on the first screen of the setup, which is exactly the step the README
describes. The public club directory still answers on its old address and needs
no session, which is what lets someone be asked for a club by name before they
have handed over a cookie, so the call is restored rather than the question
dropped.

### Diagnostics keep the friends list

They returned the options as they are, and those hold the names of other club
members and, for a partner remembered from the card, their Ten'Up member id. A
report gets pasted into public issues, so the list is redacted alongside the
cookie.

### Verification

A hundred and thirty tests went green over that broken flow: they all built a
client and called it directly, and not one walked the path a new user walks. A
new test reads the integration's own source and fails on any client attribute
the code uses but the class does not have, naming the file and the line.

144 Python tests and 218 card assertions.

Both findings come from the HACS review of this repository.

## 2.1.3

### The sign-in dialog serves its own picture

Home Assistant refuses a URL inside a translated string and asks for a
description placeholder instead, so the nightly validation failed on all three
files at once: every step that asks for a session carried the address of the
cookie store and the picture of the row to copy, written in the text.

Both are placeholders now, and the picture moved into the integration, served
next to the card. It therefore shows up on an install with no way out to the
internet, which is exactly where it matters: the session is dead, and the
picture is what tells you which of the two cookies to take. The one for the
language of the install is picked.

Nothing changes in what the dialog says or shows.

## 2.1.2

### The links to Ten'Up no longer point at a 404

They carried the day in the address, `.../reservations/20261020`, which the
rebuilt site answers 404 to. It takes no date at all, in the path or in the
query, so every link now lands on the club's grid for today.

Four places were affected: the open-on-Ten'Up icon in the card header, the way
out offered by an error banner, the one in the booking dialog, and the "open
your club's planning" link of the reauthentication form, which is the first
thing a user sees when their session has died.

The one thing lost is aiming at the day the card is showing. The site no longer
allows it.

## 2.1.1

### The unbookable bands are red rather than grey

They sit between bookings, so neutral grey read as "nothing here yet". In the
same red as a taken slot, they read as what they are: time the club is not
giving away.

## 2.1.0

### The gaps left by 90-minute lessons are drawn, not left blank

A lesson that runs an hour and a half leaves half an hour behind it, and that
half hour is too short for the club to let anyone book. Ten'Up sends the cell
and hatches it; the card dropped it, which left a black hole in the middle of
the grid and read as a bug rather than as "nothing to take here".

Those bands are now kept and hatched, the way the site draws them: no time, no
label, nothing to click. They stay hatched once the day is over, since they
never were bookable.

## 2.0.0

### Ten'Up rebuilt its member area, and this follows it

The FFT replaced the Drupal site with a new one on 13 October 2026, overnight.
Every address the integration used answers **404**, the reservation grid is no
longer HTML to read, and the day no longer travels in the URL. The entry sat in
`setup_retry` on "an unexpected page": nothing short of a new client could keep
working.

It now speaks to the JSON API the new site uses, which is both sturdier and
plainer: one call returns a day of courts with their slots, who booked them and
whether the booking can still be cancelled. The HTML parser is gone, and with it
the whole business of reading a page meant for a browser.

The card, the sensors, the calendar, the services and the friends list are
unchanged.

### The session cookie changed name, and became HttpOnly

The rebuild moved the back end from Drupal to Java and renamed its session
cookie with it. The site's own code names `SHARED_SESSION_JAVA` and no longer
mentions the Drupal one anywhere. A browser that lived through the migration
still carries the old cookie, which is what made the failure confusing: it kept
handing over a perfectly fresh value that Ten'Up no longer accepts.

That new cookie is `HttpOnly`, so no page script can read it and the bookmarklet
of earlier versions cannot work. Its install page is removed rather than left
teaching a method that cannot work: the session is now copied from the browser's
cookie view, and the dialog carries a picture of the row to take, since both
cookies sit one above the other and both hold a UUID.

Paste the wrong one and the integration says so, naming the right row, instead
of letting it fail as an expired session two screens later.

### A booking may never cost you anything

Ten'Up offers a slot through several "offers": a subscription, a ticket book, or
a ticket bought online. Only the subscription is free, and the integration
refuses to book with anything else, for you and for the partner you name.

The old guard looked at the announced price, which no longer tells them apart:
the new API quotes the club's ticket rate on the subscription as well. It is the
kind of offer that decides now, never the figure next to it.

### The card shows your next booking

A band above the grid says when you play next, which court, and opens that day
when tapped. It covers every day Ten'Up returned, not only the days the grid
shows, and it ignores the court filter: it is your booking, wherever it is. Turn
it off with "Show your next booking above the grid" in the card editor.

### Reconnecting, when the session dies

Two things used to leave a freshly pasted session doing nothing. The update
listener owns every reload since 1.2.0, but it is registered at the end of a
successful setup, so an entry that never got that far had nobody to wake it. And
the refusal count that keeps one hiccup from asking for a new cookie outlived
the cookie it was counted against, so a new session started at two.

A pasted session now wakes a dormant entry and starts from zero.

### Verification

130 Python tests and 214 card assertions. The whole path was walked against the
real site, booked and cancelled: a court for one player, a court for two with a
club member named by hand, and the cancellation of both.

## 1.2.0

### The entry reloads itself, once

Reauthenticating or reconfiguring used to reload the entry twice: once from the
config flow, once from the integration's own update listener. Home Assistant
logs that as a deprecation and will raise on it from 2026.12
([core#169198](https://github.com/home-assistant/core/pull/169198)).

The flow now uses the non-reloading variant and the listener owns every reload,
which it has to: it is also what takes a new friend from the card without
refetching the whole horizon, and what absorbs a cookie Ten'Up rotates on its
own. A cookie the integration did not write itself is the mark of a reauth or a
reconfigure, and that one does get a reload.

**This raises the minimum to Home Assistant 2025.3**, which is where
`async_update_and_abort` was added.

### Verification

134 integration tests (127 before), covering both halves of the contract: the
flow schedules no reload of its own, and the listener reloads what it cannot
absorb. Mutants of each killed.

## 1.1.0

### The card ships with the integration

Ten'Up Card is no longer a separate download. The integration serves it and keeps one
Lovelace resource pointing at it, versioned with the integration, so the two can never
end up a release apart.

- Nothing to add by hand: no custom repository for the card, no dashboard resource.
- Coming from 1.0.x: remove **Ten'Up Card** from HACS. The integration drops the old
  resource on the next restart, and your cards keep their configuration. Until then
  both copies would fight over the same custom elements, so the bundle now refuses to
  register twice and the first one loaded wins.
- Lovelace resources declared in YAML are never written to. The integration logs the
  line to add instead.

### An expired cookie no longer leaks an HTTP session on every retry

Setting up an entry opens a dedicated aiohttp session, which was closed only when the
setup failed with one of the integration's own connection errors. The coordinator turns
those into `UpdateFailed`, which Home Assistant re-raises as `ConfigEntryNotReady`, so
that branch was never taken: every failed attempt left a session and a connector behind.
With a dead cookie the setup is retried about every ten minutes, for ever. Seen in
production on 2026-09-24, after some forty hours of `Unclosed client session` warnings.

Every way out of the setup now closes the session, including a shutdown mid-setup.

### An expired cookie now asks for a new one instead of retrying for ever

One refusal from Ten'Up is not proof, so the integration waits for a second one in a
row before asking for a new cookie. That counter lived on the coordinator, which a
failed setup throws away and rebuilds on every retry: it restarted at zero, never
reached two, and the entry stayed in `setup_retry` indefinitely instead of offering to
re-authenticate. It now lives with the config entry and survives the retries.

A waiting room or a bot challenge still never counts as an expired cookie, and a day
that works again clears the count.

### Verification

127 integration tests (99 before) and 208 card assertions (202 before), with the
mutants of each fix killed. Both suites now run in CI.

## 1.0.1

- A cancellation that Ten'Up accepted no longer reports an error. The answer page is
  not a normal session page and was read as a failure. The result is now judged on the
  planning: confirmed when the slot is no longer yours, an error only when it still is.
- A failed cancellation refreshes the grid at once instead of waiting up to fifteen
  minutes, and a cancellation that could not be verified says so.

## 1.0.0

First stable release.

- **Two-player booking.** `tenup.book` takes a `partner` field with a plain name. The
  integration searches the club members, refuses to choose between namesakes and asks
  for the first name, then picks a formula that costs nothing. A paid option is never
  selected: the single-ticket formula is ruled out in code, not merely hidden.
- New websocket command `tenup/partner/search`, used by the card so no member number is
  ever needed.
- The `tenup.probe_partner` diagnostic service of the pre-releases is gone.

## 0.4.2

Documentation only.

- README images use absolute addresses, so the logo and the cookie screenshot also show
  inside HACS, which does not rewrite relative paths in HTML image tags.
- Installation goes through the HACS 2 menus, says to search for `tenup`, and explains
  that a repository just added is listed as New and can be hidden by the status filter.

## 0.4.1

- Manifest keys put back in the order hassfest wants (`domain`, `name`, then
  alphabetical). 0.4.0 shipped `dependencies` before `name`, which fails validation.

## 0.4.0

First published release.

### Signing in without the developer tools

The integration now works from `SHARED_SESSION_DRUPAL`, the cookie Ten'Up uses to
bridge its front end and its reservation area. It is not `HttpOnly`, so a bookmarklet
can read it, and it lives about two months against the twenty three days of the Drupal
session. Home Assistant opens a session from it whenever it needs one.

- The session dialog reads as three steps: a link to your own club reservation grid,
  the bookmarklet that copies the session to the clipboard, and the field to paste it
  in. The bookmarklet line is shown in the dialog, ready to copy.
- Home Assistant serves an install page at `/api/tenup/bookmarklet`, where the
  bookmarklet can be dragged to the bookmarks bar. It is static documentation, holds
  no user data, and is offered in French or English depending on the browser.
- The bookmarklet only works from inside the reservation area, and both the dialog and
  the bookmarklet's own message say so.
- The field also accepts a whole "Copy as cURL" paste from the browser Network tab, or
  a bare cookie value. Only the useful cookie is kept: other cookies, headers and URLs
  are ignored and never stored.
- A setup made before this keeps working on its `SESS` cookie.

### Sessions

- A config entry can be reconfigured to hand over a new session, without waiting for
  the old one to expire.
- When Ten'Up replaces the session id while the integration is running, the new cookie
  is saved. A restart no longer falls back to the value pasted at setup, and no longer
  asks to sign in again for a session that never expired.

### The rest

Club search, planning of the coming days, sensors, calendar, `tenup.book` and
`tenup.cancel` services, and the `tenup/planning` websocket command for the companion
card.
