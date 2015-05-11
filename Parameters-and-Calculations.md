# Goal

Load a set of definitions from a JSON and create objects will be updated dynamically by the user

## Use Case 1: Perform one calculation on one parameter

Suppose an author wants to create a simple form in which the user can enter a number, x, and see that number plus 4. In short, we would like to be able to have a template (Mustache, Handlebars, Angular, etc) like

`<p>{{ params.x }} + 4 = {{ calcs.xPlusFour }}</p>`

This will require the browser to have access to an object like

    {
        params: {x: 3},
        calcs: {xPlusFour: 7}
    }

Furthermore, if the user takes an action to change x from 3 to 4, we want this object to update to

    {
        params: {x: 4},
        calcs: {xPlusFour: 8}
    }

Easy peasy, just a few lines of JavaScript. But here's the catch: we want an author to be able to create the form with no JavaScript: that is, we want to allow them to just pass in JSON describing the calculation they would like to see performed, and the output they would like to have access to.

## JSON Input

Let's divide the JSON input the author creates into three sections:

1. Named parameters of the model

1. Named objects that take parameters and can have methods called on them

1. Named calculations created by calling methods on those objects

The key here is item 2: we need some object that adds numbers together. Suppose that to accomplish this we have a class called `Add`. An instance of this class has two properties, `a` and `b`, and exposes a method `addNumbers()` which returns their sum.

Therefore the author really wants to say: "there's some parameter `params.x`. Let `myAdd` be an instantiation of the `Add` class with `params.x`, and the number `4`. Then define the calculation named `xPlusFour` as the result of `myAdd.addNumbers()`. 

Following this approach, we can use the following specification for our simple addition form:

    {
        params: {
            x: 3
        },
        objectDefinitions: {
            'myAdd': {
                type: 'Add',
                paramDefinitions: {
                    a: {param: 'x'},
                    b: 4
                }
            }
        },
        calcDefinitions: {
            'xPlusFour': {
                object: 'myAdd',
                method: 'addNumbers'
            }
        }
    }

So the JavaScript code we need to write 
Let's consider a simple case of a myAdd class in a TypesScript module that adds two numbers together:

    export interface IAdd
    {
        a: number;
        b: number;
        addNumbers: () => number;
    }

    export class Add implements IAdd
    {

        public a;
        public b;

        // create new Add object from paramDefinitions
        // paramDefinitions is an object with properties a and b
        constructor(paramDefinitions) {
            this.a = paramDefinitions.a;
            this.b = paramDefinitions.b;
        }

        // return the sum of the two currently stored numbers
        addNumbers = function() {
            return this.a + this.b;
        }
    }

