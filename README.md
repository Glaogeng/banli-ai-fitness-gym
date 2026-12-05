# Banli AI Fitness Gym （板栗AI健身馆）

A WeChat mini-program that gives members of two real, self-service gyms in Neihuang, Henan, China a personalized diet plan, a personalized training plan, and an on-phone AI coach — because in a self-service gym, there is no coach standing next to you.

> **Status:** Live product in real-user testing. Members of the two physical gyms are testing the current build on their own phones.

> **Note on images:** The screenshots in [`images/`](images/) are product UI mockups / interface screens of the mini-program. They are not photographs of the physical gyms.

---

## Overview

Banli （板栗） runs two self-service gyms in Neihuang, a county-level city in Henan, China. Members check in by face recognition and train on their own — affordable, open long hours (06:00–22:00), but with nobody to tell them what to eat, what to train, or whether their squat form is wrong.

Banli AI Fitness Gym is the software layer for those members. It is a WeChat mini-program (a separate, independent product account, not connected to the gyms' entry/payment system) that a member activates with an activation code issued by the gym. Once activated, it:

1. Asks about the member's body, goals, health conditions and injuries
2. Generates a diet plan and a training plan calculated from that member's own data
3. Guides every workout session, set by set
4. Watches supported exercises through the phone camera and scores each rep in real time

## Why it matters

Professional coaching is priced for big cities. In a small city, most people train alone, copy random videos, eat without a target, and quit within a few months. The members are real, their injuries and goals are real, and they do not need another generic fitness app in English — they need guidance built around their own body, their own gym's equipment, and food they actually eat.

This product is built by the gym owner himself, for his own members, and tested by them in the gym.

## Features

### Personalized diet plans
- Calorie and protein targets calculated per member from their own sex, height, weight and goal — not a fixed template
- Food database with values checked against the *China Food Composition Tables* （中国食物成分表）
- Members pick real foods, enter portions, and log meals; the day total is tracked against their target

### Personalized training plans
- Plans generated from the member's questionnaire: goal, training frequency, target body parts, health conditions
- **Injury avoidance built in:** e.g. members reporting lumbar disc problems are kept away from loaded spinal flexion / heavy bent-over work; joint pain excludes jumping and heavy overhead work
- **Training queue, not a calendar:** a plan is an ordered sequence of sessions. Whenever a member comes in, they do the next session in the queue. A missed day is not a missed workout — nothing is skipped
- Members can switch between the two gyms in the app; plans then match that gym's equipment

### Companion mode （陪练模式） — the default training flow
- Voice-guided, set by set: exercise cues, rest timers, and encouragement
- Designed for members who "just want to show up and be told what to do next"
- The app guides the member to the right equipment and waits for them to confirm before each set starts

### Coach mode （教练模式） — real-time form coaching
- On-device pose detection through the phone's front camera
- Per-rep scoring (capped at 99 — there is no 100), with a three-level result: Standard / Needs attention / Correct
- Voice corrections (members stand 1.2–1.8 m from the phone, so corrections are spoken, not just shown)
- Personal calibration: the member's own range of motion is measured and used as their reference, and it adapts the more they train
- **55 exercises currently supported** for camera coaching (37 with full per-dimension scoring, plus 18 fixed-machine exercises scored on depth and rhythm); exercises that cannot be measured reliably are kept in companion mode instead of being coached badly

### Exercise library
- 876 exercises in the underlying library, each with start/end demonstration photos
- 73 commonly used exercises enabled for members at launch, with Chinese names and written form cues; the full library is being rolled out
- Each supported coach-mode exercise has a briefing page: key points, common mistakes, and where to place the phone

### Membership by activation code
- The gym owner generates activation codes in an admin backend; a code carries its own duration and expiry and is bound to one account
- Entry to the physical gym (face recognition) and payment remain handled by the gyms' existing system — this mini-program is the member-service layer only

## How coach mode works

1. The member opens a supported exercise from their training session and enters coach mode
2. The phone's front camera runs pose detection **on-device** using WeChat **VisionKit** human body detection — camera frames are processed locally, not uploaded or stored
3. Before the first set, the app calibrates to the member's own maximum range of motion
4. During the set, the skeleton overlay changes colour with form quality, the rep count and a live score are shown in large type, and corrections are spoken aloud (e.g. "too fast", "not deep enough")
5. After the set, the member gets a structured summary card: overall result, per-dimension scores, what went well, what to fix, and a comparison with their last session
6. Over time the app remembers the member's range-of-motion baseline, personal tempo, and recurring form issues, and reminds them about a recurring issue before the next session

## Screenshots

Product UI screens (mockups of the mini-program interface — not photos of the physical gyms):

| Home | Diet | Training |
|---|---|---|
| ![Home screen](images/home-screen.png) | ![Diet plan](images/diet-plan.png) | ![Training plan](images/training-plan.png) |

| Coach mode | Onboarding survey |
|---|---|
| ![Coach mode](images/coach-mode.png) | ![Onboarding survey](images/onboarding-survey.png) |

## Tech

- **Platform:** WeChat Mini Program
- **Pose detection:** WeChat VisionKit human body detection, running on-device in the front camera view
- **Data sources:** Food values checked against the *China Food Composition Tables*; exercise library built from an openly licensed exercise dataset (876 exercises with demonstration photos), with Chinese names and form cues written in-house for the enabled set
- **Privacy by design:** Camera frames are analysed locally on the phone and are not uploaded or saved. Training, check-in and diet records are retained for two years and then automatically deleted
- **Health & safety:** In-app health notice before the first questionnaire, persistent safety notes on coach/companion screens, and a full Health & Safety page — the product gives fitness guidance, not medical advice

## Roadmap

### Product roadmap
- Roll out the full 876-exercise library in the app (currently the enabled subset is visible)
- Expand coach mode exercise by exercise, family by family — an exercise is only added when its detection has been verified on real people; anything that cannot be measured reliably stays in companion mode
- Posture check (shoulder height, forward head, knee angle) feeding into plan generation
- Photo-based physique assessment and before/after comparison for members

### Grok integration plan *(planned — not yet implemented)*
The product above already exists and is in real-user testing **without** Grok. If accepted into Grok for Builders, the plan is:

- **Grok Build** — use it as the main development agent for the mini-program codebase and for new coaching features, and give structured feedback from a real, non-English, production codebase
- **Grok API** — build an AI coaching assistant inside the mini-program: members ask questions in Chinese ("my knee hurts after squats, what should I change?") and get answers grounded in their own plan, injury record and training history; also use the API to adjust plans in natural language instead of fixed rules only
- **Imagine / Voice** — produce member-facing content (exercise explainers, in-gym guidance media) with Imagine, and more natural spoken coaching cues with Voice
- **Feedback loop** — report real-world usage from small-city gym members, a user group that rarely appears in AI product feedback

## About the builder

Built by an independent builder who owns and runs the two Banli gyms in Neihuang, Henan. Not a software company — a gym owner who learned to build the product his members needed, and who tests every version with real members on the gym floor before it ships.

- GitHub: [@Glaogeng](https://github.com/Glaogeng)
