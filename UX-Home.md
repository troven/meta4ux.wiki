Every meta4 application starts with a Home view. By convention, this is given the 'id' of "views:home".

The Home view is rendered as soon as meta4 is loaded by the client - whether web browser, phone gap or Cordova.

The 'Home' widget provides common scaffolding for most UI use cases, including headers, footers and navigation.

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
				"css": "jumbotron",
				"template": "<h1>Hello World</h1>"
			},
			"footer": {
				"template": "Powered by Meta4"
			}
		}
	}

