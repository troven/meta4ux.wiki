meta4ux makes it easy to create prototypes, MVPs or DevOps UIs.

Home
----

Every meta4 application starts with a Home view. By convention, this is given the 'id' of "views:home".

This view manages navigation within the application.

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

The 'Home' widget deserves it's own page, here it's simply used to automatically render 'header', 'body' & 'footer' views. These views are automatically rendered.


 

