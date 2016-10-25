##Motion Machine UI 

Video:[Motion Machine UI](https://www.youtube.com/watch?v=LUwFNVjCKCY&feature=youtu.be)

Code:
```c++
"use strict"; //This causes it to be executed in "strict" mode which prevents some unsafe syntax

function ControlPanelMotionMachine() {
	
  /////////////////////////////// BASIC SETUP ///////////////////////////////
	
  Scene.call(this); //Necessary for all custom scenes calls the default Scene constructor
  
  attrs = {size:25, leading:25}; //Redefining the size of text for smaller text fields
  
  //Setting maximum variables
  this.maxDistance = 200;
  
  //Creating the colorful "Mondrian" border and adding it to the scene
  this.bgBorder = new BackgroundBorder();
  this.addActor(this.bgBorder);
  
  //Creating and adding the HomeButton and giving it the homeAction defined in sketch.js
  this.homeButton = new HomeButton(homeAction);
  this.addActor(this.homeButton);
  
  //Creating and adding the title text
  this.title = new Label(windowWidth/2, windowHeight*0.16, "Control Panel", {size:70, leading:50});
  this.addActor(this.title);
  
  /////////////////////////////// BUTTONS /////////////////////////////////
  
  // Create custom buttons to add to scene using "Textbutton" constructor
  // function TextButton(x pos, y pos, width, height, bgColor, text, textattrs, action, shape, nudge) {
  
  this.moveRailUp = new TextButton(
                                    windowWidth*0.2 - 100, // x position
									windowHeight*0.3 - 50, // y position
									200, // width of button
									100, // height of button
									"purple", // color of button
									"Move Cart Up", // text on button
									attrs, // text attributes
									this.moveRailUpAction.bind(this), // action to call
									'rect'); // shape
  this.addActor(this.moveRailUp); // Adds button "actor" to the scene
  
  this.moveRailDown = new TextButton(
                                    windowWidth*0.2 - 100, // x position
									windowHeight*0.5 - 50, // y position
									200, // width of button
									100, // height of button
									"white", // color of button
									"Move Cart Down", // text on button
									attrs, // text attributes
									this.moveRailDownAction.bind(this), // action to call
									'rect'); // shape
  this.addActor(this.moveRailDown); // Adds button "actor" to the scene
  
  this.moveSteps = new TextButton(
                                    windowWidth*0.5 - 100, // x position
									windowHeight*0.3 - 50, // y position
									200, // width of button
									100, // height of button
									"white", // color of button
									"Turn On Stairs", // text on button
									attrs, // text attributes
									this.moveStepsAction.bind(this), // action to call
									'rect'); // shape
  this.addActor(this.moveSteps); // Adds button "actor" to the scene
 
 this.stepsOff = new TextButton(
                                    windowWidth*0.5 - 100, // x position
									windowHeight*0.5 - 50, // y position
									200, // width of button
									100, // height of button
									"purple", // color of button
									"Turn Off Stairs", // text on button
									attrs, // text attributes
									this.stepsOffAction.bind(this), // action to call
									'rect'); // shape
  this.addActor(this.stepsOff); // Adds button "actor" to the scene
  
  this.openGate = new TextButton(
                                    windowWidth*0.8 - 100, // x position
									windowHeight*0.3 - 50, // y position
									200, // width of button
									100, // height of button
									"purple", // color of button
									"Open Gate", // text on button
									attrs, // text attributes
									this.openGateAction.bind(this), // action to call
									'rect'); // shape
  this.addActor(this.openGate); // Adds button "actor" to the scene
  
  this.closeGate = new TextButton(
                                    windowWidth*0.8 - 100, // x position
									windowHeight*0.5 - 50, // y position
									200, // width of button
									100, // height of button
									"white", // color of button
									"Close Gate", // text on button
									attrs, // text attributes
									this.closeGateAction.bind(this), // action to call
									'rect'); // shape
  this.addActor(this.closeGate); // Adds button "actor" to the scene
  
 
  /*
  
  //////////////////////// SLIDER FIXED IMPLEMENTATION ////////////////////////
  
  // Creates custom slider buttons
  // function Slider(x pos, y pos, width, min value of slider, max value of slider, default value where the button starts, action) {
  var fixedSliderSize = windowWidth*0.5; 
  this.fixedPositionSlider =  new Slider(
                           windowWidth*0.15, // x position
                           windowHeight*0.73, // y position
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
                       windowWidth*0.4, // x position
                       windowHeight*0.63, // y position
                       "Position\n\n\n0mm                                         200mm", // text
                       {size: windowWidth*0.03, leading: windowHeight*0.09}); // text attributes
  this.addActor(this.fixedSlideLabel); // adds text to scene
 
   ////////////////////// SLIDER DYNAMIC IMPLEMENTATION /////////////////////////////
  
  var dynamicSliderSize = windowWidth*0.5; // real values 0-->115 || scale values 0-->200 115/200 = 0.575
  this.dynamicPositionSlider =  new Slider(
                             windowWidth*0.15,
                             windowHeight*0.63, 
                             dynamicSliderSize,
                             0, 
                             114, 
                             0, 
                             this.dynamicChangePosition.bind(this)); 
  this.dynamicPositionSlider.sliderImage(logo);
  this.addActor(this.dynamicPositionSlider);
	

 ///////////////////////// LOADING SCENE IMPLEMENTATION ///////////////////////////////
 
  //Setting the event handler in manager for the finishedAction event on the tablet
  //All tablet events must be set up like this to link the Arduino call to the actual function
  manager.setEventHandler(PERPETUALBALLEVENTTT.tablet.events.finishedAction, this.finishedAction.bind(this));
  
  ////////////////////////////////// TIMEOUT SCENE /////////////////////////////////////
  
  // Time out scene for when no actions are done on a scene for a period of time
  this.timeoutScene = "MenuScene"; // Transistions back to home scene if times out
  this.timeoutObject = function() { return RESET(); }; // Resets positions of actuators before moving to home scene
  // this.timeoutTime = defaultTimeoutTime; change time in miliseconds
  // this.timeoutObject = null; function to call (reset function) when transistioning
  // this.timeoutObject = function() { return stairsOnAction(); }; b/c you dont want to call function - use anon funct
  console.log("Created ControlPanelMotionMachine");
  
  */
	
}

_inherits(ControlPanelMotionMachine, Scene); // NECESSARY, DO NOT FORGET - PUT AT END OF CONSTRUCTOR

///////////////////////////////// BUTTON SUB FUNCTIONS //////////////////////////////////


// Moves The Cart Up
ControlPanelMotionMachine.prototype.moveRailUpAction = function() {
	console.log("moveRailUpButtonPress");
  MOTIONMACHINE.master.events.moveRailUp(); //change the p
}

// Move The Cart Down
ControlPanelMotionMachine.prototype.moveRailDownAction = function() {
	console.log("moveRailDownButtonPress");
  MOTIONMACHINE.master.events.moveRailDown();
}

// Turn On Stairs
ControlPanelMotionMachine.prototype.moveStepsAction = function() {
	console.log("moveStepsButtonPress");
  MOTIONMACHINE.master.events.moveSteps();
}

// Turn Off Stairs
ControlPanelMotionMachine.prototype.stepsOffAction = function() {
	console.log("stepsOffButtonPress");
  MOTIONMACHINE.master.events.stepsOff();
}

// Open The Gate
ControlPanelMotionMachine.prototype.openGateAction = function() {
	console.log("openGateButtonPress");
  MOTIONMACHINE.master.events.openGate();
}

// Close The Gate
ControlPanelMotionMachine.prototype.closeGateAction = function() {
	console.log("closeGateButtonPress");
  MOTIONMACHINE.master.events.closeGate(); 
}




// Changes the value "dynamicPosition" on the arduino side in reaction to the slider changing
/*ControlPanelMotionMachine.prototype.dynamicChangePosition = function(dynamicSlidePosition) {
  console.log("Curret value of Dslider is " + dynamicSlidePosition);
  manager.change(PERPETUALBALLEVENTTT.master.values.dynamicPosition, dynamicSlidePosition);
  console.log("Curret value of the variable is " + PERPETUALBALLEVENTTT.master.values.dynamicPosition);
  
}
*/


//This happens when the tablet event finishedAction() is called by the Arduino
//It simply resumes the scene
ControlPanelMotionMachine.prototype.finishedAction = function() {
  stage.resume();
}
```
##Pneumatic Arm UI 

Video:[Pnuematic Arm UI](https://www.youtube.com/watch?v=wJ5bY_xxzTw&feature=youtu.be)

Code:
```c++
"use strict"; //This causes it to be executed in "strict" mode which prevents some unsafe syntax

function ControlPanel() {
	
  /////////////////////////////// BASIC SETUP ///////////////////////////////
	
  Scene.call(this); //Necessary for all custom scenes calls the default Scene constructor
  
  attrs = {size:25, leading:25}; //Redefining the size of text for smaller text fields
  
  //Setting maximum variables
  this.maxDistance = 200;
  
  //Creating the colorful "Mondrian" border and adding it to the scene
  this.bgBorder = new BackgroundBorder();
  this.addActor(this.bgBorder);
  
  //Creating and adding the HomeButton and giving it the homeAction defined in sketch.js
  this.homeButton = new HomeButton(homeAction);
  this.addActor(this.homeButton);
  
  //Creating and adding the title text
  this.title = new Label(windowWidth/2, windowHeight*0.16, "Control Panel", {size:70, leading:50});
  this.addActor(this.title);
  
  /////////////////////////////// BUTTONS /////////////////////////////////
  
  // Create custom buttons to add to scene using "Textbutton" constructor
  // function TextButton(x pos, y pos, width, height, bgColor, text, textattrs, action, shape, nudge) {
  
  this.raiseArm = new TextButton(
                                    windowWidth*0.2 - 100, // x position
									windowHeight*0.3 - 50, // y position
									200, // width of button
									100, // height of button
									"pink", // color of button
									"Raise Arm", // text on button
									attrs, // text attributes
									this.raiseArmAction.bind(this), // action to call
									'rect'); // shape
  this.addActor(this.raiseArm); // Adds button "actor" to the scene
  
  this.lowerArm = new TextButton(
                                    windowWidth*0.2 - 100, // x position
									windowHeight*0.5 - 50, // y position
									200, // width of button
									100, // height of button
									"teal", // color of button
									"Lower Arm", // text on button
									attrs, // text attributes
									this.lowerArmAction.bind(this), // action to call
									'rect'); // shape
  this.addActor(this.lowerArm); // Adds button "actor" to the scene
  
  this.moveToHighTower = new TextButton(
                                    windowWidth*0.5 - 100, // x position
									windowHeight*0.3 - 50, // y position
									200, // width of button
									100, // height of button
									"teal", // color of button
									"Move to High Tower", // text on button
									attrs, // text attributes
									this.moveToHighTowerAction.bind(this), // action to call
									'rect'); // shape
  this.addActor(this.moveToHighTower); // Adds button "actor" to the scene
  
  this.moveToLowTower = new TextButton(
                                    windowWidth*0.5 - 100, // x position
									windowHeight*0.5 - 50, // y position
									200, // width of button
									100, // height of button
									"pink", // color of button
									"Move to Low Tower", // text on button
									attrs, // text attributes
									this.moveToLowTowerAction.bind(this), // action to call
									'rect'); // shape
  this.addActor(this.moveToLowTower); // Adds button "actor" to the scene
  
  this.turnOnElectromagnet = new TextButton(
                                    windowWidth*0.8 - 100, // x position
									windowHeight*0.3 - 50, // y position
									200, // width of button
									100, // height of button
									"pink", // color of button
									"Electromagnet On", // text on button
									attrs, // text attributes
									this.turnOnElectromagnetAction.bind(this), // action to call
									'rect'); // shape
  this.addActor(this.turnOnElectromagnet); // Adds button "actor" to the scene
  
  this.turnOffElectromagnet = new TextButton(
                                    windowWidth*0.8 - 100, // x position
									windowHeight*0.5 - 50, // y position
									200, // width of button
									100, // height of button
									"teal", // color of button
									"Electromagnet Off", // text on button
									attrs, // text attributes
									this.turnOffElectromagnetAction.bind(this), // action to call
									'rect'); // shape
  this.addActor(this.turnOffElectromagnet); // Adds button "actor" to the scene
  
  this.moveToHome = new TextButton(
                                    windowWidth*0.5 - 100, // x position
									windowHeight*0.7 - 50, // y position
									200, // width of button
									100, // height of button
									"white", // color of button
									"Home", // text on button
									attrs, // text attributes
									this.moveToHomeAction.bind(this), // action to call
									'rect'); // shape
  this.addActor(this.moveToHome);
  
}

_inherits(ControlPanel, Scene); // NECESSARY, DO NOT FORGET - PUT AT END OF CONSTRUCTOR

///////////////////////////////// BUTTON SUB FUNCTIONS //////////////////////////////////


// Raises arm
ControlPanel.prototype.raiseArmAction = function() {
  PNEUMATICARM.master.events.raiseArm(); //change the p
}

// Lowers arm
ControlPanel.prototype.lowerArmAction = function() {
  PNEUMATICARM.master.events.lowerArm();
}

// Moves arm to high tower
ControlPanel.prototype.moveToHighTowerAction = function() {
  PNEUMATICARM.master.events.moveToHighTower();
}

// Moves arm to low tower
ControlPanel.prototype.moveToLowTowerAction = function() {
  PNEUMATICARM.master.events.moveToLowTower();
}

// Turns on the electromagnet
ControlPanel.prototype.turnOnElectromagnetAction = function() {
  PNEUMATICARM.master.events.turnOnElectromagnet(); 
}

// Turns off the electromagnet
ControlPanel.prototype.turnOffElectromagnetAction = function() {
  PNEUMATICARM.master.events.turnOffElectromagnet();
}
ControlPanel.prototype.moveToHomeAction = function() {
  PNEUMATICARM.master.events.moveToHome();
}




// Changes the value "dynamicPosition" on the arduino side in reaction to the slider changing
/* ControlPanel.prototype.dynamicChangePosition = function(dynamicSlidePosition) {
  console.log("Curret value of Dslider is " + dynamicSlidePosition);
  manager.change(PERPETUALBALLEVENTTT.master.values.dynamicPosition, dynamicSlidePosition);
  console.log("Curret value of the variable is " + PERPETUALBALLEVENTTT.master.values.dynamicPosition);
  
}

*/

//This happens when the tablet event finishedAction() is called by the Arduino
//It simply resumes the scene
ControlPanel.prototype.finishedAction = function() {
  stage.resume();
}
```