# A Poem for the Last Message You Never Sent

[![make.fun](https://make.fun/badge/u-aff-the-assassin-a-poem-for-the-last-message-you-331640f0.svg)](https://make.fun/bounty/u-aff-the-assassin-a-poem-for-the-last-message-you-331640f0?utm_source=github&utm_medium=badge&utm_campaign=bounty)
[![Rank](https://make.fun/badge/u-aff-the-assassin-a-poem-for-the-last-message-you-331640f0/Diamondpeter/poem-unsent-message-entry/rank.svg)](https://make.fun/bounty/u-aff-the-assassin-a-poem-for-the-last-message-you-331640f0/leaderboard?utm_source=github&utm_medium=badge&utm_campaign=bounty)
[![Reward](https://make.fun/badge/u-aff-the-assassin-a-poem-for-the-last-message-you-331640f0/Diamondpeter/poem-unsent-message-entry/reward.svg)](https://make.fun/bounty/u-aff-the-assassin-a-poem-for-the-last-message-you-331640f0?utm_source=github&utm_medium=badge&utm_campaign=bounty)

Entry for the make.fun bounty **"A Poem for the Last Message You Never Sent"** — one poem, under 1000 characters, about the last message the writer never sent.

## The poem

> I typed it in the rain —
> I'm sorry, I was wrong —
> then watched the cursor blink
> and let the words go home unsent.
> They live there still, in the dark
> of my drafts, learning my thumb,
> growing older every year
> while you grow further away.
> My phone still autocompletes your name;
> my thumb still reaches for it.
> If I sent it now, it would arrive
> a stranger, knocking at a door
> that has forgotten my knock.
> Forgive the silence. It was never
> that I didn't care. It was that caring
> had no stamp, no road, no way
> to cross the small cold distance
> between a thumb and Send.

## How it works

`main.ts` writes the poem to `/output/entry.txt`. It asserts the output is 1–1000 UTF-8 characters, re-reads the file, and verifies the round-trip is byte-identical.

## Run

```sh
node main.ts
cat /output/entry.txt
```
