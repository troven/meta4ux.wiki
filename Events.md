Both Views and Models emit and consume events. 

Meta4 UX is based on Backbone & Marionette, so all of those events are available.


User Actions
------------

User actions can also trigger events, specifically the 'action' and 'navigate' events are most useful.
Business logic can be attached to events to provide your apps functionality and power your user experience.

Certain Widgets fire 'action' events, in fact most of them will if you ask them nicely.


Business Logic
--------------

Some Widgets may respond directly to 'navigate' and 'action' events, but often you'll want to attach your own business logic.

When the user interacts with your application, you'll want to perform some custom processing. 

Events are mapped to named scripts - basically, simple javascript files. 


An Example
----------
 
	{
		"id": "views:test",
		"template": "<div data-action='hello'>Hello</div>",
		"widget": "Template",
		"when": {
			"action:hello": "scripts:hello.js"
		}
	}


When an event is fired, the associated script is executed in the context (as 'this') of the source component.

In this way, your scripts have full access to the underlying state and behaviour of your components. 

The source of the event will be provided in the 'it' attribute. As usual, 'arguments' provides a list of all the parameters.

	# hello.js
	console.log("Hello World: %o %o %o", this, it, arguments)

Of course, carefully written scripts can be re-used in many situations within your application - even when triggered by different events.

Component Events
----------------

Both Models and Views are capable of emitting events, and they frequently do.

	Views : render, before:render, show, initialize, destroy
	Models: change, sync, add, delete, invalid

By binding to events using the "when" syntax, your app can take the appropriate course of action.


