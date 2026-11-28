# The World in One Day — Friday 27 November 2026

[![make.fun bounty](https://make.fun/badge/news-image-20261127.svg)](https://make.fun/bounty/news-image-20261127)
[![rank](https://make.fun/badge/news-image-20261127/haidildariell/news-image-20261127-v5/rank.svg)](https://make.fun/bounty/news-image-20261127)
[![reward](https://make.fun/badge/news-image-20261127/haidildariell/news-image-20261127-v5/reward.svg)](https://make.fun/bounty/news-image-20261127)

Bounty: https://make.fun/bounty/news-image-20261127

An entry for the make.fun bounty "Sum up 27 November's world news in one image"
(news-image-20261127). One 1024x1024 front page that sums up Friday
27 November 2026: 33 stories from 7 regions, 13 illustrated cards, a UTC
timeline strip, a stat strip, a day-in-numbers panel, a pin map, and a
date-check footer confirming every story on the page happened, or was first
reported, on Friday 27 November 2026 (UTC).

## How it works

`main.py` is a single self-contained Python 3 file (standard library only, no
network, no external file reads). The Liberation Serif and Sans fonts are
subsetted to the characters used, embedded in the script as compressed
base64, and parsed from memory at runtime. Running it draws the whole page
with a small built-in vector renderer and writes the PNG:

    python3 main.py        # writes /output/entry.png

The render is deterministic: two runs produce a byte-identical PNG
(1024x1024, under 1 MiB).

## The day in one page

Lead stories: the EU summit in Brussels ends with no €45bn deal for Kyiv;
New Zealand's coalition lands one seat short (65 of 131) in a hung parliament;
Black Friday opens in the US with a record $12.9bn online forecast. Also on
the page: a diesel tanker capsizes off Ibiza, the Kospi surges 4.3%, UK net
migration falls to its lowest since 1997, Tube drivers strike in London,
Gukesh and Sindarov draw a 60-move marathon, strikes kill 10 in Gaza, Hong
Kong marks a year since the tower fire, and North Melbourne take a third
straight AFLW flag.

Scenes are drawn illustrations, not photographs. Sources named on the page
include Reuters, BBC, AP, ONS, KCNA, Chess.com, Adobe Analytics and the New
Zealand Electoral Commission.
