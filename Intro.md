meta4 makes it easy to create responsive, feature-rich prototypes, MVPs or DevOps apps that target both mobiles and desktops. To do this, meta4 employs a declarative approach to constructing software.

Whilst inevitably some opinions and conventions are baked-in, our goal is to minimise them, provide a clean declarative syntax and tons of flexibility.

Packages
--------
**meta4ux** is the client-side engine that renders the app's User Experience.

**meta4node** is the NodeJS engine that powers a light-weight web-based API server.

**meta4beta** combines the client & server with examples & demonstrations.

To get started, download <a href="https://github.com/troven/meta4beta">meta4beta</a> and follow the simple instructions.

Defining a User Experience
--------------------------

In meta4, JSON is king. To define a working application, we need nothing more than a few JSON files.

It is definitely possible to build a useful CRUD-based business application with nothing more than a handful of JSON files. 

Throw in a few custom scripts, call out to a few micro-services - and you have a richly functional application with very little code.

<a href="Views">Views & Templates</a>
------------------

At it's simplest, a view displays some HTML. Usually, by rendering an HTML template. A view is defined by a simple JSON object. 

meta4 widgets act upon these view definitions to create a responsive, interactive user interface. 

<a href="Models">Models & Collections</a>
--------------------

Models are usually gathered into Collections. They represent the entities, or data records of your problem domain. Models may be used without any formal schema.

A Model definition describes the data schema, fields, validation rules and any properties needed to configure the underlying storage engine.


<a href="Events">Events & Scripts</a>
----------------

Both Views and Models emit and consume events. These events drive the interaction between the components.

User actions can also trigger events, specifically the 'action' and 'navigate' events are most useful.
Business logic can be attached to events to provide your apps functionality and power your user experience.

Let's get started with the User Experience. 

UX Lifecycle
------------

It all starts with a web page, we'll call it "index.html". That page defines stylesheets, and any static HTML layout. 

Then it loads a Javascript file called "index.js" - which is used to boot-up the meta4 UX application.

This is a single-page application that translates a JSON UX definition into a running application. To improve performance, view definitions, templates and scripts are pre-compiled.

Once the meta4 UX app has loaded, it requests a UX definition from the server. This JSON file contains the Views, Models, Templates & Scripts that represent your application.

Once the UX definition is loaded, meta4 then downloads any plugins needed by the views, or the models.

Next, any data models that need to be "prefetch"ed are downloaded. Now, the application is ready for use. Typically, all of this takes place within a few seconds. 

Finally, the 'home' view is rendered. This initial view is the entry point for your user experience.
