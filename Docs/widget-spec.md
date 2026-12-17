# Home Screen Widget Spec

Design notes for an Analog Math Clock Home Screen widget on iOS.

This isn't theory. In December 2026 we prototyped the widget inside the Claude iPhone app,
which renders widgets from generated web code, and watched it behave at all three sizes on a
real phone. Everything under "What we observed" was seen working. Everything under "Open
questions" wasn't verified and shouldn't be treated as settled.

The point of writing this down is that the native WidgetKit extension will need the same
decisions made, and we've already paid for the answers once.

## Size to content

The single most useful finding. Equation count has to drop with the widget size, and the
right way to drop it is to keep the cardinal positions.

| Family | Roughly | Shows |
| --- | --- | --- |
| `systemSmall` | 170 x 170 pt | Face with 4 equations, at 12, 3, 6, and 9 only |
| `systemMedium` | 364 x 170 pt | Same 4-equation face, left; current hour's equation worked out, right |
| `systemLarge` | 364 x 382 pt | Face with all 12 equations |

Point sizes are approximate and vary by device; treat the family names as authoritative and
lay out proportionally.

A good curated set for the four cardinals, showing the range of equation types rather than
four of the same kind:

- 12 o'clock: `3 x 4`
- 3 o'clock: `√9`
- 6 o'clock: `3!`
- 9 o'clock: `3²`

Equations come from `equationPools` in `app.js`. Don't duplicate them here; they're the
source of truth, and the widget should read the same `simple`, `mixed`, and `advanced` sets.

## What we observed

**The medium panel's legend tracks the current hour.** Confirmed on the phone: `√49 = 7` at
7:11, then `2³ = 8` at 8:51. This is the best idea the prototype produced, and it quietly
solves the time-resolution problem below — the hands only approximate the minute, but the
panel states the hour exactly, so the widget is never ambiguous about what time it is. Carry
it into the native version deliberately rather than rediscovering it.

**Crowding is the constraint, not the glyphs.** `√121` and `∛27` render perfectly legibly at
small size. They become unreadable only when twelve of them compete for the same ring. This
matters: the instinct is to restrict small widgets to simple arithmetic, and that's the wrong
fix. Keep the interesting equations, show fewer of them.

**The advanced tier doesn't survive anywhere small.** `log₂4096` is unreadable at widget
scale at any count. Advanced can't be a default on a small surface, and that likely applies to
the app's own phone-portrait layout too, not just widgets.

**No seconds hand.** Widgets render as pre-computed frames rather than running live code, so a
sweeping or ticking second hand isn't available. This is fine; Apple's own Clock widget omits
seconds at most sizes.

**Time resolution was 2 minutes per frame in the prototype,** with the hands drawn to the
midpoint of each 2-minute window.

Drawing to the midpoint is correct and should be kept whatever the step size. With a step of
N minutes:

- Midpoint: error ranges from -N/2 to +N/2, averaging N/4.
- Start of window: error ranges from -N to 0, averaging N/2, and the clock is always slow.

The midpoint halves both the worst case and the average. It only *feels* worse because the
error goes both ways.

**Equations reshuffle on tap and on refresh,** which works well and is worth keeping. The pool
must be bundled into the widget so rotation is local. In the Claude prototype a round trip per
tap would have burned a daily request budget; in a native widget it would mean a network call
on every tap. Neither is acceptable for what should be an instant interaction.

## Open questions

**Should the panel show the answer or hide it?** `√49 = 7` is a legend, and it helps a new
user understand what they're looking at. `√49 = ?` is a quiz, and it turns the widget into a
practice surface. These are different products. Pick one on purpose.

**Can WidgetKit do 1-minute steps?** It almost certainly can: a timeline accepts an entry per
minute, and that's how third-party clock widgets stay minute-accurate. The 2-minute limit
looked like a constraint of the prototype's framework, not of iOS. Verify before assuming, but
don't carry the limitation over by default.

## What doesn't transfer

The prototype is a web-rendered widget inside another app. The native version is a WidgetKit
extension in the Analog Math Clock app itself, drawn in SwiftUI from a timeline. None of the
prototype's code carries over. The design decisions above are the deliverable.

Worth noting that the widget extension is also the same piece of work needed for AlarmKit's
Live Activity later, so it's the right second thing to build after the Capacitor wrapper.

## Identity note

At small size the widget is a mostly plain clock with four equations on it. The product's hook
is the *twelve* equations; four cardinals dilute it. Medium is the strongest size for this app:
enough room for the face to stay legible, plus the panel that explains the joke. If only one
size ships first, ship medium.
