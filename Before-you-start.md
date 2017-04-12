## Framework
We are using the fantastic [Phovea](http://phovea.caleydo.org/) framework, which offers a variety of handy tools for the development of client and client/server plugins. We are only using phovea as development environment as it brings the different architectures and features we need. As *Phovea* is built on a range of standard technologies, it was the best choice and the continous support is also very handy and great.
<br />
<br />
## System and Architectures used
As already mentioned *Phovea* comes with a variety of technologies all bundled to a easy to use package. The following tools and functionalites are used in *VALID*:
### Programming Languages
* [TypeScript 2](http://www.typescriptlang.org/), which is a typed superset of JavaScript and directly gets compiled to plain JavaScript code. TypeScript primarily provides optional static typing, classes and interfaces. One of the big benefits is to enable IDEs to provide a richer environment for spotting common errors as you type the code.
* [SASS](http://sass-lang.com/) is an extension of CSS that adds power and elegance to the basic language. It allows you to use variables, nested rules, mixins, inline imports, and more, all with a fully CSS-compatible syntax. Sass helps keep large stylesheets well-organized, and get small stylesheets up and running quickly.
* [JavaScript](https://www.w3schools.com/js/)... well nothing more to say. It's the programming language of the web.

### Frameworks/Libraries
* [D3](https://d3js.org/) is a JavaScript library for manipulating documents based on data. It enables fantastic visualizations which brings data to live.
* [Font Awesome](http://fontawesome.io/) adds scalable vector icons which can instantly be customized and changed.
* [Bootstrap 3](http://getbootstrap.com/) is a front-end web framework that was created by Twitter for faster creation of device responsive web applications. Bootstrap can also be understood mostly as a collection of CSS classes that are defined in it which can simply be used directly.
* [Jasmin](https://jasmine.github.io/) is a behavior-driven development framework for testing JavaScript code, which does not depend on any other JavaScript frameworks. Unit Tests are executed upon using the command `npm test` on the current working directory. For more details about testing with *Jasmine* visit: [Testing with Jasmine](https://code.tutsplus.com/tutorials/testing-your-javascript-with-jasmine--net-21229)
[jQuery](https://jquery.org/) purpose is to make it much easier to use JavaScript on your website. Although D3 already adds some handy methods for accessing the DOM.

### Version Control
All source code of the *Phovea* system is hosted on the [official Github](https://github.com/phovea) repository. The source code for *VALID* is hosted on this repository. For more details about the Git flow and system, visit the next page.
<br />
<br />
## SPECIALITIES of Phovea
The *Phovea* system offers a variety of features, which have already been described, but also the programming or working with it directly is optimized and offers various great features for development. The whole client application is structured like this:
* `app.ts` - which is the starting point of the application
* `views` - like in Angular, which can be changed dynamically.
They are implemented as TypeScript Module, which means they have to be registered in the `phovea.js` file. This file exports the modules and implements them. Then the files can be created. More information in the detail guide. The views also create their own html elements or svg elemnts, which are built then. Furthermore change functions are bound.
* `events` - which are the communication between views (Javascript Events).
The [Events](https://github.com/phovea/phovea_core/blob/master/src/event.ts) are the main way to communicate between views. Import them first:
```
import * as events from 'phovea_core/src/event'
```
Then fire events if the user does something:
```
events.fire ('Button clicked' , eventData);
```
You can also listen to the events when the user interacts with the current view and another should react:
```
events.on ('Triggered event in other view' , executeFunction());
```
## [--> NEXT PAGE](https://github.com/VALIDproject/DyNetFlowVis/wiki/How-to-GIT)


