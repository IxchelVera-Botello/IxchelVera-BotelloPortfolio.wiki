##Motion Machine Slider
The slider is part of the motion machine. When you move the slider the cart moves along with it.               
Code:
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