Every meta4 application starts with a Home view. By convention, this is given the 'id' of "views:home".

The Home view is rendered as soon as meta4 is loaded by the client - whether web browser, phone gap or Cordova.

The Home view should contain a 'Home' widget. This provides common scaffolding for most UI use cases.

Home Widget
-----------

The Home widget is a navigation view, so it expects to have a nested "views" definition.


	{
		"id": "views:home",
		"widget": "Home",
		"views": {
			"header": {
				"template": "Welcome to meta4"
			},
			"body": {
				"template": "Hello World"
			},
			"footer": {
				"template": "Powered by Meta4"
			}
		}
	}

Regions
-------

The Home widget will automatically render the header, body & footer. See <a href="Regions">Regions</a> for more information.

Events
------

The Home widget also listens for 'navigate' events emitted by the nested views. 

If that event targets a known view, it will be de-referenced and rendered in the 'body' region.

Navigation
----------

In this way, you could include a 'MenuButton' or 'MenuList' widget in the header, and it will refresh the body with the appropriate view.

Using nested views and navigate events allows you to compose sophisticated applications containing dozens or hundreds of discrete views.
