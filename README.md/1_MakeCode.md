Projet 1 - Lampe interactive

Moi et Audrey avons créé une lampe en forme de cube avec des touches en aluminium reliées aux touches du CircuitPlayground Express.
Nous nous sommes inspirées des veilleuses pour les enfants qui ont du mal à dormir dans le noir, et nous avons voulu ajouter plusieurs couleurs disponibles.

Image:

<img width="536" height="911" alt="Screen Shot 2026-12-15 at 23 30 07" src="https://github.com/user-attachments/assets/12ebc405-937a-4e65-98cf-8b1609fcb88a" />

Video:

https://github.com/user-attachments/assets/a12f0200-3ae1-4b44-8de0-a1b48d01b132


Code:

input.touchA1.onEvent(ButtonEvent.Click, function () {
    light.setBrightness(255)
    light.showRing(
    `red red red red red red red red red red`
    )
})
input.buttonA.onEvent(ButtonEvent.Click, function () {
    music.playTone(131, music.beat(BeatFraction.Whole))
    music.playTone(147, music.beat(BeatFraction.Whole))
    music.playTone(165, music.beat(BeatFraction.Whole))
    music.playTone(131, music.beat(BeatFraction.Whole))
    music.rest(music.beat(BeatFraction.Whole))
    music.playTone(131, music.beat(BeatFraction.Whole))
    music.playTone(147, music.beat(BeatFraction.Whole))
    music.playTone(165, music.beat(BeatFraction.Whole))
    music.playTone(131, music.beat(BeatFraction.Whole))
})
input.touchA2.onEvent(ButtonEvent.Click, function () {
    light.setBrightness(255)
    light.showRing(
    `orange orange orange orange orange orange orange orange orange orange`
    )
})
input.touchA3.onEvent(ButtonEvent.Click, function () {
    light.setBrightness(255)
    light.showRing(
    `yellow yellow yellow yellow yellow yellow yellow yellow yellow yellow`
    )
})
input.touchA4.onEvent(ButtonEvent.Click, function () {
    light.setBrightness(255)
    light.showRing(
    `green green green green green green green green green green`
    )
})
input.touchA5.onEvent(ButtonEvent.Click, function () {
    light.setBrightness(255)
    light.showRing(
    `blue blue blue blue blue blue blue blue blue blue`
    )
})
input.touchA6.onEvent(ButtonEvent.Click, function () {
    light.setBrightness(255)
    light.showRing(
    `purple purple purple purple purple purple purple purple purple purple`
    )
})
input.buttonB.onEvent(ButtonEvent.Click, function () {
    music.playTone(165, music.beat(BeatFraction.Whole))
    music.playTone(175, music.beat(BeatFraction.Whole))
    music.playTone(196, music.beat(BeatFraction.Whole))
    music.rest(music.beat(BeatFraction.Whole))
    music.playTone(165, music.beat(BeatFraction.Whole))
    music.playTone(175, music.beat(BeatFraction.Whole))
    music.playTone(196, music.beat(BeatFraction.Whole))
})
input.touchA7.onEvent(ButtonEvent.Click, function () {
    light.setBrightness(255)
    light.showRing(
    `pink pink pink pink pink pink pink pink pink pink`
    )
})
input.buttonA.onEvent(ButtonEvent.LongClick, function () {
    music.playTone(440, music.beat(BeatFraction.Whole))
    music.playTone(494, music.beat(BeatFraction.Whole))
    music.playTone(440, music.beat(BeatFraction.Whole))
    music.playTone(392, music.beat(BeatFraction.Whole))
    music.playTone(349, music.beat(BeatFraction.Double))
    music.playTone(262, music.beat(BeatFraction.Whole))
    music.rest(music.beat(BeatFraction.Whole))
    music.playTone(440, music.beat(BeatFraction.Whole))
    music.playTone(494, music.beat(BeatFraction.Whole))
    music.playTone(440, music.beat(BeatFraction.Whole))
    music.playTone(392, music.beat(BeatFraction.Whole))
    music.playTone(349, music.beat(BeatFraction.Double))
    music.playTone(262, music.beat(BeatFraction.Whole))
    music.rest(music.beat(BeatFraction.Whole))
})
input.buttonB.onEvent(ButtonEvent.LongClick, function () {
    music.playTone(262, music.beat(BeatFraction.Whole))
    music.playTone(220, music.beat(BeatFraction.Whole))
    music.playTone(262, music.beat(BeatFraction.Whole))
    music.rest(music.beat(BeatFraction.Whole))
    music.playTone(262, music.beat(BeatFraction.Whole))
    music.playTone(220, music.beat(BeatFraction.Whole))
    music.playTone(262, music.beat(BeatFraction.Whole))
})
