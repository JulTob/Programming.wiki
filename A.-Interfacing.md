# Interface Rules

An interface is a contract between two parts of a program. It sets a **Protocol** that guarantees a functionality. It provides vertical communication between layers. And it defines the layers.

The protocol describes and prescribes the "expected behavior" (a specification) while the library is an "actual implementation" of this set of rules. Precisely stating what is expected of a supplier of a service and a user of that service is essential. Having good (easy-to-understand, encouraging efficient use, not error-prone, supporting testing, etc.) interfaces is probably the most important single aspect of code organization. 

## Explicit Contract

Correctness. Assumptions not stated in an interface are easily overlooked and hard to test.

Sometimes we control the details of a set of operations by an environment variable, e.g., normal vs. verbose output or debug vs. optimized. The use of a non-local control is potentially confusing, but controls only implementation details of otherwise fixed semantics.

A function should not make control-flow decisions based on the values of variables declared at namespace scope.

A function should not write to variables declared at namespace scope.

### Avoid non-const global variables

### Avoid singletons

Singletons are basically complicated global objects in disguise.

### Make interfaces precisely and strongly typed

Types are the simplest and best documentation, improve legibility due to their well-defined meaning, and are checked at compile time. Also, precisely typed code is often optimized better.

### State preconditions (if any)

### Use exceptions to signal a failure

### Keep the number of input to functions minimal

Elaborate from there if necessary.

If you need many parameters, probably you are missing an abstraction. Or violating the rule **One function, one task.**

### Avoid adjacent unrelated parameters of the same type

Life is already enough prone to confusion.

Unless order is not an issue.

Differentiate the inputs, the processed, and the outputs. 

### Program by Contract

Give services, not control.

### Rethink the Contract

If you can’t give the service, rethink the contract. Don’t improvise a similar unsatisfactory solution. Accept your fate and go a step back.

### Layer it. Interpret it.

Compìlation is writing down the layers, to computer instructions. If you are not going to layer it, better go directly to machine language. 

# Food for thought

For most of us, diving directly into the theoretical aspects of an activity such as hurling, or computer science, before getting a handle on why the theory might actually be useful can be intimidating and off-putting (and very few of us are destined for the Hurling Hall of Fame.) Worst of all, this approach can lead to wider societal misconceptions, such as: computer science is obscure, difficult, and even boring. These misconceptions can also become self-fulfilling prophecies, ultimately attracting only the types of students who buy into the misconception, leading to a population of students and practitioners lacking in diversity and varied perspective.