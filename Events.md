Both Views and Models emit and consume events during regular operation. 

By listening to events, your app can respond and adapt appropriately.

Meta4 UX is based on Backbone & Marionette, so all of those events are available as defaults.

On top of that, each Widget will emit it's own specific events.

In most cases, the useful events are called "action" and "navigate".


User Actions
------------

User actions can also trigger events, specifically the 'action' and 'navigate' events are most useful.
Business logic can be attached to events to provide your apps functionality and power your user experience.

Most widgets should be able to fire 'action' events, if you ask them nicely.

User actions trigger an event named after themselves, prefixed by "action:" so that they don't conflict with internal events.

Widget Logic
------------

Some Widgets may respond directly to 'navigate' and 'action' events. 

The <a href="Home">Home</a>, <a href="Regions">Regions</a> and <a href="CRUD">CRUD</a> components can process 'navigate' events. Other Widgets such as <a href="Menus">Menus</a> fire  'navigate' events.

When the user interacts with your application, you want to perform some custom processing - execute a script. These intentions are carried by the 'action' events.

Events are mapped to named scripts using the "when" JSON object.

Custom Logic
------------

By carefully combining and configuring Widgets you can progres a long way before you need custom logic.

The "when" syntax is straightforward, it maps an interval event name to a named script:
 
	{
		"id": "views:test",
		"template": "<div data-action='hello'>Hello</div>",
		"widget": "Template",
		"when": {
			"action:hello": "scripts:hello.js"
		}
	}

When 'hello' action event is fired, the associated script is executed within the context (as 'this') of the source component.

Inevitably, for a non-trivial application, you'll want to attach your own business logic. 

Your scripts have full access to the underlying state and behaviour of your components. 

The source of the event will be provided in the 'it' attribute. As usual, 'arguments' provides a list of all the parameters.

	# hello.js
	console.log("Hello World: %o %o %o", this, it, arguments)

Of course, carefully written scripts can be re-used in many situations within your application - even when triggered by different events.

Standard Events
---------------

Both Models and Views are capable of emitting events, and they frequently do.

	Views : render, before:render, show, initialize, destroy
	Models: change, sync, add, delete, invalid

By binding to events using the "when" syntax, your app can take the appropriate course of action.

A special "all" event is available for debugging, you can easily watch all events for a components by including the following snippet:

	"when": {
		"all": "console('debug %o %o %o', this, it, arguments)"
	}

Yes, you can also include raw Javascript as the script, but it's rarely a good idea for anything more a one or two liner.

