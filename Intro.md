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

It is definitely possible to build a useful CRUD-based business application with nothing more than a handful of JSON files. Throw in a few custom scripts, call out to a few micro-services - and you have a richly functional application with very little code.

Let's get started with the User Experience. 

UX Lifecycle
------------

It all starts with a web page, we'll call it "index.html". That page defines stylesheets, and any static HTML layout. 

Then it loads a Javascript file called "index.js" - which is used to boot-up the meta4 application.

When the meta4 code has loaded, it requests a UX definition from the server. This definition contains the Views, Models, Templates & Scripts that power your application.

<a href="Views">Views & Templates</a>
------------------

At it's simplest, a View renders some HTML. Usually, by rendering an HTML template.

<a href="Models">Models & Collections</a>
--------------------

Models define your data schema, the fields & validation plus any other properties needed for the underlying storage.

Models are usually gathered into Collections.

<a href="Events">Events & Scripts</a>
----------------

Both Views and Models emit and consume events. These events drive the interaction between the components.

User actions can also trigger events, specifically the 'action' and 'navigate' events are most useful.
Business logic can be attached to events to provide your apps functionality and power your user experience.

