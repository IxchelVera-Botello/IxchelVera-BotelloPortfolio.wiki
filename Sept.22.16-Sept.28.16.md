##Pneumatic Arm Dial
The dial is part of the pneumatic arm. When you move the tick of the dial the pneumatic arm moves along with it.            
Code:
```c++
var wheelSize = 275;
this.dial = new Speedometer(windowWidth*0.2 - wheelSize/2, windowHeight*.77 - wheelSize/2, wheelSize, wheelSize, this.armDialAction.bind(this), 0, 1, 135, 45);
    //function Speedometer(x, y, width, height, onChange, deadZoneSize, scaler, minAngle, maxAngle)
this.addActor(this.dial);
this.speedLabel = new Label(windowWidth*0.3, windowHeight/2 + 150, "Revolutions:\n" + this.dial.posVal + "RPS", attrs);
 //this.addActor(this.speed);
this.addActor(this.speedLabel);


ControlPanelPneumaticArm.prototype.armDialAction = function(armDialPosition) {
	console.log("Curret value of Fslider is " + armDialPosition);
	manager.change(PNEUMATICARM.master.values.stepperPosition, armDialPosition);
	
}



void loop() {
	
	// Input from UI dial goes from 135 to 405
	// therfore we did ...
 if(stepperPosition.changed){
  dialValue = stepperPosition.value; 
  dialValue = (dialValue-135.0)/270.0;
  armStepper.setTargetPositionInRevolutions(dialValue);
  stepperPosition.changed = false;
 }
  armStepper.processMovement();
	
}
```