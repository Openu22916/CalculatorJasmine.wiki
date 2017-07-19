# Software Engineering Practices Performed In The Project

## Reuse-oriented software engineering
The system is assembled from existing components - I have used an existing base project for the UI and styles, taken from:
http://www.siteforinfotech.com/2015/02/how-to-create-simple-calculator-using.html

## MVC pattern
While I have taken and reused the styles for my calculator,
* i have changed the engine to work in an MVC Pattern as follows:
index.html : is the View, its contains multiple interactive buttons that when clicked calls the Controller for further actions.
* controller.js : is the Controller, it receives "button pressed" events from the view, then it updates both the view with the new content to show and the model with the new content to calculate.
* model.js: is the Model, it receives calls from the controller and performs the actual Calculator logic. when done it sends the results back to the controller for further handling

![MVC](https://preview.ibb.co/nhTOWQ/mvc.png)

## Tests Driven Development
I have created a few Jasmine TDDs prior to my coding,
the TDDs first checked a valid input and output and then checked an invalid input and output
during my coding session I have managed to check it and I have found some minor issues using Jasmine's output,
 Elements and properties that werent synched -

* While using an input control I have updated its text using the "value" property,
* When I have created a label element to show error messages, I didnt notice at first that i didnt change its ID property. * This issue was discovered by the TDD that I have created in a quickly and efficiently.

## Seqeuence Diagram
In order to have better understanding of my application's purpose and usage methods, I have created a Sequence Diagram to  guide me through the development process.
![](https://image.ibb.co/bzcGJ5/sequence.png)

## Use Case Diagram
In order to have better understanding of my application's abilities and flows, I have created a Use Case Diagram to guide me through the development process

![UCD](https://image.ibb.co/bZgcrQ/Usecase_Diagaram.png)

### Other **Obvious** SE Practices used in this project
 *  US - As requested, I have performed a breakdown for all of the requirements into User Stories
 *  Backlog - As requested, before the division of US between sprints they were all inserted into the project's backlog
 *  Sprint - As requested, the US were divided between the two sprints