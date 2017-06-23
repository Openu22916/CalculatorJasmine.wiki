# Modifying the codebase:
## Go over the opened issues and identify interesting candidate issues that we can handle.

I have looked through Jasmine’s Open issues, first of all I was really impressed by that it doesn’t have that much open issues(only 32!) , as this is a framework with tens of thousands of users, to have such a small amount of open issues is really respected.

I have found the following issue(#1317),I believe that using my abilities and experience I will be able to fix it. 

 ![](http://imgur.com/jAabBQz.png)
 
“The current behavior of toThrowError assumes that if the first argument isn't a string or a function, then it must be a regex; it subsequently calls .test on the undefined first argument and throws the error TypeError: expected.test is not a function (error partially suppressed by Protractor wrapping Jasmine).
The behavior should change to .toThrowError() being identical to .toThrowError(Error).
I am running Jasmine 2.4.1 (The 2.5 docs do not include an argumentless example so I think this carries through to 2.5) in node/protractor.”

That’s basically saying that the issue request that the “toThrowError” function could be used without any arguments (in OOP it means to overload it with an empty implementation)

## Explore the codebase with related to the candidate issues and try to understand how to conduct the needed change
1.	I have looked for usages for the “toThrowError” function in Google, I have came to the following stack overflow page:
       https://stackoverflow.com/questions/21221697/using-tothrowerror-in-jasmine
It basically says that the “toThrowError” function is used to catch js thrown errors using jasmine,
The following example is stated:

`describe('toThrowError test case', function() {`

    `it('test getRandomNumber function for undefined', function() {`
        `expect(function() {`
            `getRandomNumber(undefined);`
        `}).toThrowError("You must provide a number");`
    `});`

    `it('test getRandomNumber function for 0', function() {`
        `expect(function() {`
            `getRandomNumber(0);`
        `}).toThrowError("The maximum value must be greater than 0 and less than 100.");`
    `});`
`});`

toThrowError matcher takes 1 or 2 parameters
•	1 Parameter - Either exception message or exception type
•	2 Parameters - Exception type and Exception message
2.	
 
3.	I will now reproduce this issue using the Jasmine calculator application that I have created.
In my sample project, In my sample project, I have added a new button that throws an Error.

`Controller.prototype.ThrowSampleError = function()`
`{`
	`throw new Error();`
`};`
I will use the Jasmine Project I had to call it as follows:

`  it("Reproducing issue 1317", function() {`
    `expect(function() {	`
        `controller.ThrowSampleError();`
    `}).toThrowError(Error); `
	
    `expect(function() {`
        `controller.ThrowSampleError();`
    `}).toThrowError(); `
  `});`
The idea behind this test case is that if the bug issue wasn’t happening, both expect sections should return the same result (

When using this function I get the following error message for the second function:
**"Expected function not to throw an Error, but it threw Error."**
This happens because a Jasmine error checking function called “getMatcher()" has the following if statements:
`function getMatcher() {`
  `var expected = null,`
          `errorType = null;  `
  `if (arguments.length == 2) {`
        `expected = arguments[1];`
        `if (isAnErrorType(expected)) {`
          `errorType = expected;`
          `expected = null;`
        `}`
      `} else if (arguments.length > 2) {`
        `errorType = arguments[1];`
        `expected = arguments[2];`
        `if (!isAnErrorType(errorType)) {`
          `throw new Error(getErrorMsg('Expected error type is not an Error.'));`
        `}`
      `}`
…
As the first argument is the function that is being sent (controller.ThrowSampleError), the second argument should be the error type (the “Error” class in this case, it could also be any one of extended implementations:
  ![](http://imgur.com/NdVWf0D.png)
My plan is to add another case for the getMatcher function,
This case will handle arguments list of size 1.
`function getMatcher() {`
          `var expected = null,`
          `errorType = null;  `

      `if (arguments.length == 1) {`
        `errorType = Error;`
      `} else if (arguments.length == 2) {`
        `expected = arguments[1];`
        `if (isAnErrorType(expected)) {`
          `errorType = expected;`
          `expected = null;`
        `}`
      `} else if (arguments.length > 2) {`
        `errorType = arguments[1];`
        `expected = arguments[2];`
        `if (!isAnErrorType(errorType)) {`
          `throw new Error(getErrorMsg('Expected error type is not an Error.'));`
        `}`
      `}`
…
As expected this small change fixed the issue.
A few words on this fix:
If it was my code I would have fixed this issue differently, 
I would rather use a switch statement instead of the 3 different “if” statements, 
saying that, I looked through Jasmine’s code and I have tried to have a fix with as small amount of lines as possible, second I have seen through the entire code in Jasmine’s source that multiple “if else” statements are used, I  understand that if I would like my code to be inserted to Jasmine’s Master I must continue and use Jasmine’s code standards.

## Preparing a local environment for conducting the change"

I have cloned the Jasmine Repository to my local environment. Using the following command:
Git clone https://github.com/jasmine/jasmine.git

Using a simple search, I have noticed that the problematic file within jasmine’s repository at the  following location: “jasmine/src/core/matchers/toThrowError.js”
I have set my change in to the correct location of the getMatcher() function.
I will now go through Jasmine’s contributers guide in order to add push my fix further.
https://github.com/jasmine/jasmine/blob/master/.github/CONTRIBUTING.md
I will now insert my fix according to the instructions:

> Please submit pull requests via feature branches using the semi-standard workflow of:
> git clone git@github.com:yourUserName/jasmine.git              # Clone your fork
> cd jasmine                                                     # Change directory
> git remote add upstream https://github.com/jasmine/jasmine.git # Assign original repository to a remote named 'upstream'
> git fetch upstream                                             # Pull in changes not present in your local repository
> git checkout -b my-new-feature                                 # Create your feature branch
> git commit -am 'Add some feature'                              # Commit your changes
> git push origin my-new-feature                                 # Push to the branch
> Once you've pushed a feature branch to your forked repo, you're ready to open a pull request. We favor pull requests with very small, single commits with a single purpose.

The last step (push) has returned  a “Permission denied” answer
On the 23.6.17 - I have contacted Jasmine’s repository owner in order to give me the permissions to generate a pull request”
I will update for any answers I will receive from him.

