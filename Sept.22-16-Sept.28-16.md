##Pneumatic Arm Dial
The dial is part of the pneumatic arm. When you move the tick of the dial the pneumatic arm moves along with it.            
Code: UI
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
```

Code: Hardware
```c++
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
##Motion Machine Slider
The slider is part of the motion machine. When you move the slider the cart moves along with it.               
Code: UI
```c++
//////////////////////// SLIDER FIXED IMPLEMENTATION ////////////////////////
  
  // Creates custom slider buttons
  // function Slider(x pos, y pos, width, min value of slider, max value of slider, default value where the button starts, action) {
  var fixedSliderSize = windowWidth*0.5; 
  this.fixedPositionSlider =  new Slider(
                           windowWidth*0.15, // x position
                           windowHeight*0.7, // y position
                           fixedSliderSize, // size of slider
                           0, // min value of slider
                           114, // max value of slider
                           0, // default value of slider
                            this.fixedChangePosition.bind(this)); // action to call on slider change
  this.fixedPositionSlider.sliderImage(logo); // "sliderImage" sets the image of the knob of the slider object
  this.addActor(this.fixedPositionSlider); // adds slider to scene

  
  // Label adds text to a scene
  // function Label(x pos, y pos, text, textattrs, width, height) 
  this.fixedSlideLabel = new Label(
                       windowWidth*0.38, // x position
                       windowHeight*0.7, // y position
                       "Position\n\n0mm                                         200mm", // text
                       {size: windowWidth*0.03, leading: windowHeight*0.09}); // text attributes
  this.addActor(this.fixedSlideLabel); // adds text to scene



///////////////////////////////// BUTTON SUB FUNCTIONS //////////////////////////////////

ControlPanelMotionMachine.prototype.fixedChangePosition = function() {
	console.log("fixedChangePositionButtonPress.");
}

```
Code: Hardware
```c++
void loop() {
  // put your main code here, to run repeatedly:
  

  if(stepperPosition.changed){
    cartStepper.moveToPositionInMillimeters(stepperPosition.value);
    stepperPosition.changed = false;
  }
  
  armStepper.processMovement();
}
```