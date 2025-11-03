# swe-sr-1-1

Welcome to your first short response assignment! If the code that you write is what gets your foot in the door for a job interview, how you communicate is what will get you the job. So, treat these assignments seriously! Write your responses as if you were planning on publishing them in a blog for the world to see (and, if you're confident, actually publish them!).

## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```

## Prompt

Imagine you are teaching a brand new programmer a brief lesson about functions and function calls. Your lesson should have the following components:

* A technical definition ("According to MDN, a function is...").
* An explanation of the concept with an analogy ("You can think of a function a ...")
* An example of the syntax for an arrow function using a JavaScript code block (triple backticks)
* An explanation of the syntax using the terms **arrow function**, **parameter**, **code block**, **return statement**, and **call/invoke**.

Below, we've provided an outline for your response but feel free to modify it as you see fit.

### Response

According to MDN, a function is a "subprogram" that can be called by code external or internal to the function. To explain it more simply, a function is a reusable block of code that takes in values and returns an output. Using a function is like preparing ingredients for a dish ahead of time. You're able to take them out of the fridge and use them in different parts of the dish without having to prepare everything from scratch. With functions you have a less repetitive and more readable program. 

Check out this example:

```js
// Add your example here
const yourFunction = (parameter) => { //function name, parameter, and definition
    //Your code goes here
    return parameter;
}

yourFunction("hello"); //function call
```
When writing a function, we use the let or const keyword, follow it with a name for the function (which should follow camelCase naming conventions), an equals sign, a pair of parenthesis containing the function's parameters, the arrow operator, and a pair of brackets. This is called the arrow function syntax, which is a shorter and  more modern way to write functions. In this syntax, parameters are variables that are defined when the function is declared, and are used to accept values that the user inputs (arguments). The brackets at the end of the line are meant to hold code blocks that determine what happens to your input(s). At the end of the code block, we use return statements to end the function execution and produce values. When we want to use our function, we call/invoke it by writing the function name followed by parenthesis holding our argument(s).

