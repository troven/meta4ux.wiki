meta4ux makes it easy to create prototypes, MVPs or DevOps UIs.

It's employs a declarative approach to defining & binding Models, Views and business logic together.

Views & Templates
------------------

At it's simplest, a View renders some HTML. Usually, by rendering an HTML template.

Models & Collections
--------------------

Models define your data schema, the fields & validation plus any other properties needed for the underlying storage.

Models are usually gathered into Collections.

Events & Business Logic
-----------------------

Both Views and Models emit and consume events. These events drive the interaction between the components.

User actions can also trigger events, specifically the 'action' and 'navigate' events are most useful.
Business logic can be attached to events to provide your apps functionality and power your user experience.

Many events are fired depending upon the component, some common events are:

	<b>Views:</b> render, show, invalid, valid
	<b>Models:</b> change, sync, add, delete

Events are mapped to scripts, the scripts are executed in the context of the component that triggered them.



An Example:
-----------
 
	{
		"id": "views:test",
		"template": "<div data-action='hello'>Hello</div>",
		"widget": "Template",
		"when": {
			"hello": "scripts:hello.js"
		}
	}


In this way, your scripts have full access to the underlying state and behaviour of your components. 

The source of the event will be provided in the 'it' attribute.

	# hello.js
	console.log("Hello World: %o %o", this, it)

Of course, carefully written scripts can be re-used in many situations within your application - even when triggered by different events.

