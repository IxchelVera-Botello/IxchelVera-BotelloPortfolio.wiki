##Pneumatic Arm
The Pneumatic arm is a small machine, somewhat like a crane, that rotates to pick up a metal ball with an electromagnet from either a high or low tower and delivers it to the opposite tower.

Video: [Pneumatic Arm ](https://www.youtube.com/watch?v=cfV6Y5jehSs&edit=vd&app=desktop)

Code:
```c++
include "SpeedyStepper.h"
include "RCServo.h"
include "states.h"

namespace PNEUMATICARM {
SpeedyStepper armStepper;
RCServo electromagnetServo;

const int microstepping = 8;
const int transmission = 2; // output of arm has 2:1 transmission ratio
const float speedInRps = 0.25; // uses const float becuase it's a decimal
const float speedInRpss = 0.25;
const float highTowerAngle = 86/360.0; // the angle of the high tower in relation to the home position
const float lowTowerAngle = 146/360.0; // the angle of the low tower in relation to the home position
const int armMotionDelay = 1500;
const int electromagnetDelay = 2000;

const byte SHORT_SENSOR_PIN = 27;
const byte TALL_SENSOR_PIN = 26;
const byte HOME_SENSOR_PIN = 29;
const byte ELECTROMAGNET_PIN = 28;
const byte armPiston = 3;
const byte connectPortPin = 2;
bool moving = false; // bool is used for true or false statments

void setup() {
  // put your setup code here, to run once:
  pinMode(armPiston, OUTPUT);
  armStepper.connectToPort(connectPortPin);
  armStepper.setStepsPerRevolution(200 * microstepping * transmission);
  armStepper.setSpeedInRevolutionsPerSecond(speedInRps);
  armStepper.setAccelerationInRevolutionsPerSecondPerSecond(speedInRpss);
  armStepper.disableStepper();
  electromagnetServo.connectToPin(ELECTROMAGNET_PIN, 1000, 2000, 0.0);
  pinMode(SHORT_SENSOR_PIN, INPUT_PULLUP);  //allows the short sensor pin to work 
  pinMode(TALL_SENSOR_PIN, INPUT_PULLUP);  
  pinMode(HOME_SENSOR_PIN, INPUT_PULLUP);
  pinMode(HOME_SENSOR_PIN, INPUT_PULLUP);
  // set our limit switches/proximity sensor pinModes
  
  


}

void loop() {
  // put your main code here, to run repeatedly:
if(digitalRead(TALL_SENSOR_PIN) == false && moving == false) // i
  {
    //moveBallFromHighToLow();
  }
  if(digitalRead(SHORT_SENSOR_PIN) == false && moving == false)
  {
    //moveBallFromLowToHigh();
  }
}

void events::moveToHome() {
  // if the arm is down by default, lift it before moving
  armStepper.enableStepper();
  armStepper.moveToHomeInRevolutions(-1, speedInRps, 1, HOME_SENSOR_PIN); //position where the arm always starts

}

void moveArmInRevolutions(float revolutions) //not a solid number, float revolutions could be highTowerAngle, lowTowerAngle
{
  armStepper.enableStepper();
  armStepper.moveToPositionInRevolutions(revolutions);
}

void events::raiseArm() {
  digitalWrite(armPiston, LOW);
}

void events::lowerArm() {
  digitalWrite(armPiston, HIGH);
}

void events::turnOnElectromagnet() {
  electromagnetServo.setServoPosition(-1);
  
}

void events::turnOffElectromagnet() {
  electromagnetServo.setServoPosition(0);
}

void events::moveBallFromLowToHighTower() {
  armStepper.enableStepper();
  events::moveToHome(); 
  moveArmInRevolutions(lowTowerAngle);
  delay(armMotionDelay);
  events::lowerArm();
  events::turnOnElectromagnet();
  delay(electromagnetDelay);
  events::raiseArm();
  delay(armMotionDelay);
  moveArmInRevolutions(highTowerAngle);
  events::lowerArm();
  delay(armMotionDelay);
  turnOffElectromagnet();
  events::raiseArm();
  moveArmInRevolutions(0);
  delay(armMotionDelay);
  armStepper.disableStepper();
  
}

void events::moveBallFromHighToLowTower() {
  armStepper.enableStepper();
  events::moveToHome();
  events::raiseArm();
  moveArmInRevolutions(highTowerAngle);
  events::lowerArm();
  turnOnElectromagnet();
  delay(electromagnetDelay);
  events::raiseArm();
  delay(armMotionDelay);
  moveArmInRevolutions(lowTowerAngle);
  events::lowerArm();
  delay(armMotionDelay);
  events::turnOffElectromagnet();
  events::raiseArm();
  delay(armMotionDelay);
  moveArmInRevolutions(0);
  delay(armMotionDelay);
  armStepper.disableStepper();
}



void exampleOfMovementWhileDoingOtherThings() {
  armStepper.setupMoveInRevolutions(0.5);
  while(!armStepper.motionComplete()) {
    armStepper.processMovement();
    digitalWrite(armPiston, HIGH);
  }
}
}
```

