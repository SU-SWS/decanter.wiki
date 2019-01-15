Decanter uses grunt as the task runner and sass compiler. Here is some documentation around the available commands and what they do:

### grunt
This is the default command. Starts up a `grunt watch` task. See below. 

### grunt dev
The do-it-all, one-stop shop, command. This command starts up a browsersync service, compiles the styleguide, and starts the grunt watch task. When you are actively working in Decanter this function is for you.

### grunt styleguide
This function compiles the styleguide files by running the KSS build process, sass compilation, and a few additional tasks to get the styleguide file resources in place.

### grunt compile
Compiles the project's SASS files and rungs them through postcss

### grunt watch
Starts a grunt watch task that compiles the style guide's CSS, js, and twig resource when they change. 

### grunt sass
Do not use this command. Use `grunt compile` instead. This function does not run the compiled css through the autoprefixer.

### grunt sasslint
Runs a linting command against the codebase. Useful for finding issues and creating bug reports.

### grunt uglify
Minifies Javascript files. (TBD)

### grunt postcss
Do not use this command directly. It runs the CSS through an autoprefixer but that should have already happened since you use `grunt dev` and `grunt compile`. 