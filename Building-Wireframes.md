meta4ux makes it easy to create prototypes, MVPs or DevOps UIs.

Home
----

Every meta4 application starts with a Home view.

This view manages navigation within the application.

	{
		"id": "views:home",
		"widget": "Home",
		"views": {
			"header": {
				"template": "Hello World"
			}
		}
	}

The 'Home' widget supports 'header', 'body' & 'footer' regions. Each region can contain it's own hierarchy of views.

