---
layout: post
title: "dzcb 0.4 and RadioFoundry"
---

After a few years away from [`dzcb`](https://github.com/mycodeplug/dzcb), I picked it back
up last week due to some interest from a contributor [@AlwaysLearningTech](https://github.com/AlwaysLearningTech).
With the advancements in LLM coding, it's really reduced the effort bar for reviewing and
maintaining hobby projects, which has been breathing life back into some of my older
stalled projects (aprs3, winlink, scanner).

But it's also greatly accelerated the open source and hobby projects of
those all around the world, allowing for the creation, porting, and maintenance of wonderful
projects like [RadioFoundry](https://github.com/RadioFoundry/RadioFoundry).

I had heard talk recently of a strong custom firmware scene for TYT MD-UV380 and the screenshots
today had me drooling, so I installed it. The process was remarkably easy and
worked entirely in a browser (I recommend Firefox, since the backups kept failing for me on Chrome).

And within an hour or so of installing, I was able to put out a dzcb-0.4.0 release
[[changelog]](https://github.com/mycodeplug/dzcb/releases/tag/0.4.0) with support
for the RadioFoundry web codeplug editor and push it to my radio. What would have taken
hours in the past of focused effort was just a casual prompt and some testing away.
For projects like this, what amounts to a data translation exercise, nothing can
beat the LLM. It's writing thorough tests, it's probing edge cases, and it's chasing
down bugs and problems that I wouldn't have the time nor inclination to even bother with.

# Open-firmware Codeplug

RadioFoundry and many other custom radio firmwares are standardizing on an on-chip
and interchange format that allows for better interoperability between firmwares and
radios, which is something I can get behind 100%.

One particular benefit I appreciate from this firmware (and OpenGD77 when that was a thing),
is being able to treat a DMR repeater as a channel with a settable talkgroup rather
than a zone with a bunch of channels that have fixed TX Groups. It just fits so much
better for amateur radio use cases, it makes the programming simpler, and in a lot
of ways reduces the need for what `dzcb` was written to do.

But not everything supports that yet, and it is still nice to have the translation
layer to work with different output types in a mostly consistent way.

# Also new in 0.4

* YSF (System Fusion) channels, only in the RadioFoundry output for now. It's super cool that the new open firmwares are supporting a wide range of digital modes in existing cheap hardware. I never thought my MD-UV380 would transmit C4FM 😲.
* Repeaterbook zones work again, but you need
  [your own token](https://github.com/mycodeplug/dzcb#repeaterbook-proximity). Without
  one, `dzcb` skips those zones. Please don't publish codeplugs containing Repeaterbook
  data without their permission.
* Newer Anytone CPS formats for the 578, 878, and 890 (Thank you to [@AlwaysLearningTech](https://github.com/AlwaysLearningTech))
* TX Permit setting for digital simplex channels, in the dmrconfig and editcp outputs (Thank you to [@singlethink](https://github.com/singlethink))
* Transmit offsets are no longer rounded to 0.1 MHz. Repeaters with an odd split were
  getting the **wrong transmit frequency**, so rebuild your codeplug if you use any.

The RadioFoundry output is brand new, and it worked for me. But as a responsible control
operator, it is on you to check your settings and channels before transmitting.

If you find a problem, please let me know on
[github](https://github.com/mycodeplug/dzcb/issues/new) or via email.
