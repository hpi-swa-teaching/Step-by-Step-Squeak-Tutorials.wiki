** Estimates: **
We agreed that an issue with an estimate of 40 should be completed by the whole team in one week.

User Stories
==========

1) As a developer I want to specify a text and a position where an explanation should appear in order to illustrate functionality. **Estimate => 40** 

### Acceptance Criteria:
	* Enter text as String
	* Enter position as a block
	* Text appears always below the rectangle (horizontally centered)
	* Specify font color and background color for the textbox
	* Boxs disappears when clicked 
	* Event gets triggered when box is clicked

2) As a developer I want to have the option to apply a half transparent background around the text box, which accepts no clicks in order to focus the viewers attention on the text box. **ESTIMATE=>20**

### Acceptance Criteria:
	* Specify the RGBA value of the background
	* Background disappears when text box is clicked	
	* Textbox is always above background
        * Cut-out in Background, area stays clickable

3) As a developer I want to define a sequence of steps in a specific order and optionally define if background around the text box should be half transparent in order to structure my tutorial. **ESTIMATE=>30**

### Acceptance Criteria:
	* Click on the text box of one step triggers the next step
	* Only one step should be visible at a time

4) As a user I want to have three buttons for each step: 'Previous Step', 'Next Step', 'Skip Tutorial' in order to navigate through the sequence. **ESTIMATE=>10**

### Acceptance Criteria:
	* Developer can specify button texts (for each step and a default text which is displayed when no individual text is set)
	* Option too disable buttons for one step or for all steps

5) As a user I want to see a progress bar inside the text box in order to see at which point I am in the tutorial.
**ESTIMATE=>10**
### Acceptance Criteria:
	* Progress follows user actions (next, back)

6) As a developer I want to be able to advance the tutorial from my application via an API call in order to adapt the tutorial to specific application interaction. **ESTIMATE=>20**

### Acceptance Criteria:
	* Go one step forward
	* Go to specific step
	* Get current step id

7) As a developer I want to specify an animation for a step that will be played when the step is shown or disappears.
**ESTIMATE => 20** 
### Acceptance Criteria
        * Absolute animation (not relative)
        * Pass an animation object to a step
        * Animate only explanations
       
8) As a user I want to be able to click on a highlighted morph which advances the tutorial.
**ESTIMATE => 5**
### Acceptance Criteria
        * Click on highlighted area triggers next step
        
9) As a developer I want to add graphics (arrows, images) to a step. **ESTIMATE => DONUT**

10) As a user of window acrobatics I want to have an example tutorial. **ESTIMATE => 10**

