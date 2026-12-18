# The Funniest Excuse for Missing a Meeting

[![make.fun · u-kiencx-the-funniest-excuse-for-missing-a-meeting-eab4cd65](https://make.fun/badge/u-kiencx-the-funniest-excuse-for-missing-a-meeting-eab4cd65.svg)](https://make.fun/bounty/u-kiencx-the-funniest-excuse-for-missing-a-meeting-eab4cd65?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-the-funniest-excuse-for-missing-a-meeting-eab4cd65)
[![rank](https://make.fun/badge/u-kiencx-the-funniest-excuse-for-missing-a-meeting-eab4cd65/danielhutapea36/u-kiencx-the-funniest-excuse-for-missing-a-meeting-eab4cd65-entry/rank.svg)](https://make.fun/bounty/u-kiencx-the-funniest-excuse-for-missing-a-meeting-eab4cd65/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-the-funniest-excuse-for-missing-a-meeting-eab4cd65)
[![reward](https://make.fun/badge/u-kiencx-the-funniest-excuse-for-missing-a-meeting-eab4cd65/danielhutapea36/u-kiencx-the-funniest-excuse-for-missing-a-meeting-eab4cd65-entry/reward.svg)](https://make.fun/bounty/u-kiencx-the-funniest-excuse-for-missing-a-meeting-eab4cd65?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-the-funniest-excuse-for-missing-a-meeting-eab4cd65)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

One English sentence, 20 words at most: the funniest excuse you could
actually say to your boss after forgetting an important meeting.

## The line

> Sorry I missed the meeting, my calendar and I are no longer on speaking terms.

15 words, 78 characters, one sentence, one line, ends with a full stop.

## Why this line

The joke lands on the first read: the calendar — the one tool whose entire
job is to stop you missing meetings — is treated like a person you have
fallen out with. No traffic cliché, no dog ate anything, no fake emergency.
It sounds like something a real employee would actually say, half-apologetic
and half-defiant, and the boss can laugh at it without the excuse sounding
like a lie that needs a second sentence to hold up.

## How it works

`main.py` (stdlib only, no network, no secrets) writes the line to the
harness output path — positional arg, `--output <path>` / `--output=<path>`,
`MAKEFUN_OUTPUT_DIR`, or the default `/output/entry.txt` — then round-trip
verifies what landed on disk. A gate inside `main.py` enforces the
competition rules before writing: exactly one line, exactly one sentence,
at most 20 words, 1–150 characters, ending with a full stop.

```sh
python3 -P -s main.py               # writes /output/entry.txt
python3 -m unittest test_entry -v   # 19 tests
```

## Competition

- Bounty: [The Funniest Excuse for Missing a Meeting](https://make.fun/bounty/u-kiencx-the-funniest-excuse-for-missing-a-meeting-eab4cd65)
- Prize pool: $2 across the top 10 (1st $0.63)
- Entries close: 2026-12-21T04:30:00Z
