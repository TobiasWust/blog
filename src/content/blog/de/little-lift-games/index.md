---
title: "Ein Spielestudio aus einer Person und einem Fließband"
description: "Beim Gleitschirmfliegen heißt die Luft, die einen nach oben trägt, „Lift“. Wer ihn findet, kreist darin in den Himmel. So sollen sich meine Spiele anfühlen: ein kleiner Aufwind im Tag. Deshalb heißt mein Spielestudio jetzt Little Lift Games."
date: 2026-11-28T23:00:00+01:00
translationKey: little-lift-games
category: games
tags: ["KI", "ClaudeCode", "AIAgents", "GameDev", "CasualGames", "IndieDev"]
cover: ./cover.png
coverAlt: "Titelbild: Ein Spielestudio aus einer Person und einem Fließband"
---

**Beim Gleitschirmfliegen heißt die Luft, die einen nach oben trägt, „Lift“. Wer ihn findet, kreist darin in den Himmel. So sollen sich meine Spiele anfühlen: ein kleiner Aufwind im Tag. Deshalb heißt mein Spielestudio jetzt Little Lift Games.**

---

Ende November hatte ich mir meinen eigenen App Store gebaut: Karakuri, eine Fabrik, die Browser-Spiele nach festen Regeln baut und prüft, und einen Launcher, in dem sie landen. Daraus ist innerhalb einer Woche mehr geworden. **[Little Lift Games](https://littlelift.games/de/)** ist ein kleines Studio für Casual Games: kurze, freundliche Spiele für die Bahn oder die Kaffeepause. Zehn stehen im [Spieleladen auf littlelift.games](https://littlelift.games/de/games/), acht davon gibt es inzwischen auch im [Google Play Store](https://play.google.com/store/apps/developer?id=Little+Lift+Games). Am Apple App Store arbeite ich gerade.

Das Studio bin ich allein. Den Rest erledigt ein Fließband aus KI-Agenten.

![Links die Studio-Seite littlelift.games, rechts der Spieleladen am Handy](./1-studio.png)

## Das Spiel ist der kleinste Teil

Ein fertiges Spiel ist noch kein veröffentlichtes. Dazwischen liegt eine lange Liste: Android-App bauen, Store-Eintrag schreiben, Bilder in jedem Format, Übersetzungen, Datenschutzerklärung, Werbung einbinden, hochladen, auf Googles Prüfung warten, die Website nachziehen. Für ein Spiel ist das ein Nachmittag. Für zehn ist es ein Job, und mit dem App Store kommt alles noch einmal dazu.

Genau das ist ein Studio: nicht das Spiel, sondern alles drumherum. Und fast alles davon folgt Regeln.

## Zwei Stationen am Band

**Karakuri baut.** Ich beschreibe ein Spiel, Claude baut es gegen ein gemeinsames Kit und prüft es nach jeder Änderung im echten Browser. Live geht nur, was grün ist.

**Die Werft bringt es unter die Leute.** Sie übernimmt jedes grüne Spiel aus Karakuri und macht daraus eine Android-App. Sie schreibt den Store-Eintrag in 20 Sprachen, baut die Store-Bilder und richtet die Werbung ein, bis zur Veröffentlichung bei Google Play. Neue Versionen kommen ohne Store-Release in die installierten Apps. Nebenbei pflegt sie littlelift.games: Jedes Spiel, das ich freigebe, steht dort mit Texten und Bildern aus Karakuri.

![Links Karakuri mit grünem Check und Status, rechts die Flotte in der Werft mit dem Google-Play-Stand jedes Spiels](./2-fliessband.png)

## Kostenlos im Browser, Werbung nur im Store

Im Browser und als installierte Web-App (PWA) sind alle Spiele kostenlos und ohne Werbung. Das bleibt so, auch für jedes neue Spiel. Viele davon gibt es inzwischen aber auch im Google Play Store. Dort läuft ab und zu eine Werbepause, und wer sie nicht will, kauft sie einmalig für 1,99 € weg. Am Apple App Store arbeite ich gerade, dort soll es genauso laufen.

Im Play Store sind bisher: [Morserunner 2](https://play.google.com/store/apps/details?id=dev.wust.morserunner2&hl=de&referrer=utm_source%3Dblog%26utm_medium%3Darticle%26utm_campaign%3Dlittle-lift-games), [Shuttle Jam](https://play.google.com/store/apps/details?id=dev.wust.shuttlejam&hl=de&referrer=utm_source%3Dblog%26utm_medium%3Darticle%26utm_campaign%3Dlittle-lift-games), [One More Slice](https://play.google.com/store/apps/details?id=dev.wust.onemoreslice&hl=de&referrer=utm_source%3Dblog%26utm_medium%3Darticle%26utm_campaign%3Dlittle-lift-games), [Thermikdoku](https://play.google.com/store/apps/details?id=dev.wust.thermikdoku&hl=de&referrer=utm_source%3Dblog%26utm_medium%3Darticle%26utm_campaign%3Dlittle-lift-games), [Thermix](https://play.google.com/store/apps/details?id=dev.wust.thermix&hl=de&referrer=utm_source%3Dblog%26utm_medium%3Darticle%26utm_campaign%3Dlittle-lift-games), [Animal Escape](https://play.google.com/store/apps/details?id=dev.wust.animalescape&hl=de&referrer=utm_source%3Dblog%26utm_medium%3Darticle%26utm_campaign%3Dlittle-lift-games), [Fluffball](https://play.google.com/store/apps/details?id=dev.wust.fluffball&hl=de&referrer=utm_source%3Dblog%26utm_medium%3Darticle%26utm_campaign%3Dlittle-lift-games), [Purravity](https://play.google.com/store/apps/details?id=dev.wust.purravity&hl=de&referrer=utm_source%3Dblog%26utm_medium%3Darticle%26utm_campaign%3Dlittle-lift-games).

Warum? Weil ich wissen will, wie weit ein Ein-Personen-Studio kommt. Dazu gehören die Stores mit allem, was sie verlangen. Wo die Werbung hindarf, steht als Regel, die der Agent selbst umsetzt: nie beim Start, nie mitten im Spiel.

![Dasselbe Spiel zweimal: im Browser kostenlos und ohne Werbung, im Play Store mit Werbung, die man für 1,99 € wegkauft](./3-zwei-wege.png)

## Was ich daraus mitnehme

Früher brauchte ein Studio Leute für Store, Übersetzung, Grafik und Release. Heute sind das Stationen an einem Band, und jede lässt sich beschreiben und prüfen. Was nicht ans Band geht: die Entscheidung, ob ein Spiel gut genug ist. Jedes spiele ich selbst ausgiebig, bevor es raus darf. **Ein Studio ist heute keine Frage der Leute mehr, sondern der Pipeline.** Der Geschmack bleibt Handarbeit.

---

Spielen könnt ihr unter **[littlelift.games](https://littlelift.games/)**. Im Browser kostenlos und ohne Werbung, und das bleibt so.

**Welchen Teil eurer Arbeit würdet ihr als Erstes ans Fließband geben und welchen nie?**

*Screenshots: echte Oberflächen von littlelift.games, Karakuri, der Werft und Google Play.*
