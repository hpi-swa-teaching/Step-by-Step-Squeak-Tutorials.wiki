1st Week
======
* Learn the testing framework for UI tests. Write the first tests for user story 1.

2nd Week
=======
* Estimate of 40 for first user story too high

3rd Week
========
* Nothing

4th Week
=========
* Just highlight one morph -> only 4 parts for overlay

IDEAS: for API:
(Story newFor: Browser open)
	defaultAnimationClass: AnimationSlide;
	addStep: (StepFactory makeStepWithTitle: 'Intro Step' withText: 'Welcome' atPosition: 30 @ 30);
	addStep: (StepFactory makeStep
		focus: [:container | container findByLabel: 'implementors'];
		addTextBox: (TextBox new
			content: 'Step 2';
			position: 800 @ 20;
			animationClass: AnimationNone;
			backgroundColor: Color red;
			color: Color green);
		addTextBox: (TextBox new
			animationClass: AnimationFade;
			content: 'Step 2';
			position: 40 @ 40;
			backgroundColor: Color red;
			color: Color green));
	addStep: ((StepFactory makeStepWithFocus: myMorph withText: 'Click this morph for awesomeness')
		onShow: ["..."];
		onLeave: ["..."])
		
		
		container allMorphsDo: [:morph | morph class = TextMorph and: [morph contents = 'THe LAbel']]
		
Animation
	AnimationNone	
	AnimationJump
	AnimationSlide
	AnimationFade
	AnimationSlideAndFade
	
Step
	-> TextBox
	-> Overlay clip: myHighlightMorph