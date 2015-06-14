Both Views and Models emit and consume events. 

Meta4 UX is based on Backbone & Marionette, so all of those events are available.

	<b>Views:</b> render, show, initialize, destroy
	<b>Models:</b> change, sync, add, delete, invalid


User Actions
------------

Many Widgets fire their own events too. The two of most interest to the application are 'action' and 'navigate'.

User actions can also trigger events, specifically the 'action' and 'navigate' events are most useful.
Business logic can be attached to events to provide your apps functionality and power your user experience.

Certain Widgets fire 'action' events, in fact most of them will if you ask them nicely.


Business Logic
--------------

Some Widgets may respond directly to 'navigate' and 'action' events, but often you'll want to attach your own business logic.

When the user interacts with your application, you'll want to perform some custom processing. 

Events are mapped to named scripts - basically, simple javascript files. 

When an event is fired, the associated script is executed in the context of the source component.


An Example
----------
 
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

