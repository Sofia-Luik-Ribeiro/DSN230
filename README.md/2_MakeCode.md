Projet 2 - Wire maze, partie 1

...

Code:

input.touchA1.onEvent(ButtonEvent.Click, function () {
    Touch_the_wire += -1
    if (Touch_the_wire > 0) {
        music.wawawawaa.play()
        light.showAnimation(light.theaterChaseAnimation, 2000)
    }
    pause(5000)
})
let Touch_the_wire = 0
Touch_the_wire = 3
forever(function () {
    light.setBrightness(255)
    if (Touch_the_wire == 0) {
        music.powerDown.play()
        light.setAll(0xff0000)
        Touch_the_wire += 3
    } else {
        while (Touch_the_wire > 0) {
            if (Touch_the_wire == 2) {
                light.setAll(0xffff00)
            } else if (Touch_the_wire == 1) {
                light.setAll(0xff8000)
            } else {
                light.setAll(0xffffff)
            }
        }
    }
})
