Projet 2 - Wire maze, partie 1

J’ai voulu faire un jeu qui utilisait les senseurs de toucher, les lumières et le son du CircuitPlayground Express. Je me suis donc inspirée du jeu Opération et les jeux qui existent déjà de wire maze. En utilisant un fil en métal conducteur connecté au CircuitPlayground, le code détecte quand ce fil a été touché, change la variable et produit une animation et son. Quand le fil est touché 3 fois, le partie est perdue et le code recommence.

Je n'ai pas d'image ou de vidéo de mon projet car je n'ai pas pensé à en prendre avant de le jeter.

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
