# 85% of my camera roll was other people's children

I counted, because I'd got tired of scrolling.

My phone had 714 photos on it. **609 of them came from WhatsApp** — class
groups, the football group, the group for the trip in June. Birthday parties for
children I have never met. Screenshots of permission slips. The same four photos
of a cake, forwarded by four different parents.

Somewhere in there were pictures of my own kids, which is the only reason any of
it was being backed up.

If you're in a school WhatsApp group, this is your phone too. We've mostly
decided to live with it.

I didn't want to live with it, so I built **PixKin**.

---

## What it does

You tell it who matters to you — your kids, your partner, your mum. It looks
through the photos WhatsApp has put on your phone, finds the ones your people
are actually in, and copies those into a folder of their own.

Then you point Google Photos at that folder instead of at everything.

That's the whole idea. Your backup fills up with your family instead of with the
class.

![The home screen](images/home.png)

![Setup asks who matters to you](images/onboarding.png)

Three things are true about it, and they're the reasons I'd install it:

**Your photos never leave your phone.** No account, no sign-in, nothing to log
into. The recognition runs on the phone, and the whole photo pipeline works in
aeroplane mode.

I want to be precise about this rather than just reassuring, because "private"
is easy to say. If you check the app's permissions you *will* see internet
access. It's there because the image-loading and background-work libraries
declare it, and it's used by exactly one thing: an opt-in crash report, which
is off unless you tap **Send** on a dialog that tells you plainly what's in it.
No photo, and no face, is ever sent anywhere.

**It never deletes anything behind your back.** It copies the keepers out. Every
photo it thinks you don't want is shown to you first, and you decide. The whole
app is built around the assumption that it will sometimes be wrong.

**Setup takes a few minutes**, or about twenty seconds if you'd rather skip the
scan and just hand it a few photos of your kid.

![One person's photos](images/person.png)

The last step is the one that makes it worth anything: in Google Photos, turn on
backup for PixKin's folder and turn it off for WhatsApp's.

![The Google Photos hand-off](images/backup.png)

---

## Getting it

It's free. No ads, no payment, no account, and no analytics of any kind.

> **[Download the APK](https://github.com/royiby/PicFilter/releases/latest)** · Android 13 or newer

It isn't on the Play Store. I'll come back to why at the end, because the reason
is interesting and a bit annoying.

**If you came for the app, you can stop here.** The rest is about how it's built,
and it's written for people who want that.

---

## Why it isn't a website

This is the first thing an engineer asks, and the answer surprised me.

The obvious version of this product is a website. You sign into Google Photos,
it reads the face groups Google has *already built for you*, it tidies up. No
model, no phone, no install.

You cannot build that. Three separate walls:

| Block | Detail |
|---|---|
| No library read | `photoslibrary.readonly`, `.sharing` and `photoslibrary` were removed on 31 March 2025 → `403 PERMISSION_DENIED` |
| No delete | No Google Photos API has ever had a delete-media-item method |
| No face data | The face groups are UI-only. No API exposes them. |

What's left is `appendonly` — you may upload, and that's it.

So the integration point isn't an API, it's the filesystem. WhatsApp writes media
to disk. Android's MediaStore indexes it. Google Photos backs up whichever device
folders you tick. Three things that already talk to each other, and an app that
sits in the middle moving files between them. No OAuth, no server, nothing to
breach, and no terms of service to fall foul of.

Sometimes the reason a product doesn't exist is that the obvious way to build it
was closed off, and nobody checked whether there was another way in.

---

## The hard part was refusing to guess

Face recognition on a phone is a solved problem. ML Kit finds faces; a small
model turns each one into a vector; you compare vectors. That part took a
weekend.

The part that took weeks was what to do when it isn't sure.

A face can be eleven pixels across. It can be turned away. It can be half behind
someone's shoulder in a group shot where the only clear face belongs to a child I
don't know. A system that answers **match** or **no match** has to call all of
those something, and whatever it calls them it will be confidently wrong about
some of them.

So PixKin has three answers: match, no match, and **not sure**. The third one is
where all the value is. A face too small or too turned-away to judge is never
treated as a stranger — it goes to you.

Measured on my library, when the app proposes discarding a photo it's right
**97.5% of the time** (155 of 159). More useful than that number: every single
one of the four it got wrong had *zero* uncertain faces in it. The uncertainty
flag was doing exactly the job it exists for.

![The review screen](images/review.png)

### The threshold that could only go up

Each person gets their own matching threshold, fitted from how well the app has
been doing on them.

The first version could only ever raise it. I'd fit the threshold from the photos
that matched, measure precision, and adjust. Three people's thresholds climbed to
a point where almost nothing could reach them, and the app quietly stopped
finding photos of those three.

The bug wasn't in the arithmetic. **Precision measured over the photos you kept
cannot see a false negative**, by construction — the photos that should have
matched and didn't aren't in the sample. I was measuring the one thing that
could never tell me the threshold was too high.

The fix needed evidence from below the bar as well as above it: photos the user
kept that the app had *not* matched. Those are false negatives, and they're the
only thing that can argue a threshold down.

I like this bug. It compiled, it ran, every test passed, and it was wrong in a
way that only showed up as an absence.

---

## Every test was green while it crashed for every new user

This is my favourite thing that happened, and the reason I wanted to be writing code again.

The app has 85 unit tests and 73 instrumented tests, running in CI on every push.
Last week, all of them were passing while **the app crashed on launch for every
single person who installed it.**

A ViewModel's saved-state handle is seeded from the extras of the intent that
launched the screen. The launcher passed `"first_run"` as the string `"1"`. The
ViewModel read that same key as a boolean. `ClassCastException`, thrown inside a
constructor, before anything was drawn.

It was reachable by exactly one group of people: **those who had just installed
the app.** The code path only runs when nobody is enrolled yet. I had five people
enrolled, so I had never once taken it. Neither had any test, because no test
drove a real screen — every ViewModel built its own database, so testing a screen
meant testing it against my actual photo library, which I'd ruled out early after
an automated tap run recorded 43 spurious judgements about my own family.

Fixing the crash was twenty minutes. The interesting work was the week after:
putting a seam between the screens and the database so a test can hand a screen a
fake, and then writing the tests that had been impossible.

When those tests passed first time, I didn't believe them. So I reintroduced the
original bug on purpose — made the buttons advance the queue and write nothing —
and five of the six failed. **A test that has never failed hasn't told you
anything yet.**

Everything else in that fortnight came from the same place: looking at the actual
screen on an actual phone. A caption from a finished queue painting itself over a
grid of 113 photos. A warning telling someone with their whole family enrolled
that photos of their children would be deleted. A Hebrew layout where a Latin
filename sat in the middle of a right-to-left row because text alignment resolves
from the first strong character.

![Hebrew, fully mirrored](images/home-hebrew.png)

None of those were caught by a test. All of them were caught by opening the app.

---

## Two decisions I measured instead of arguing about

**Compose.** The reasonable question about a 2026 Android app built on the View
system is "why?". So I ported one screen and counted. It came out at 286 lines
against 125, and the release build grew by 16 MB — because the View screen reuses
a design system that already exists and the Compose one could reuse none of it. I
kept the ported screen in the repository as the evidence and left the rest alone.
The saving Compose is sold on arrives at screen five, after you've built the
second design system.

**R8.** Minification was off, because TFLite and ML Kit reach for classes by name
and a wrong keep rule fails at runtime in a build that compiled cleanly. The
specific danger is that a renamed class silently changes the numbers every
threshold in the app is fitted against. So before turning it on I took a
fingerprint of every face embedding in the database — 1216 faces, sum
479.794662 — turned R8 on, re-scored, and compared. Identical to six decimal
places. The release build went from 67 MB to **38.5 MB**.

---

## What it doesn't do

- **Videos.** 315 of them on my phone, completely unhandled.
- **Other people's phones.** The 85% and the 97.5% are from one library — mine.
  Your numbers will differ.
- **The Play Store.** The face model's weights have no clear commercial licence.
  The repository ships no weights at all; a script fetches them from the original
  MIT-licensed source. Until that's resolved, it's a free APK from this page. If
  you know this corner of the licensing world better than I do, I'd genuinely
  like to hear from you.

---

## The code

It's all public: **[github.com/royiby/PicFilter](https://github.com/royiby/PicFilter)**

The testing document is the one I'd read first. It's written to say what *isn't*
covered as carefully as what is, including the bugs above and the ones I haven't
got to. That seemed more useful than a document claiming everything is fine.

---

*I'm Royi Benyossef. I build things and write down what they cost.*

---

*Every face in these screenshots is pixelated and the enrolled names are boxed
out: they are photographs of my own family, and the app shows real names on
screen.*

*Also in [עברית](Hebrew).*
