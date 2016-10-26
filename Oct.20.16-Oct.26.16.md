Add code for spinnylifter and UI code for the Rings
##Spinny Lifter
The spinny lifter is a mechanism that has multiple arms that rotate in order to get the marble to the top of the machine.   

Code Hardware:
```c++
#include "states.h"
#include <FlexyStepper.h>

namespace SPINNYLIFTER {

// NOTE: all of {setup, enter, loop, exit} are optional
const byte BALL_LIFTER = 9;
const byte SPINNY_HOME_PS = 24;
const byte SPINNY_EXIT_PS = 25;
const byte SPINNY_LIFTER_PS = 23;
const byte PASSIVE_EXIT_PS = 26; //blue and yellow 

//includes ball lifter

FlexyStepper spinnyStepper;
int spinnyPort = 1;

const int microstepping = 8;
const float transmission = 3.2;
/*void startMovement():
  digitalWrite(   )*/


void setup() {
  // do setup!
  // things like pinMode, configure steppers, etc.
  pinMode(SPINNY_HOME_PS, INPUT_PULLUP);
  pinMode(SPINNY_EXIT_PS, INPUT_PULLUP);
  pinMode(SPINNY_LIFTER_PS, INPUT_PULLUP);
  pinMode(PASSIVE_EXIT_PS, INPUT_PULLUP);
  pinMode(BALL_LIFTER, OUTPUT);
  
  spinnyStepper.connectToPort(spinnyPort);
  spinnyStepper.enableStepper();
  spinnyStepper.setStepsPerRevolution(200 * microstepping * transmission);
  spinnyStepper.setSpeedInRevolutionsPerSecond(1);
  spinnyStepper.setAccelerationInRevolutionsPerSecondPerSecond(0.1);
  spinnyStepper.moveToHomeInRevolutions(-1, 1, 1, SPINNY_HOME_PS);


}

void enter() {
  // called when state is entered
  // turn on steppers, maybe home steppers, etc.
  digitalWrite(BALL_LIFTER, LOW);
  spinnyStepper.disableStepper();
}

void loop() {
  // called in a loop continuously while in this state
  // monitor sensors, etc.
  /*
  if (digitalRead(SPINNY_LIFTER_PS) == LOW)
  {
    spinnyStepper.setTargetPositionRelativeInRevolutions(100.0);
    while (digitalRead(SPINNY_EXIT_PS) == HIGH) {
      spinnyStepper.processMovement();
    }
    spinnyStepper.setTargetPositionToStop();
    while (!spinnyStepper.processMovement());
  }
  */
}


void exit() {
  // called when state is exited
  // disable steppers, let gate up, etc.
  spinnyStepper.disableStepper();
}

// now you have to implement the various events

void events::startMovement() {
  digitalWrite(BALL_LIFTER, LOW);
  digitalWrite(BALL_LIFTER, HIGH);
  delay(5000);
  digitalWrite(BALL_LIFTER, LOW);
   //if (digitalRead(SPINNY_LIFTER_PS) == LOW) {
  spinnyStepper.enableStepper();
  //spinnyStepper.setStepsPerRevolution(200 * microstepping * transmission);
   spinnyStepper.moveRelativeInRevolutions(-7);
  //spinnyStepper.moveToPositionInRevolutions(-7);
  spinnyStepper.disableStepper();  
  //}
}

}
```
##Rings UI
There are two rings to this part of the game, one red and one blue. The red ring rotates and the blue ring has a light sculpture and moves up and down. When the two rings are close together and are parallel the LEDs light up. The farther apart they are the dimmer the lights get. When the two rings are perpendicular the LEDs turn off.

Code UI:
```c++
"use strict";

function WPTScene()
{
  Scene.call(this);
  
  this.infoButton = new InfoButton(this.infoButtonAction.bind(this));
  this.nextButton = new NextButton(this.nextButtonAction.bind(this));    
  this.homeButton = new HomeButton(this.homeButtonAction.bind(this));
  this.angleLabel = new Label(wheelX + wheelSize - 560, windowHeight * 0.85, "0 degrees", attrs);
  
  
  this.sliderLabel = new Label(
                       windowWidth*0.74, // x position
                       windowHeight*0.7, // y position
                       "140 mm                     0 mm", // text
                       {size: windowWidth*0.03, leading: windowHeight*0.09}); // text attributes
  this.addActor(this.sliderLabel); // adds text to scene


  this.label = new Label(labelXPos, windowHeight/9, "Wireless Power Transmission", attrs);
  this.slider = new Slider(windowWidth * 0.53, windowHeight * 0.45, sliderLength, 0, 100, 50,this.sliderAction.bind(this));
  this.slider.sliderImage(copperHoop);
  this.border = new BackgroundBorder();
  this.border.z = -1;
  this.wheelBackground = new ImageLabel(width * 0.1, height * 0.23, wheelSize, wheelSize, lightometer);
  this.wheelWindow = new ImageWheel(width * 0.1, height * 0.23, wheelSize, wheelSize, this.wheelAction.bind(this), 100, 1, 265, 95);
  this.wheelWindow.ImageWheelImage(wheelWindow);
  
  this.addActor(this.border);
  this.addActor(this.wheelWindow);
  this.addActor(this.wheelBackground);
  this.addActor(this.homeButton);
  this.addActor(this.infoButton);
  this.addActor(this.nextButton);
  this.addActor(this.angleLabel);
  this.addActor(this.slider);
  this.addActor(this.label);
  console.log("created WPTScene");
}

_inherits(WPTScene, Scene);

WPTScene.prototype.homeButtonAction = function(){
   stage.transitionTo('openingScene');
   console.log("home button clicked");
 }
 
 //info about the game is displayed
WPTScene.prototype.infoButtonAction = function(){
   console.log("info button clicked");
  this.infoButton.disable();
  var infoText ="The objective of this game is to move the \n \n \n ring on the blue platform back and forth, \n \n \n and rotate the ring on the red platform, \n \n \n watching what happens to the lights.";
  this.infoPopup = new InfoButtonAction(infoText, this.infoAction.bind(this));
  this.infoPopup.z = 10;
  this.infoButtonSym = this.addActor(this.infoPopup);
 }

 //Tells the info button to disappear when the info scene is pressed
  WPTScene.prototype.infoAction = function() {
    this.removeActor(this.infoButtonSym);
    this.infoButtonSym = null;
    console.log("info button disappear");
    this.infoButton.enable();
 }
 
 WPTScene.prototype.nextButtonAction = function(){
  stage.transitionTo('openingScene');
  console.log("next button clicked")
 }

WPTScene.prototype.wheelAction = function(angle){
  var newAngle = angle;

   if (newAngle <= 455 && newAngle >= 265)
   {
     newAngle = (newAngle-360)*.9474;
   }
  console.log("The angle is " + newAngle);
  this.angleLabel.text =  Math.round(newAngle) + " degrees";
  this.angleLabel.draw();
}

WPTScene.prototype.sliderAction = function(){
  console.log("slider clicked")
 }
```