---
layout: post
title: "dzcb 0.4 and RadioFoundry"
---

After a few years away from [`dzcb`](https://github.com/mycodeplug/dzcb), I'm back
with a 0.4.0 release
[[changelog]](https://github.com/mycodeplug/dzcb/releases/tag/0.4.0), and it's because
the [RadioFoundry](https://github.com/RadioFoundry/RadioFoundry) firmware has gotten
_so_ rad. It's free, MIT-licensed firmware for a bunch of affordable DMR radios.

# One channel, many talkgroups

On an Anytone or TYT, every talkgroup on every repeater needs its own channel. That's
a pain for ham DMR, where a single repeater might carry 20 or more talkgroups.
Expanding all of those into channels is a job I wrote `dzcb` to do.

With RadioFoundry, a repeater is one channel with a list of talkgroups. Hold `#` to
pick one, then press PTT. OpenGD77 has a similar layout, and it's much nicer for
amateur use.

With all of the PNWDigital and SeattleDMR repeaters plus some simplex, `dzcb` makes
2,223 channels for an Anytone 878. For RadioFoundry, it makes 163. That
**significantly reduces the need for `dzcb`** in the first place!

But I still don't like editing codeplugs by hand, so `dzcb` can now write one for the
RadioFoundry [Codeplug Editor](https://radiofoundry.org/codeplug/index.html):

```
pip install dzcb
python -m dzcb --pnwdigital --seattledmr --default-k7abd \
    --radiofoundry -- /tmp/my-codeplug
```

Open `/tmp/my-codeplug/radiofoundry/codeplug.yaml` in the editor, set your DMR ID and
callsign, and write it to the radio.

# Also new in 0.4

* YSF (System Fusion) channels, only in the RadioFoundry output for now. There are at
  least 2 of these repeaters in my area that I want in my codeplug.
* Repeaterbook zones work again, but you need
  [your own token](https://github.com/mycodeplug/dzcb#repeaterbook-proximity). Without
  one, `dzcb` skips those zones. Please don't publish codeplugs containing Repeaterbook
  data without their permission.
* Newer Anytone CPS formats for the 578, 878, and 890
* Transmit offsets are no longer rounded to 0.1 MHz. Repeaters with an odd split were
  getting the **wrong transmit frequency**, so rebuild your codeplug if you use any.

Thank you to [@AlwaysLearningTech](https://github.com/AlwaysLearningTech) and
[@singlethink](https://github.com/singlethink) for contributing to this release.

The RadioFoundry output is brand new, so check your channels before transmitting. If
you find a problem, please let me know on
[github](https://github.com/mycodeplug/dzcb/issues/new), email, or leave a comment below.
