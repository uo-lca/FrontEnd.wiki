Welcome to the FrontEnd wiki!

# Front End Application Design

The **Used Oil LCA** front end is a single page application with an AngularJS framework, Bootstrap style, and D3.js based visualizations. Its data source is the Used Oil LCA REST API, implemented in the repository, [CalRecycleLCA](https://github.com/uo-lca/CalRecycleLCA).

## References

[Mastering Web Application Development with AngularJS](https://www.packtpub.com/web-development/mastering-web-application-development-angularjs)

[Bootstrap CSS] (http://getbootstrap.com/css/) and [components](http://getbootstrap.com/components/)

[D3.js wiki] (https://github.com/mbostock/d3/wiki)

## Routing

AngularUI Router ([ui-router](https://github.com/angular-ui/ui-router)) is used instead of AngularJS' router module (ngRoute). It was originally used because angular-breadcrumb depends on it. Angular-breadcrumb is no longer used, but the application continues to use ui-router for its state machine abstraction. 

In this application, the routing state machine is defined in the configuration block of the main module, lcaApp, implemented in [lcaApp.js](https://github.com/uo-lca/FrontEnd/blob/master/app/app.js). 

Nested states are used to keep track of navigation context. The view for a child state can provide a link back to the view of a parent state without knowing how the parent is implemented and without relying on browser history.

Other special features of ui-router, such as nested views and named views, were not used in this application.
