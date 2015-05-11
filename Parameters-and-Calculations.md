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

So where do we start?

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

We could start with the following JSON representation of this:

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
        calculations: {
            'xPlusY': {
                object: 'myAdd',
                method: 'addNumbers'
            }
        }
    }

So the JavaScript code we need to write 