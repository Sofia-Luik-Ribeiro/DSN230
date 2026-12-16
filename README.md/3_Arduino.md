Projet 2 - Wire maze, partie 2

J'ai voulu continuer avec le même projet de wire maze avec Arduino, donc j'ai refait le code dans le langage d'Arduino.

Code:

#include <Adafruit_CircuitPlayground.h>


int touch_the_wire = 3;


void showLifeColor(){
  
  if (touch_the_wire == 3) {
    //set all pixels to white
    for (int i = 0; i < 10; i++) {
      CircuitPlayground.setPixelColor(i, 255, 255, 255);
    }
  }

  else if (touch_the_wire == 2) {
    //set all pixels to yellow
    for (int i = 0; i < 10; i++) {
      CircuitPlayground.setPixelColor(i, 255, 125, 0);
    }
  }

  else if (touch_the_wire == 1) {
    // set all pixels to orange
    for (int i = 0; i < 10; i++) {
      CircuitPlayground.setPixelColor(i, 255, 25, 0);
    }
  }

}


void flashAnimation() {
  //Flash animation
  for (int cycle = 0; cycle < 2; cycle++) {

    //1. Set all pixels to RED
    for (int i = 0; i < 10; i++){
      CircuitPlayground.setPixelColor(i, 255, 0, 0);  //red
    }
    delay(500); //Hold for 100 milliseconds

    //2. Set all pixels to ORANGE
    for (int i = 0; i < 10; i++) {
      CircuitPlayground.setPixelColor(i, 255, 128, 0);  //orange
    }
    delay(500); //Hold for 100 milliseconds
  // animation au lieu de couleur rose ***
  }

}


void setup() {
  CircuitPlayground.begin();
  CircuitPlayground.setBrightness(255);

  // show 3 lives at startup
  showLifeColor();
}


void loop() {

  // Touch pad A1
  if (CircuitPlayground.readCap(6) > 500){
    touch_the_wire --;

    if (touch_the_wire <= 0) {
      touch_the_wire = 0;
    }

    if (touch_the_wire > 0){
      CircuitPlayground.playTone(440, 200);
      CircuitPlayground.playTone(392, 200);
      CircuitPlayground.playTone(330, 400);

      flashAnimation();

      showLifeColor();
    }

    delay(2000); //maybe????
  }

  if (touch_the_wire == 0){
    CircuitPlayground.playTone(523, 150);
    CircuitPlayground.playTone(392, 150);
    CircuitPlayground.playTone(262, 300);

    for (int i = 0; i < 10; i++) {
      CircuitPlayground.setPixelColor(i, 255, 0, 0);
    }

    delay(2000);

    // Reset to 3 lives
    touch_the_wire = 3;

    showLifeColor();
    
  }
}
