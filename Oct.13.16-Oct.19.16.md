##Rings
There are two rings to this part of the game, one red and one blue. The red ring rotates and the blue ring has a light sculpture and moves up and down. When the two rings are close together and are parallel the LEDs light up. The farther apart they are the dimmer the lights get. When the two rings are perpendicular the LEDs turn off.                      
Code Hardware:
```c++
#include "states.h"
#include <FlexyStepper.h>

namespace RINGS {

// NOTE: all of {setup, enter, loop, exit} are optional
const byte RESET_PIN=49;
const byte RED_HOMING_SENSOR = A6;//lone hoop homing pin. Should Move 90 degrees at most
const byte BLUE_LIMIT_SWITCH = A5;//light sculpture homing pin
const byte POWER_DRIVER = 9;
const byte POWER_RELAY = 58;
FlexyStepper redStepper;
FlexyStepper blueStepper;
const byte LEDS_PIN = 10;

int maxDistance = 140; //can't go full distance or else hits other ring
int speedinMillimeters = 20;
int accelerationInMillimeters = 10;
int bluePort = 5;//Lights

int redPort = 6;//Hoop
const float speedInRps = 0.25;
const float speedInRpss = 0.25;
const int transmission = 4; 
const float offPosition = 0.125; //When the LEDs are off

const int microstepping = 8;

void setup() {

  pinMode(RED_HOMING_SENSOR, INPUT_PULLUP);
  pinMode(BLUE_LIMIT_SWITCH, INPUT_PULLUP); 
  pinMode(POWER_DRIVER, OUTPUT);
  pinMode(POWER_RELAY, OUTPUT);
  pinMode(RESET_PIN, INPUT_PULLUP);
  pinMode(LEDS_PIN, OUTPUT);
  digitalWrite(LEDS_PIN, HIGH);
  
  blueStepper.connectToPort(bluePort);
  blueStepper.setStepsPerMillimeter(25 * microstepping); //check microstepping(25 * microstepping)
  blueStepper.setSpeedInMillimetersPerSecond(speedinMillimeters);
  blueStepper.setAccelerationInMillimetersPerSecondPerSecond(accelerationInMillimeters);
  
events::moveBlueToHome();
  
  redStepper.connectToPort(redPort);
  redStepper.setStepsPerRevolution(200 * microstepping * transmission); //(200 * microstepping * transmission)
  redStepper.setSpeedInRevolutionsPerSecond(speedInRps);
  redStepper.setAccelerationInRevolutionsPerSecondPerSecond(speedInRpss);
  
events::moveRedToHome();
  // do setup!
  // things like pinMode, configure steppers, etc.
}

void enter() {

events::moveBlueToHome();
events::moveRedToHome();
digitalWrite(POWER_DRIVER, HIGH);
digitalWrite(POWER_RELAY, HIGH);
  //called when state is entered
  // turn on steppers, maybe home steppers, etc.
  
}

void loop() {
  
}

void exit() {
  
  redStepper.disableStepper();
  blueStepper.disableStepper();

  digitalWrite(POWER_DRIVER, LOW);
  digitalWrite(POWER_RELAY, LOW);
  // called when state is exited
  // disable steppers
  
}

// now you have to implement the various events

void events::moveBlueToHome () {
  
  blueStepper.enableStepper();
  blueStepper.moveToHomeInMillimeters(1,50,5000,BLUE_LIMIT_SWITCH);
  blueStepper.disableStepper();
 //moves lights towards the right and hits the limit switch  
}

void events::moveRedToHome() {
  
  redStepper.enableStepper();
  redStepper.moveToHomeInRevolutions(-1,1,1,RED_HOMING_SENSOR);
  redStepper.disableStepper();
  //hoop is parallel to the blue hoop  
  
}

void events::moveRedStepper() {
  
redStepper.enableStepper();
redStepper.moveToPositionInRevolutions(offPosition);
redStepper.disableStepper();
//moves hoop 90 degrees from home
}

void events::moveBlueStepper() {
  
blueStepper.enableStepper();
blueStepper.moveToPositionInMillimeters(maxDistance * -1);
blueStepper.disableStepper();
//moves lights towards hoop
}

}
```