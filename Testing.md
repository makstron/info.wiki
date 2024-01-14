
<img src="https://github.com/makstron/info/blob/main/MATERIALS/Testing/agile_testing_pyramid.png" alt="drawing" width="700"/>

<br /><br />

* [Unit testing](https://github.com/makstron/info/wiki/Testing#unit-testing)
* [Component testing](https://github.com/makstron/info/wiki/Testing#component-testing)


## Unit testing
Focuses on individual pieces of code—the smaller the better. 
This enables you to get a detailed view of the code’s quality and performance. And because these units require limited functionality to run, you get feedback fast. As such, it makes sense to automate these tests. Furthermore, automated unit testing makes it easier to pinpoint where the problems are, so you can more quickly remediate them.

* Isolates individual units of code (functions, classes, modules) to verify their correctness independently.
* Focuses on internal logic and behavior, ensuring each unit functions as intended.

Typically involves mocking dependencies to control external interactions.

> Examples: Testing a sorting algorithm, validating a calculation function, checking error handling in a class.

<br />

## Component testing

Comes after the unit testing and tests objects independently, such as modules, classes, and programs. These tests are more thorough than unit testing and often need access to a database or other components, so are slower than unit tests. That said, because you can define inputs and expected outputs, you can easily create automated tests without involving the user interface (UI).

Automating unit and component tests makes the testing process faster, more predictable, and repeatable.

* Internal logic and behavior: Component tests concentrate on verifying the internal functionality and expected behavior of a specific component.
* Isolation: Components are usually tested in isolation, minimizing dependencies on other parts of the system. This allows for precise testing and identification of individual component issues.

Approaches:

* Unit testing: For code-level components like classes and functions, unit testing frameworks are often used to write isolated tests and mock dependencies.
* UI testing: Testing UI components (buttons, forms, etc.) can involve specialized frameworks that interact with the UI elements directly or simulate user interactions.

<br />






<br /><br /><br /><br /><br />

* With unit testing, we only validate if software components function well as a single unit. 
* With integration testing, we want to see HOW those units work together and find out if there are code conflicts between them.