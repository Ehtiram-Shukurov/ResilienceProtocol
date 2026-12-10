# Resilience Protocol

A PC VR escape room with an autonomous MetaHuman enemy, built in Unreal Engine 5.6.

> You can't fight back. You can only survive.

[![Gameplay preview: the enemy walking up the corridor](media/video/preview.gif)](https://youtu.be/MzoG5nX5VU8)

**[Watch the trailer (54 s)](https://youtu.be/MzoG5nX5VU8)** · [Original course demo](https://drive.google.com/file/d/1-g529OeXJKjoKnbQD4IJj7RUHxDDUOUf/view?usp=sharing) · [Course report](docs/report.pdf) · [Slides](docs/presentation.pdf)

I built it in Fall 2025 as my final project for CSCI 5619 (Virtual Reality and 3D Interaction) at the University of Minnesota. The idea comes from stress inoculation training, where people get used to pressure by facing it in steps. You're alone in a dark, abandoned building, you have tasks that need your hands, and something is looking for you.

## Three stages

| Stage | What you do |
|---|---|
| 1. Power | Find four colored fuses with a head-mounted light and snap them into the fuse box |
| 2. Access | Collect a door code from several computer screens and tap it into a 3D keypad with your fingertip |
| 3. Escape | Rotate four paintings until they match the reference images |

![The enemy in the corridor](media/current/enemy.jpg)

| ![Carrying a fuse](media/current/carry.jpg) | ![Screens with parts of the code](media/current/screens.jpg) |
|:---:|:---:|
| Carrying a fuse to the box | Parts of the code on the screens |
| ![Fuse box with all four fuses](media/current/fusebox.jpg) | ![Pressing the keypad by fingertip](media/current/keypad.jpg) |
| All four fuses in | Pressing the code in |

## How it works

**Enemy.** A MetaHuman that I made pale and blank on purpose, so it looks a bit wrong. It uses Unreal's `PawnSensing` to see you (it doesn't react to sound) and patrols to random reachable points, so you can't memorize its route. When it spots you it plays a sound and runs. If it catches you, the level starts over.

**Hands.** The puzzles are physical. Fuses snap into their slots on contact, and the keypad uses a small sphere collider on your fingertip, so you press the buttons instead of pointing a laser at them.

**Audio.** Two music tracks crossfade over half a second when the enemy changes state. Its footsteps get louder as it gets closer.

**Comfort and rendering.** A vignette darkens the edges of your view while you move, which is there for motion sickness. The project uses forward shading and MSAA and runs on a PC through OpenXR.

<details>
<summary>More screenshots</summary>

| | |
|:---:|:---:|
| ![Fuse box](media/screenshots/screenshot_fuse.png) | ![Keypad](media/screenshots/screenshot_keypad.png) |
| ![Atrium](media/screenshots/screenshot_atrium.png) | ![Interior room](media/screenshots/screenshot_interior.png) |
| ![Office desk](media/screenshots/screenshot_ai.png) | ![Enemy in a doorway](media/screenshots/thumbnail.png) |

</details>

## Limits

- I haven't run a user study, so I can't say it builds resilience. Only I and a few friends tried it, informally.
- I haven't published a measured frame rate.
- The enemy is simple. It chases what it sees and doesn't search rooms or hiding spots.

## About the course documents

The [report](docs/report.pdf) and [slides](docs/presentation.pdf) are what I handed in for the class, and I've left them as they were. Some things in them are out of date or wrong:

- They describe a standalone Quest 3 build at 72 FPS. What I show here runs on a PC.
- They say the enemy can hear. It only sees.
- The report credits the environment to the wrong creator. The right one is below.

## What's in this repo

Documents, screenshots and video. The Unreal project itself isn't here, because it's built on third party assets that I don't want to redistribute.

## Credits

- Environment: *Horror Office* asset pack by Daniel Dyatchin
- Enemy character: Epic Games MetaHuman
- Engine and VR template: Unreal Engine 5.6

## About me

Ehtiram (Ezra) Shukurov, MS Computer Science student at the University of Minnesota. My thesis is about avatar realism and stress in VR.

[Portfolio](https://ehtiram-shukurov.github.io/) · [GitHub](https://github.com/Ehtiram-Shukurov) · [LinkedIn](https://linkedin.com/in/ehtiram-shukurov)
