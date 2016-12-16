# Homework, Week 6.1 -- Objects & Classes
_In class discussion of progress will occur Wed, Oct 5th._
<br>
_The Final version will be due by Mon, Oct 10th_

1.	Create a sketch that creates and manages at least 5 objects created from a single class.
	-	Your class should include both parameters & functions
	-	The functions should cause the object to do something
	-	This sketch does not necessarily need to be interactive for the user
	-	Your class should be written in a seperate `.js` file that you link to from your `index.html`
	-	You will need to use an array to manage the group of objects
	-	You are welcome to refactor a previous sketch into this assignment. You may also write a new sketch.
	-	For additional practice, you should also have at least one additional function defined in your sketch. A simple example would be to create an additional function that renders the background and any other background like elements. This function could take an argument that causes these elements to change as well. Alternatively, this function could be a math function.

2.	Here is a suggested work flow for your sketch this week
	1.	Make one single object with just variables.
	2.	Put one or more functions in the object.
	3.	Try manually making two objects.
	4.	Duplicate the object using an array and make as many as you like!
	1.	In the end the goal is to have code in `draw()` that only makes calls to objects.  Something like:

	```javascript
	function draw() {
	  	background(0);

		// A single object
		apple.chop();
		// Another object
		orange.peel();

		// Calling a function on all of the objects in an array
		for (var i = 0; i < grapes.length; i++) {
			grapes[i].pluck();
		}
	}
	```

3.	Additional material that you can review about objects / arrays.
	   * [Videos 6.1-6.5](https://vimeo.com/channels/learningp5js/141211396) cover more about objects, arrays, and the constructor function.
	   * Getting Started with p5.js chapters 10-11 also cover the same material (In the repo).


#### Questions
-

#### Add your homework here
- Marcus Milyko - [Blog Entry](https://github.com/akasharose/akasharose.github.io/tree/master/Week%206.1%20Assignment) - [Sketch](https://akasharose.github.io/Week%206.1%20Assignment/)
-	Connor Case - [Blog Entry](https://github.com/caseconnorb/caseconnorb.github.io/tree/master/week-6) - [Sketch](https://caseconnorb.github.io/week-6/)
-       Stephen Round - [Blog Entry](https://github.com/StephenRound/StephenRound.github.io/tree/master/week6.1) - [Sketch](https://stephenround.github.io/week6.1/)
- Nic Goodrich [Sketch] (https://goodrichnic.github.io/HW%206.1/) - [Blog Entry] (https://github.com/goodrichnic/goodrichnic.github.io/tree/master/HW%206.1)
-       kyle gustafson - [Blog Entry]
(https://github.com/SN0WH0USE/SN0WH0USE.github.io/blob/master/wk6/readme.md) - [Sketch](https://sn0wh0use.github.io/wk6/)
- Xijie Ren - [Blog Entry](https://github.com/Xijie1/Xijie1.github.io/tree/master/HW_A6.1) - [Sketch](https://xijie1.github.io/HW_A6.1/)
- Colby Lorch - [Blog Entry](https://github.com/ColbyJackL/ColbyJackL.github.io/tree/master/340_InteractiveMedia/HW_6) - [Sketch](https://ColbyJackL.github.io/340_InteractiveMedia/HW_6/)
- Cody Decker- [Blog Entry](https://github.com/CRDecker96/CRDecker96.github.io/blob/master/Week6/README.md) - [Sketch](https://github.com/CRDecker96/CRDecker96.github.io/blob/master/Week6/sketch.js)