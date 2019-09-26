# 5pm to 8pm in [The Shed](https://github.com/AliceDigitalLabs/SupportingLiveProjects_2018/wiki/The-Shed) Main Room

(See the [schedule](https://github.com/AliceDigitalLabs/SupportingLiveProjects_2018/wiki/Workshops-2019))

To get the best out of your team, everyone needs to know the basics. In this workshop, we'll be taking you through a Single Page Web Application, hosted on GitHub Pages.

**DON'T FORGET TO BRING YOUR OWN LAPTOP (Mac or PC)**

## Here's a rough guide to what we'll be doing:

**Goal:** Understanding the basics of a Single Page Web Application.   

**Prerequisites:** 
1. [Backgrounder](https://github.com/AliceDigitalLabs/SupportingLiveProjects_2018/wiki/Workshop:-No-code-RESTful-data-services)
1. [GitHub Desktop](https://desktop.github.com/)
1. [Firefox Browser](https://www.google.com/chrome/) - allows CORS for the file:// scheme (Chrome doesn't)

**Stuff to look at:**
We know that you are all at different stages in your understanding of SWPAs. 
Choose where you are in the list below: we'll group you together with others doing the same stuff.  
Observe and make changes to the code to give yourselves an idea of what is going on.    
Help each other; when you're ALL stuck, stick your hand up and we'll come along! 

1. Forking [Urban Wild](https://github.com/aliceliveprojects/WildLogging)
1. Hosting on GitHub Pages
   * run your forked project on GitHub pages
1. Running the site locally
   * What is a 'scheme'?
   * What is CORS?
1. JAM (Javascript, APIs, Markup language)
   * What is [JAM](https://jamstack.org/)?
   * Hmm. I'd like to learn some [more](https://softwareengineeringdaily.com/2018/10/24/jam-stack-with-phil-hawksworth/)
   * Wow. This stuff is [amazing](https://medium.com/memory-leak/the-jamstack-its-pretty-sweet-e0834e4e6bb7)!
1. Javascript is unsecured
   * Why?
   * More about [web application security](https://auth0.com/blog/common-threats-in-web-app-security/)
1. Anatomy of the WildLogging application
   1. What? You mean I have to [read stuff](https://antjanus.com/blog/web-development-tutorials/front-end-development/comprehensive-beginner-guide-angularjs/)?
   1. Starting the app - index, app
      * index.html - defines all scripts which will be used in the app
      * app.js - top level of the app defines top level module and sub-modules
   1. Modules, app states
      * module definition provides a route to a set of VMC resources
   1. Views (Templates), Controllers
      * Templates (HTML, CSS) provide the view layout
      * Controller provides the access to the data Model, which the view will display
   1. Services
      * Singleton resources which are accessed commonly by controllers, and provide a globally accessible resource
   1. [More?](https://antjanus.com/blog/web-development-tutorials/front-end-development/comprehensive-beginner-guide-angularjs/)
1. Concepts
   1. HTML and CSS
      * [What's so great about HTML??](https://www.quora.com/What-is-so-special-in-HTML-and-HTML-5). Ho ho! :-D
   1. AngularJS
      * [What's so great about AngularJS?](https://www.quora.com/What-is-so-great-about-AngularJS)
   1. $scope and VM
      * $scope - [the glue between view and controller](https://www.tutorialsteacher.com/angularjs/angularjs-scope)
      * [vm is a more structured $scope](https://johnpapa.net/angularjss-controller-as-and-the-vm-variable/)
   1. Data Binding
      * [AngularJS](https://www.w3schools.com/angular/angular_databinding.asp): HTML elements in the view can be bound to variables in the controller and will automatically update when their value changes.
   1. REST and APIs
      * I refer you to... [this](https://github.com/AliceDigitalLabs/SupportingLiveProjects_2018/wiki/Workshop:-No-code-RESTful-data-services)! 
   1. JSON
      * original and [best](https://www.json.org/)
      * more [practical](https://www.w3schools.com/js/js_json_intro.asp)?
      * parsing, formatting [help](http://jsonviewer.stack.hu/)? 
   1. Promises
      * AngularJS Promises are supplied by [$q](https://dwmkerr.com/promises-in-angularjs-the-definitive-guide/)
      * [or..](https://toddmotto.com/promises-angular-q)
   1. Directives
      * AngularJS defines its own directives, and [you can too](https://www.w3schools.com/angular/angular_directives.asp)
      * deeper [dive](https://www.toptal.com/angular-js/angular-js-demystifying-directives)?
   1. AngularJS [deepdive](https://github.com/angular/angular.js/wiki/Dev-Guide)
1. Fix our code?
   * There are lots of things wrong with WildLogging. Fix 'em and send us a [pull request](https://help.github.com/articles/about-pull-requests/) - if we like it, we'll take it, and attribute the fix to you. Good for your portfolio. Win-win.



