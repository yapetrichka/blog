---
title: 'BOKOM: Street Drift launches on iOS — Building a drift game for 60 FPS'
date: '2026-12-21'
excerpt: "I built BOKOM in Unity for iPhone and iPad. Here's how I handled 120 Hz vehicle physics, wet asphalt reflections and a 60 FPS target on an iPhone 13."
---

I've just released BOKOM: Street Drift, a mobile drifting game I've been developing independently in Unity.

The project started with a fairly simple idea. I wanted to make a drifting game that felt good to drive on a phone, with detailed cars, believable lighting and enough performance to run at 60 FPS.

Getting all three to work together took quite a bit of experimentation.

![A white sedan outside the Kontur shopping mall in BOKOM: Street Drift](/assets/img/posts/bokom-kontur.jpg)

## Vehicle physics

I built a custom vehicle physics system that runs at 120 Hz, independently of the rendering frame rate.

It handles tire grip, weight transfer, suspension, steering and drivetrain behavior. Each car has its own configuration, which affects how it enters a drift, responds to throttle and recovers during transitions.

There's also a difference between driving on dry and wet asphalt. The wet surface has 70% of the grip of the dry one, so you can initiate a slide at lower speeds and carry it through corners differently.

You can drive freely around the location or enter scored events, unlock cars and progress through the game.

![A black sedan drifting past a striped post and a trackside camera](/assets/img/posts/bokom-drift.png)

## Rendering the cars and the environment

BOKOM runs on Unity 6 using the Universal Render Pipeline. I spent a considerable amount of development time working on the rendering side of the game.

One of the challenges was making the cars feel connected to their surroundings. The paint and glass use a reflection map captured from the actual location, with box projection to account for the car's position.

Wet asphalt required a different approach.

![Raindrops on a black sedan and its reflection in the wet asphalt](/assets/img/posts/bokom-wet-paint.png)

The buildings and sky are reflected using precomputed environment data. For the moving car, I render a simplified version of its geometry from a mirrored camera.

The same lightweight model also casts the car's shadow. This allows me to keep the detailed model visible to the player without rendering all of its geometry multiple times.

Headlights and taillights have their own reflections on the wet surface, alongside rain ripples and water spray.

## Getting to 60 FPS on an iPhone

Most of my performance testing was done on an iPhone 13.

One of the more surprising things I found during development was that pausing the game could consume more GPU power than actually driving.

The entire 3D scene was still being rendered 60 times a second behind the pause menu. I changed this so that once the scene stops moving, the game captures the frame and displays it behind the interface until you resume.

I also implemented dynamic resolution that responds to device temperature and frame times.

During a ten-minute development benchmark on an iPhone 13, the wet environment averaged 59.8 FPS on the High preset with dynamic resolution enabled.

The game also runs a graphics test on first launch to select settings for the device.

## Available now

BOKOM: Street Drift is available for iPhone and iPad as a paid game, with no ads or in-app purchases.

[Get BOKOM: Street Drift on the App Store](https://apps.apple.com/app/id6816740805)
