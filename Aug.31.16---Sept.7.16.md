##Motion Machine

Video: [Motion Machine](https://m.youtube.com/watch?feature=youtu.be&v=_9xyMmOuDtU)

Code: 
```c++
include "SpeedyStepper.h"
include "RCServo.h"

SpeedyStepper cartStepper; // cart
RCServo gateServo; //Gate
int motorPin = 3; //Pin at which the steps are connected to board
int gateServoPin = 28; //Pin at which the gate is connected to board
int homeLimitSwitchPin = 29; //Pin at which limit switch is connected to board
int homeSensor = 27;
int maxDistance = 305;
int speedInMillimeters = 20;
int accelerationInMillimeters = 10;

void setup() {
  // put setup code here, to run once:
  pinMode (homeSensor, INPUT_PULLUP);
  cartStepper.connectToPort(1);
  cartStepper.enableStepper();
  cartStepper.setStepsPerMillimeter(25); //25 steps per millimeter
  cartStepper.setSpeedInMillimetersPerSecond(speedInMillimeters); //20 millimeters per second
  cartStepper.setAccelerationInMillimetersPerSecondPerSecond(accelerationInMillimeters);
  gateServo.connectToPin(gateServoPin, 600, 2200, -1);
  cartStepper.moveToHomeInMillimeters(-1, speedInMillimeters, maxDistance, homeLimitSwitchPin);
}

void loop() {
  // put main code here, to run repeatedly:
  
  if (digitalRead (homeSensor) == HIGH) {
    moveSteps();
    openGate();
    delay (2500);
    closeGate();
  } //if ball is not sensed at home sensor then move steps, open gate, then close gate
  
  if (digitalRead (homeSensor) == LOW) {
    moveRailDown();
    moveRailUp();
    moveSteps();
    moveRailDown();
    openGate();
    delay (2500);
    closeGate();
  } //if ball is sensed at home sensor move rail down, then up, move steps, move rail down, open gate, and close gate
}

void closeGate() {
  gateServo.setMoveToServoPosition(-1, 40);
}

void openGate() {
  gateServo.setMoveToServoPosition(1, 40);
}
void moveSteps() {
  pinMode (motorPin, OUTPUT);
  digitalWrite (motorPin, HIGH);
  delay (8000);
  digitalWrite (motorPin, LOW);
}
void moveRailUp() {
   cartStepper.moveToPositionInMillimeters(229);
}

void moveRailDown() {
cartStepper.moveToPositionInMillimeters(0);
}
```

