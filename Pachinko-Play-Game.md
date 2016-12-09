```javascript
function PachinkoPlayGameScene() {
  Scene.call(this);

 // this.labelY = windowHeight/1.3;
  this.buttonWidth = windowWidth/6.5;
  this.buttonHeight = this.buttonWidth/2;
  this.background = new BackgroundBorder();
  this.sliderLength = 600;
  this.sliderX = windowWidth/2-this.sliderLength/2;
  this.sliderY = windowHeight/3 -floor(this.sliderLength/15);
  this.dropButtonX = windowWidth/2.3 - this.buttonWidth/20;
  this.dropButtonY = windowHeight/2 - this.buttonHeight/10;
  this.pachinkoSlider = new Slider(this.sliderX, this.sliderY, this.sliderLength, HWSLIDERMIN, HWSLIDERMAX, HWSLIDERMAX, this.sliderChange.bind(this));
  this.pachinkoSlider.sliderImage(pachinkoImg);
  this.dropButton = new TextButton(this.dropButtonX, this.dropButtonY, this.buttonWidth, this.buttonHeight, BLUE, "Drop", attrs, this.dropButtonAction.bind(this));
  this.border = new BackgroundBorder();
  this.border.z = -1;
  this.pachinkoDemo = new TextButton(this.dropButtonX, windowHeight*0.7 - 50 , this.buttonWidth, this.buttonHeight, BLUE, "Demo", attrs, this.pachinkoDemoAction.bind(this), "rect"); // shape  
  this.label = new Label(labelXPos, windowHeight/8, "Pachinko", attrsTitle);  
  this.infoButton = new InfoButton(this.infoButtonAction.bind(this));
  
 
 

  this.addActor(this.background);
  this.addActor(this.pachinkoSlider);
  this.addActor(this.dropButton);
  this.addActor(this.border);
  this.addActor(this.pachinkoDemo);
  this.addActor(this.label);
  this.addActor(this.infoButton);
   
   

  console.log("created Pachinko Scene");
}

_inherits(PachinkoPlayGameScene, Scene);

PachinkoPlayGameScene.prototype.setup = function() {
  Scene.prototype.setup.call(this);

  this.pachinkoSlider.posVal = HWSLIDERMAX;
  this.pachinkoSlider.fixPosition();
};

 PachinkoPlayGameScene.prototype.infoButtonAction = function(){
   console.log("info button clicked");
  this.infoButton.disable();
  var infoText ="The objective of this game is to drop \n \n \n the ball to any postition. \n \n \n have fun!";
  this.infoPopup = new InfoButtonAction(infoText, this.infoAction.bind(this));
  this.infoPopup.z = 10;
  this.infoButtonSym = this.addActor(this.infoPopup);
 }

 //Tells the info button to disappear when the info scene is pressed
  PachinkoPlayGameScene.prototype.infoAction = function() {
    this.removeActor(this.infoButtonSym);
    this.infoButtonSym = null;
    console.log("info button disappear");
    this.infoButton.enable();
 }
 
PachinkoPlayGameScene.prototype.sliderChange = function(val) {
  console.log("slider val = " + val);
  manager.change(PACHINKO.master.values.dropperPos, val);
};

PachinkoPlayGameScene.prototype.dropButtonAction = function(){
  console.log("drop button clicked.");
  PACHINKO.master.events.releaseBall();
  stage.transitionTo('pachinkoChooseScene');
};

PachinkoPlayGameScene.prototype.chooseEvent = function() {
  stage.transitionTo('pachinkoChooseScene');
};

  PachinkoPlayGameScene.prototype.pachinkoDemoAction = function(){
  PACHINKO.master.events.Random();
  console.log("pachinko demo button clicked");
 }

function PachinkoChooseScene() {
  Scene.call(this);

  var PKO_FONT_SIZE = 50;
  this.addActor(new Label(windowWidth/2, 150, "Play Pachinko Again?", TEXTATTRS));
  this.playAgainButton = new TextButton(menuButtonXPos,
                                        twoMenuButtonYPos,
                                        menuButtonWidth,
                                        menuButtonHeight,
                                        "BLUE",
                                        "Play Again",
                                        TEXTATTRS,
                                        this.playAgainAction.bind(this));

  this.goOnButton = new TextButton(menuButtonXPos,
                                   this.playAgainButton.y + twoMenuButtonGap + menuButtonHeight,
                                   menuButtonWidth,
                                   menuButtonHeight,
                                   "BLUE",
                                   "Next",
                                   TEXTATTRS,
                                   this.goOnAction.bind(this));

  this.addActor(this.playAgainButton);
  this.addActor(this.goOnButton);
}

_inherits(PachinkoChooseScene, Scene);

PachinkoChooseScene.prototype.playAgainAction = function() {
  PACHINKO.master.events.playAgain();
  stage.transitionTo('pachinkoScene');
};

PachinkoChooseScene.prototype.goOnAction = function() {
  stage.transitionTo('STMScene3');
};
```