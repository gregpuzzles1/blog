---
title: "Codevember-2026/29"
date: 2026-11-29T08:00:00-07:00
author: "Greg Christian"
description: "For Codevember Day 29, I used ChatGPT and Three.js to create Portal Pulse, an interactive portal experience."
summary: "A Codevember Day 29 experiment: sending glowing orbs into a luminous portal."
tags: ["Codevember", "Portal", "AI-assisted coding", "Three.js", "Interactive experience"]
featureimage: "portal-pulse-featured.png"
images: ["portal-pulse-featured.png"]
showTaxonomies: true
showSummary: true
---

Today is day 29 of the Codevember challenge. Codevember is a coding challenge where people build small projects based on a word or theme for each day in November. I am following [@thespite](https://x.com/thespite) (Jaume Sanchez Elias) on X. He generated an unofficial prompt list for every day. [Jaume’s post](https://x.com/thespite/status/2116974998212772095?a=Ja7aa-sznyd9T6J_JNo&s=46) Today’s day 29 prompt is:

{{< keyword >}}portal{{< /keyword >}}

I originally gave the Meta Pocket App a simple prompt something like: “Create a cool interactive page based on the word portal”. It created a nice little App. I then recorded a video while I used the App, and then gave the video to ChatGPT to see if it could reverse engineer it and give a prompt to use with ChatGPT. This is the prompt it gave, and what I started with using ChatGPT Work mode on my iPhone:

{{< alert icon="code" >}}

Theme for the day:

{{< keyword >}}portal{{< /keyword >}}

Build a complete interactive Three.js experience for Codevember 2026, Day 29. The keyword is portal, the title is Portal Pulse, and the project folder is /29/. Use the attached video as the visual reference.

### The scene

Fill the screen with a deep blue-black starfield. At its center, suspend a luminous portal with a cool white core, a violet halo, and several thin cyan and magenta rings. Tilt each ring on a different axis and vary its rotation speed. Scatter tiny sparks around the opening and let a few bright orbs drift through the scene.

Build the entire scene in 3D with Three.js. Arrange the stars, rings, orbs, and glowing interior at different depths so they show clear parallax as the camera moves. Looking from the side should reveal a layered opening, with rings and orbs passing both in front of and behind the core. Keep the glow soft enough that the individual rings and particles remain visible.

### Interaction and sound

- Tap or click the portal to launch a glowing orb from the point you touched. Give it a short curved path around the rim before it spirals into the core. When it arrives, send a ripple of light across the rings and play a soft chime.
- Drag the scene to orbit the camera around the portal and look into it from different angles. Distinguish a tap from a drag so rotating the view doesn’t accidentally launch an orb.
- Press Burst to launch a small volley of orbs. Stagger their arrivals so the ripples overlap and the chimes form a short arpeggio.
- Offer three palettes named Nebula, Solar, and Ember. Start with the blue, violet, and magenta colors from the recording. Change the rings, halo, sparks, and newly launched orbs together when a visitor picks a palette.
- Use the Web Audio API to synthesize the sounds. Give launches a quiet rising tone and arrivals a clear bell-like note with a short tail. Start with sound muted and let visitors enable it through a visible Sound toggle. Every interaction should also have clear visual feedback.

### Layout and accessibility

Keep the UI minimal. Show the title, the instruction “Drag to look around. Tap the portal to send an orb.”, three labeled color swatches, and compact Burst and Sound buttons. Keep the portal and controls in view on phones in both portrait and landscape, and leave as much space as possible for the scene.

Make the scene focusable and provide keyboard controls. Use the arrow keys to orbit, Enter to launch an orb, and Home to reset the view. Use native buttons, visible focus indicators, accessible names, and a selected state on the active palette that’s distinguishable without color alone.

Honor the system’s reduced-motion preference and offer a Reduce Motion toggle. In that mode, stop idle rotation and replace long orb trails and expanding ripples with a gentle change in the core’s brightness. Palette changes, manual viewing, and sound should still work. Limit particle counts and rendering resolution on mobile to keep the experience smooth.

{{< /alert >}}

I used GPT Sol 6.2 - High again. Three.js was used. The page is interactive and responsive. I gave it the prompt and it churned for about 12 minutes or so. I did five or six iterations. I hope it conveys the idea of a portal. Keep exploring!

Check out the build here: [Codevember Day 29 ~ portal](https://gregpuzzles1.github.io/codevember-2026/29/)
