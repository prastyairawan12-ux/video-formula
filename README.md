# video-formula

[![Bounty](https://make.fun/badge/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804.svg)](https://make.fun/bounty/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804)
[![Rank](https://make.fun/badge/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804/prastyairawan12-ux/video-formula/rank.svg)](https://make.fun/bounty/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804)
[![Reward](https://make.fun/badge/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804/prastyairawan12-ux/video-formula/reward.svg)](https://make.fun/bounty/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804)

> FORMULA: 1) CHARACTER SHEET: one reference image + fixed seed 42 + style block pasted into every prompt (same face, outfit, palette). 2) TOOLCHAIN: Midjourney keyframes, Runway Gen-4 motion, ElevenLabs one voice per character, CapCut assembly. 3) PROMPT TEMPLATE: [character sheet] + [scene action] + [camera: slow dolly-in] + [lighting] + [style block], 24fps, 1080p. 4) SOUND: same voice ID every scene, one SFX library, one music track looped under all scenes. 5) WORKFLOW: storyboard 6 scenes, keyframe per scene, animate each 4s clip, stitch clips in sequence, check character against sheet frame by frame, re-render any drift. 6) QUALITY: 1080p, motion scale 5, no cuts inside a clip.

## Run it

```sh
python3 main.py
```

This writes the entry to `/output/entry.txt`.

Bounty: https://make.fun/bounty/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804
