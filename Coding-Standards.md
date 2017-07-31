# General
- use tabs to indent code
- space before and after binary messages example: (8 @ 8)
- when calling a method with very long declaration, put each param on new line and put spaces before each param, so it aligns after the first param

## Example
    self startStepping: #deleteStep
            at: Time millisecondClockValue
            arguments: nil
            stepTime: self class DeleteStepTime].

# Comments:
- avoid comments whenever possible; split code into sub-methods instead
- no comments of workarounds in code - create a github issue instead, to discuss this in group
- if comment for code required: above the describing code
- if comment for method required: above the empty line

# Methods:
- empty line after method header
- no period after return
- temp. variables (if really needed) below the empty line and with spaces between pipes | var |
- use a space after the return sign

# Cascading:
- if cascading, start methods on new line after the shared scope
- exception: when initializing new objects over severel lines, don't

## Example:
### Cascade:  

    self
        firstMethod;
        secondMethod.

### Cascade Nr. 2:

    self nextButton 
           label: aLabel font: self class DefaultFont;
           hResizing: #spaceFill.

### Cascade at long Initialization:

    self buttonWrapper: (Morph new
           layoutPolicy: TableLayout new;
           listDirection: #leftToRight;
           wrapDirection: #topToBottom;
           ...).

# Blocks:
- if the block expects a parameter use a space after the opening bracket
- if no parameter is expected, we dont put a space after the opening bracket
- no space before the closing bracket
- no dot at the end of the block

# Conditions
- when using a concat of and/ or we capsulate the whole second part
- if you have a concat of more then 3 conditions - put them into an extra method
- put ifFalse:/ ifTrue:/ ifNil: etc. on a new line after the condition
- make the part in ifTrue/ ifFalse a one-liner -> if necessary create an extra method
  except when the method-declaration is very long, then multiple lines are allowed
- if the block is a one-liner and there is only one case, make the whole condition a one-liner, if the line doesn't get too long this way

## Example
### 1
    (a and: [b and: [c or: [d]]])
      ifTrue: []
      ifFalse: [].

### 2
    startDeleteStepping

	self wasHighlightedMorphFound 
		ifTrue: [ self startStepping: #deleteStep
			        at: Time millisecondClockValue
			        arguments: nil
			        stepTime: self class DeleteStepTime].

# Classifications
- if inheritting from a morph and overwriting its methods, use the category the method has in the morph
- accessing - for setter & getter
- convenience - a developer who uses our code, is very welcome to call these methods
- initialization - any initialization code goes in here
- constants - on class site for default values
- lifecycle - any methods which are part of the objects lifecycle
- conditions - any condition checking methods
- computing - calculates positions and stuff
- constructors - class site creator methods
- actions - the rest

Don´t use private classification or private in method name to indicate methods accessibility - squeak is open anyway