# LumaSync: An Intelligent and Modular Music-Reactive Lighting System

<!-- Title is a suggestion. Each member adds their own line below. -->

Tenzin Youtso, Student ID, Email
Muhammad Elahi, Student ID, Email
Remsha Akbar Hussain, Student ID, Email
Sathvik Chandrasekaran, Student ID, Email
Rohan Chandan, Student ID, Email

> **Status:** rough draft (Sathvik, Dec 1). Everyone: read it and comment in the pull request.
> **Target length:** about ¾ page. The template asks for three things: (1) objectives,
> (2) the technical modules, (3) what Sections II and III contain. They are marked below.

---

## I. Introduction

<!-- (1) Problem and objectives -->

Lighting shapes how an audience experiences live music. Lighting that truly follows the music,
however, needs a skilled operator, and most small venues, student events and independent club
nights cannot afford one. Their lights run a fixed loop, or a "sound-active" mode that pulses
with the volume and ignores the music's structure. Existing products split into two groups.
Tools such as SoundSwitch [SoundSwitch] and rekordbox Lighting [rekordbox-plans] know the song,
but only inside specific DJ software and only for tracks analysed in advance [rekordbox-faq].
Tools such as MaestroDMX [MaestroDMX] and QLC+ [QLCplus] react to any audio, but only to the
last beat. Low-cost systems are reactive and generic; intelligent systems are expensive and
tied to pre-programmed material.

The objective of this project is a low-cost lighting controller, run from a laptop, that listens
to the music and drives real stage lights over DMX512-A [E1.11], the standard control signal for
stage lighting, without a human operator. The design rests on two principles. The first is a
**baseline that works alone**: from a microphone only, the system tracks the beat and produces a
music-synchronised show. The second is **superposition**: every further input, such as a direct
feed from the DJ mixer, DJ controls over MIDI, a library of planned looks for known songs, or a
machine-learning estimate of the music's mood, is a layer added on top of the baseline. A missing
layer counts for zero, so the show never stops. The output side is equally modular: a new
lighting rig needs a new patch file, not new code. Because the system flashes lights
automatically, it enforces the photosensitive-seizure limit of no more than three flashes per
second [WCAG22], [Harding2005].

<!-- (2) The technical modules -->

The system is divided into five technical modules, each owned by one member, which exchange data
only through a fixed software contract so that each can be built and tested in parallel:
(1) Signal Processing of Audio, which turns microphone or line audio into frequency-band and
spectral features; (2) Real-Time Adaptive Lighting Control and LED Interface, which maps the
requested look onto each fixture and outputs DMX; (3) Rhythm, Tempo and Transient Detection,
which tracks onsets, tempo and beats live; (4) Superposition of Inputs and Latency Optimization,
which blends all layers into one safe output within the delay budget people notice; and
(5) Machine Learning: Mood and Crowd-Energy Estimation, which estimates the music's mood and
recognises known songs.

<!-- Progress, one or two sentences. Keep or cut once the rubric is out. -->

A first prototype already runs the full chain end to end, and on December 1 it drove the lighting
rig at our partner venue, Resonnce in Hamilton, through a USB-to-DMX interface for the first time.

<!-- (3) What Sections II and III contain -->

Section II presents the system block diagram and, for each module, its objective, requirements,
the methods reviewed in the literature, a comparison of those methods against the requirements,
and the method adopted. Section III lists each module's tasks, estimated hours, owners and
status, with a link to the group's online milestone tracker.

---

## Notes for reviewers

- Citations use keys; full entries are in [references.md](references.md). All keys above were
  checked in September (DOIs against Crossref, product pages, standards on the publisher's site).
- Open question: keep the "progress so far" sentence here, or move it to Section III?
- Module 5's name is still under review (`docs/ONBOARDING.md`). Update the title here if it changes.
