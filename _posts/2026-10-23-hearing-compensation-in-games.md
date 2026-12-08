---
layout: post
llm: true
title: "Asymmetrical Hearing Compensation in Games. With Skill.md"
excerpt: "A single stereo output won't help hearing balance. If one ear hears frequencies more than the other, you will need to identify this on a per player basis. Here is a hearing tool to support asymmetrical hearing compensation for games such as call of duty, you can export the settings from left/right EQ slider values to dial straight into Modern Warfare, Black Ops or any channel equaliser."
categories: [game dev👾]
image:
  feature: feature/audio.png
  rounded_thumbnail: true
comments: true
---

Most of us don't hear the same out of both ears. A head cold that never fully cleared, years of shooting without plugs, or just the luck of the draw — small left/right differences are extremely common and usually go unnoticed in day-to-day life. In a competitive shooter they matter a lot. Directional audio is how you place footsteps, reloads and gunfire, and if one ear is quieter at the frequencies those sounds live in, everything drifts slightly toward your stronger side. You end up turning the wrong way.

## EQ doesn't fix it

Games like *Modern Warfare* and *Black Ops* ship with an audio equaliser, but it usually applies the **same** curve to both ears. That's great for taste — more bass, crisper highs — and useless for balance, because the problem isn't the overall tone, it's the **difference between your ears**. Boosting 4&nbsp;kHz on both channels keeps the imbalance exactly where it was; it just makes it louder.

What you actually want is a **per-channel correction**: a small boost on the weaker ear, at the specific frequencies where it's weaker, so a centred sound lands centred in your head. That's hearing compensation, and it's the same idea a hearing aid uses — just applied at the game's EQ instead.

<iframe src="/tools/hearing-compensation/" width="100%" height="900" style="border:0;max-width:760px"
  allow="autoplay" title="Ear Balance Tuner"></iframe>

## Here is a tool to get your settings

The hard part is knowing how much to boost and where. You can't eyeball it. So I built a small browser tool that runs a quick per-ear threshold test — a tone fades up in one ear at a time across eight frequencies, and you tap the moment you hear it. The quieter a tone you can detect, the better that ear hears that pitch. From the gap between your ears it works out a left/right correction.

The part I wanted to get right for this post is the **output**. It's no use handing someone a wall of decibel numbers when the game gives them a row of sliders. So the tool now shows the result as a **visual equaliser** — one bar per frequency band, per channel, positioned exactly where your in-game slider should sit. You tell it how your game's sliders are scaled (units per dB and the slider's max), and it maps everything onto that range, flagging any band that needs more boost than your slider allows. Then you just copy the picture onto your game's EQ.

A few things worth knowing before you trust the numbers:

- **Use headphones**, one driver per ear — speakers can't isolate a channel, so the test can't work.
- **Set your volume once** at the start and leave it alone. If you nudge it mid-test the comparison between ears drifts.
- **Check your channels aren't swapped** first (the tool has a button for it). A reversed earcup inverts every result.
- The **Both** button on each band is the real confidence check: play a corrected tone in both ears and nudge until it sits dead-centre in your head.

A browser can't be calibrated to real-world decibels, so this measures the *relative balance* between your ears, not your absolute hearing. That's exactly what you need to even out game audio, and nothing more. If you notice a persistent difference between your ears, ringing, or any pain, that's worth raising with an audiologist rather than an EQ slider.

Give it a go and set your game's equaliser to match — footsteps should snap back to where they actually are.


## Here is a skill

Typing numbers into a menu is fiddly, and not every game exposes a per-channel EQ to type them into. So I packaged the whole thing as a Claude Code skill for Unity projects. Point an agent at your game and it installs and configures [Valve's Steam Audio](https://valvesoftware.github.io/steam-audio/doc/unity/index.html) for proper HRTF spatial audio, then drops in a hearing settings menu where the player pastes the tuning link from the tool above (its **Copy link to this tuning** button) — same eight bands, same left/right values — and the game applies their per-ear correction to the spatialised mix, saved per player. It moves the hearing-aid idea off the game's stock equaliser and into the audio engine itself.

<div markdown="0"><a href="https://raw.githubusercontent.com/corriedotdev/corrie.dev/master/tools/steam-audio-hearing-compensation/SKILL.md" class="btn btn-success" download >Download Skill.md</a></div>

Truthfully you could go further and build the hearing test itself into your title, for left and right channels, so players can re-measure accurately each time they play. I'd encourage that, and I'll be implementing it in future titles.

