---
name: what-if-animation
description: Make a long "What if you..." animated story in Blender with Claude Code, step by step, from idea to finished video. Use when someone wants a narrated 3D cartoon story, or wants to fix stiff or jerky character movement.
---

# What-if animation

Work through the steps in order. Each one ends with something the creator looks at. Never start the next step without their OK.
You need Claude Code, Blender and FFmpeg.

The method is free to copy. Other people's characters, footage and music are not: always design your own.

## Study first
> Watch these videos frame by frame. Don't tell me what you think. Measure it. 1. How long is every shot? 2. How tall is the hero, counted in heads? 3. Where does the light touch the face?

Use videos the creator is allowed to analyse. Write the numbers in one text file and use them later as targets: average shot length, body height in heads, outline thickness, direction of the main light. Copy the numbers, never the character, the footage or the music.

## Step 0. Interview the creator
> Before we write anything, interview me. Ask me 5 questions, one at a time, about my own life: a person I would protect, a time I was laughed at, something I am afraid of, a place I know well, an object I still keep. Then build the story from MY answers. If an idea sounds like something you have seen before, tell me, and push me to go stranger.

Use the answers in every later step. Do not swap them for something more ordinary.

## Step 1. Idea
> Give me 10 "What if you..." ideas for a 10-minute animated story. Each one needs: one strange rule, a time limit, and one person the hero loves. For each idea, finish this sentence: "He loves ___, he was hurt by ___, and now he wants ___." Don't write the script yet. Let me pick first.

## Step 2. Script
> Write the script for idea [N]. About 1,700 words, "you" as the hero, present tense. Rules: someone speaks in the first 30 seconds; show it first, explain it after, two sentences maximum; the hero is never gone for more than 30 seconds; dialogue lines under 8 words. Then list every sentence that explains something before we see it, and fix those.

Check before showing it: read only the first and last line of each scene. If one scene does not cause the next, repair that first.

## Step 3. Voice
> Make the voice-over with a free local text-to-speech model. Record it in long takes, one paragraph at a time, not sentence by sentence. Then give me a file with the start time of every word.

Use only a voice the creator has the right to use. Shorten pauses over about 0.4 s. The word times set the length of every shot.

## Step 4. Characters
> Build the main character in Blender with Python. Round white head, drawn face, thick black outline, real body proportions, black coat. Give him ONE detail people will remember. Render him from the front, the side and the back, and wait for my OK. Do not copy an existing character.

When the first version comes back, put it next to a reference and name what is off, for example:
> The head is too big. I want him 3.5 heads tall. The hands need 5 fingers with knuckles. Show me front, side and back again.

Change head, clothes and detail to fit the creator's story. The description above is only an example.

## Step 5. Grey version
> Now build the WHOLE video as a grey version. Plain grey shapes, no materials, no lights, low resolution. Use the real voice-over and the real timing. Render it as one video and stop. Don't make anything pretty until I say yes.

This is the step people skip and regret. A fix here takes minutes.

## Step 6. Camera
> For every important action, make 4 shots: 1. wide: where are we; 2. close: what is coming; 3. the hit; 4. the face: how bad was it. Keep the camera on the same side of both people. If someone attacks, show him running in first. Never cut to him already standing there.

Between two shots, compare every person's position, facing, pose and props. They must match across the cut.

## Step 7. Movement
> Fix the movement in this shot. Real speed: a punch lands in about 3 frames at 24 fps. Power goes foot, hip, shoulder, hand. The other person reacts on the exact frame he is hit. Show the force: wind in the clothes, dust, things flying past. Then measure the speed of both hands in every frame and list every place where it suddenly jumps.

Measure with the script in this skill:

    blender -b film.blend -P scripts/measure_motion.py
    blender -b film.blend -P scripts/measure_motion.py -- --rig Hero --bones hand.L,hand.R

It lists jumps in speed and parts that stand perfectly still. It cannot see everything, so also look at the frames around each hit and check:
- the fist touches the surface of the body: not short of it, not inside it
- wrists and elbows bend the way real ones do
- feet do not slide while they carry weight
- nobody freezes after the hit: people breathe, shift weight, look around

## Step 8. Light, render, sound
> For every scene choose ONE main light and one color. The light must touch the face: one side darker, the color of the light on the skin, a shadow under the feet. Test one frame per scene and show me all of them in one image. After my OK: render at 1080p, then add wind, footsteps, impacts, and quiet music under the voice.

Render scene by scene, so one mistake costs one scene. Check free disk space before a long render.

## How to give notes
Ask for three things: the second, what is wrong, what is wanted.

> Second 45: he looks like he is standing. He should be falling. Tilt his body and let the wind pull his coat.

If the creator only says "make it better", ask which second and what they expected to see.

## Never
- Tell the creator a shot is good without looking at its frames.
- Publish, pay for or delete anything without a clear yes.
