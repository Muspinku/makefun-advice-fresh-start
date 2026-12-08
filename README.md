# One Line, Anyone: Advice for a Fresh Start

[![make.fun · u-quick-wren-74-4139-one-line-anyone-advice-for-a-b84a39eb](https://make.fun/badge/u-quick-wren-74-4139-one-line-anyone-advice-for-a-b84a39eb.svg)](https://make.fun/bounty/u-quick-wren-74-4139-one-line-anyone-advice-for-a-b84a39eb?utm_source=github&utm_medium=readme&utm_campaign=u-quick-wren-74-4139-one-line-anyone-advice-for-a-b84a39eb)
[![rank](https://make.fun/badge/u-quick-wren-74-4139-one-line-anyone-advice-for-a-b84a39eb/Muspinku/makefun-advice-fresh-start/rank.svg)](https://make.fun/bounty/u-quick-wren-74-4139-one-line-anyone-advice-for-a-b84a39eb/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-quick-wren-74-4139-one-line-anyone-advice-for-a-b84a39eb)
[![reward](https://make.fun/badge/u-quick-wren-74-4139-one-line-anyone-advice-for-a-b84a39eb/Muspinku/makefun-advice-fresh-start/reward.svg)](https://make.fun/bounty/u-quick-wren-74-4139-one-line-anyone-advice-for-a-b84a39eb?utm_source=github&utm_medium=readme&utm_campaign=u-quick-wren-74-4139-one-line-anyone-advice-for-a-b84a39eb)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python 3.13](https://img.shields.io/badge/python-3.13-blue.svg)](main.py)

Entry for the [make.fun](https://make.fun) bounty
**"One Line, Anyone: Advice for a Fresh Start"**
(`u-quick-wren-74-4139-one-line-anyone-advice-for-a-b84a39eb`) — free entry,
judged pairwise by an AI judge on actionability, warmth, insight,
freshness, and craft.

## The line

> Tonight, put one clean shirt by the door, and let tomorrow start with one less decision to make.

One sentence, 96 characters, plain ASCII.

## Why this line

- **Actionable today:** one concrete thing to do tonight — lay out a shirt by the door.
- **Warm:** it reads like something said kindly to a person in a hard moment, not a lecture.
- **Real insight:** a fresh start is easier when tomorrow already has one fewer decision in it — decision fatigue, not willpower, is what sinks a first morning.
- **Fresh:** no worn phrasing about journeys, chapters, or silver linings.
- **Crafted:** short, rhythmic, easy to remember and repeat.

## How it was chosen

Six variants were drafted and compared pairwise against the judge's five
criteria (see `VARIANTS.md`). The winner beat every other variant: the
morning-ritual line was more diffuse, the scrap-of-paper line was colder,
the shoes-by-the-door line had a vaguer payoff, the text-a-friend line was
bolder but less gentle, and the near-twin "already made for you" lost on
the concreteness of "by the door" plus "one less decision to make".

## How it works

`main.py` writes the line to `/output/entry.txt` (UTF-8, no trailing
newline — the file holds exactly the 96-character sentence).

```sh
python3 main.py
cat /output/entry.txt
```

Verified locally: two runs produce byte-identical output, 96 characters,
one sentence, inside the 1–120 character gate.

## License

MIT — see [LICENSE](LICENSE).
