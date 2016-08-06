### app.js
Contains the application initialization code and the top-level controller. Typically should be very small (<100 lines), even in 100k+ lines front-ends. Contains logic that doesn't really fit anywhere else as well as application configuration stuff.


### abc-controller.js
Controllers contain presentation level logic. They should be fairly small and serve mostly to wire the user interface elements to Services that do the actual business logic.

### abc-directive.js
Directives are encapsulated components / widgets.

### abc-service.js
Services handle the business logic of the front-end. It also calls the server backend, handling REST communication, etc. Services are SINGLETONS.

### scss
The scss folder contains all CSS code. `base`, `bourbon`, and `neat` are part of the [Bourbon](http://bourbon.io/) Sass toolkit. Bourbon provides several mixins that handle web prefixes, and Neat provides a Sass grid framework.