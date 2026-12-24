---
layout: page
title: Projects
---

# [repeater map](/repeaters)

Just what it sounds like, [plotting repeaters on a map](/repeaters)...
But not just any repeaters, these are the ones that myself or other local hams
personally use and can vouch for. Where possible, I've tried to provide useful
comments and reports as well as net schedules, but it's sure to get out of date.

I also want to visualize, refine, and understand the amateur supported
communications backbone in the Pacific Northwest and none of the existing
tools allow me the flexibility to combine arbitrary numbers of frequencies
and information across networks and state lines.

But mostly this is a practice project to get familiar with map libraries and
working with repeater data in preparation for a few APRS related projects
coming up.

# [`ham2mon`](https://github.com/madengr/ham2mon) - SDR multisignal scanner

## [**ham2mon-gui demo**](https://scanner.kf7hvm.com) (up as of 2021-01-03)

[`ham2mon-gui`](https://github.com/slavik0329/ham2mon-gui) originally by slavik0329
with some [modifications](https://github.com/masenf/ham2mon-gui)

## blog posts

* [ham2mon on macOS (overview)](/_posts/2020-09-11-ham2mon-multi-channel-scanner.md)
* [ham2mon on rock64](/_posts/2020-09-14-ham2mon-rock64-setup.md)
* [ham2mon scanner progress](/_posts/2021-01-03-ham2mon-scanner-progress.md)

# [`dzcb`](https://github.com/mycodeplug/dzcb/) - DMR Zone Channel Builder

Beta DMR codeplug generator for
[RadioFoundry](https://github.com/RadioFoundry/RadioFoundry), Anytone CPS
578/868/878/890, [dmrconfig](https://github.com/OpenRTX/dmrconfig), Farnsworth
[EditCp](https://www.farnsworth.org/dale/codeplug/editcp/) (TYT MD-UV380)
and [GB3GF CSV](http://www.gb3gf.co.uk/downloads.html) (OpenGD77).

**Latest release:** [0.4.0](https://github.com/mycodeplug/dzcb/releases/tag/0.4.0)
(December 2026) adds RadioFoundry output and YSF channels.
[Read the post](/_posts/2026-12-23-dzcb-0-4-radiofoundry.md).

The codeplug generator downloads data from [PNWDigital.net](http://www.pnwdigital.net),
[SeattleDMR](http://seattledmr.org), and [Repeaterbook](http://www.repeaterbook.com)
to combine into a WA/OR regional codeplug. Repeaterbook zones need
[your own token](https://github.com/mycodeplug/dzcb#repeaterbook-proximity)
and are skipped without one.

The main repo ([`mycodeplug/dzcb`](https://github.com/mycodeplug/dzcb))
contains the python source and builds codeplugs with default settings
for the MD-UV380, MD-UV390, MD380, MD390, 578, 868, 878, OpenGD77, and
RadioFoundry.

The [`mycodeplug/example-codeplug`](https://github.com/mycodeplug/example-codeplug/releases)
repo leverages the `dzcb` tool and adds
[some additional customizations](https://github.com/mycodeplug/example-codeplug/tree/main/input/default):
  * A list of repeater book locations for analog (local builds only)
  * Custom zone and contact ordering
  * Additional scanlists
  
[<img src="/images/kf7hvm-codeplug-screenshot.png" alt="downloading the generated codeplug">](https://github.com/masenf/kf7hvm-codeplug/releases)
  
Anyone can fork [`mycodeplug/example-codeplug`](https://github.com/mycodeplug/example-codeplug/),
enable github actions, and build their own customized codeplugs in the cloud.
See [walkthrough](https://github.com/mycodeplug/dzcb/blob/main/doc/WALKTHROUGH.md) for a step
by step guide.

See project [README.md](https://github.com/mycodeplug/dzcb/#dzcb) for supported
input/output formats and more usage information.

## related posts

* [dzcb 0.4 and RadioFoundry](/_posts/2026-12-23-dzcb-0-4-radiofoundry.md)
* [dzcb 0.3 sprint](/_posts/2021-03-14-dzcb-0-3-sprint.md)
* [Banned from Repeaterbook](/_posts/2021-02-07-banned-from-repeaterbook.md)
* [overview/demo](/_posts/2021-01-27-dzcb-demo.md)
* [release announcement](/_posts/2021-01-20-dzcb-dmr-zone-channel-builder.md)

# Miscellaneous Project Posts

* [kenwood MCP software with wine on macOS](/_posts/2020-09-18-kenwood-software-and-wine.md)

# Upcoming Projects

I've got a lot in flight, want to help out? Register on my [furer.co](https://furer.co) forum
where I keep track of the latest progress.

* simplextest.net - coordinating propagation testing
* qsowatch - a new way of visualizing DMR network traffic
* USB+standalone PTT switch w/ PC data+voice for Yaesu FT-2900
* HF multiband wire dipole
* Roll up J Pole (portable antenna)
* Cell phone autopatch
* APRS repeater info bot
* APRS multi user web client
* Kenwood TM-V71 / Raspberry Pi TNC / Packet setup

## [myCodeplug.com](http://mycodeplug.com)

Landing page / planning for my online DMR code plug editor in early development.
