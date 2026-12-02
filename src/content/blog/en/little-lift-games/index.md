---
title: "A game studio made of one person and an assembly line"
description: "In paragliding, the rising air that carries you up is called lift. Find it, and you circle up into the sky. That's how my games should feel: a little lift in your day. So my game studio is now called Little Lift Games."
date: 2026-11-28T23:00:00+01:00
translationKey: little-lift-games
category: games
tags: ["AI", "ClaudeCode", "AIAgents", "GameDev", "CasualGames", "IndieDev"]
cover: ./cover.png
coverAlt: "Cover image: A game studio made of one person and an assembly line"
---

**In paragliding, the rising air that carries you up is called lift. Find it, and you circle up into the sky. That's how my games should feel: a little lift in your day. So my game studio is now called Little Lift Games.**

---

In late November I had built my own app store: Karakuri, a factory that builds and checks browser games against fixed rules, plus a launcher where they end up. Within a week that turned into something bigger. **[Little Lift Games](https://littlelift.games/en/)** is a small studio for casual games: short, friendly games for the train or your coffee break. Ten are on the [game shelf at littlelift.games](https://littlelift.games/en/games/), and eight of them are already on [Google Play](https://play.google.com/store/apps/developer?id=Little+Lift+Games). I'm working on Apple's App Store right now.

The studio is just me. An assembly line of AI agents does the rest.

![Left, the studio page littlelift.games; right, the game shelf on a phone](./1-studio.png)

## The game is the smallest part

A finished game isn't a published one. In between sits a long list: build the Android app, write the store listing, images in every format, translations, privacy policy, ads, upload, wait for Google's review, update the website. For one game that's an afternoon. For ten, it's a job, and the App Store adds it all over again.

That's what a studio really is: not the game, but everything around it. And almost all of it follows rules.

## Two stations on the line

**Karakuri builds.** I describe a game, Claude builds it on a shared kit and checks it in a real browser after every change. Only what's green goes live.

**Werft ships it.** Werft is German for shipyard. It picks up every green game from Karakuri and turns it into an Android app. It writes the store listing in 20 languages, renders the store images and sets up the ads, all the way to release on Google Play. New versions reach installed apps without a store release. On the side it keeps littlelift.games up to date: every game I approve shows up there with copy and images from Karakuri.

![Left, Karakuri with green checks and status; right, the fleet in Werft with each game's Google Play status](./2-fliessband.png)

## Free in the browser, ads only in the store

In the browser and as an installed web app (PWA), every game is free and ad-free. That stays that way, for every new game too. Many of them are now also on Google Play, though. There you get an ad break now and then, and if you don't want it, a one-time €1.99 makes it go away. I'm working on Apple's App Store right now, and it will work the same way there.

On Google Play so far: [Morserunner 2](https://play.google.com/store/apps/details?id=dev.wust.morserunner2&hl=en&referrer=utm_source%3Dblog%26utm_medium%3Darticle%26utm_campaign%3Dlittle-lift-games), [Shuttle Jam](https://play.google.com/store/apps/details?id=dev.wust.shuttlejam&hl=en&referrer=utm_source%3Dblog%26utm_medium%3Darticle%26utm_campaign%3Dlittle-lift-games), [One More Slice](https://play.google.com/store/apps/details?id=dev.wust.onemoreslice&hl=en&referrer=utm_source%3Dblog%26utm_medium%3Darticle%26utm_campaign%3Dlittle-lift-games), [Thermikdoku](https://play.google.com/store/apps/details?id=dev.wust.thermikdoku&hl=en&referrer=utm_source%3Dblog%26utm_medium%3Darticle%26utm_campaign%3Dlittle-lift-games), [Thermix](https://play.google.com/store/apps/details?id=dev.wust.thermix&hl=en&referrer=utm_source%3Dblog%26utm_medium%3Darticle%26utm_campaign%3Dlittle-lift-games), [Animal Escape](https://play.google.com/store/apps/details?id=dev.wust.animalescape&hl=en&referrer=utm_source%3Dblog%26utm_medium%3Darticle%26utm_campaign%3Dlittle-lift-games), [Fluffball](https://play.google.com/store/apps/details?id=dev.wust.fluffball&hl=en&referrer=utm_source%3Dblog%26utm_medium%3Darticle%26utm_campaign%3Dlittle-lift-games), [Purravity](https://play.google.com/store/apps/details?id=dev.wust.purravity&hl=en&referrer=utm_source%3Dblog%26utm_medium%3Darticle%26utm_campaign%3Dlittle-lift-games).

Why? Because I want to find out how far a one-person studio can get. And that includes the stores, with everything they ask for. Where ads are allowed is a rule the agent applies on its own: never at launch, never mid-game.

![The same game twice: free and ad-free in the browser, on Google Play with ads you can buy your way out of for €1.99](./3-zwei-wege.png)

## What I'm taking away

A studio used to need people for the store, translation, graphics and releases. Today those are stations on a line, and each one can be described and checked. What doesn't go on the line: deciding whether a game is good enough. I play every one of them thoroughly myself before it ships. **A studio today isn't a question of headcount anymore, it's a question of pipeline.** Taste is still handmade.

---

You can play at **[littlelift.games](https://littlelift.games/)**. Free and ad-free in the browser, and it's staying that way.

**Which part of your work would you put on the assembly line first, and which part never?**

*Screenshots: real interfaces of littlelift.games, Karakuri, Werft and Google Play.*
