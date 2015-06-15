Regions are named areas of the UI - for example, 'header', 'body' and 'footer'.

They automatically render any nested views that match any region name. 

Nested Views
------------

Regions supports nested views. Any view that is named after one of widget's regions is auto-magically rendered. We've seen that with 'header', 'body', and 'footer' views and in the CRUD widget. 

Using region names in this way you can map a local name to a global view. You map the navigation and actions of your view using local view names. In this way, you can swap out them out later by simply referencing an alternate global view. 

For example, we might start out by sharing the 'edit' view between the 'create' and 'update' CRUD views. 

    {
        "id": "views:crud_1",
        "widget": "CRUD",
        "views": {
           "create": "views:crud_1/edit",
           "read": "views:crud_1/read",
           "update": "views:crud_1/edit"
        }
    }

Then as you need to vary them, you simply replace them:

    {
        "id": "views:crud_1",
        "widget": "CRUD",
        "views": {
           "create": "views:crud_1/create",
           "read": "views:crud_1/read",
           "update": "views:crud_1/update"
        }
    }

All of the logic that depends on 'create' and 'update' views will continue to work.

Navigation & Regions
--------------------

Regions provide way to swap out one user experience for another, as the user navigates around.

The actual names themselves are specified by each widget's - for example: the Home, Regions and CRUD all support the standard header/body/footer named regions. 

In some widgets, like the Menus, clicking an item invokes a navigate event, where the 'id' attribute of the menu model is used as a view.

In this way a region acts as a view switcher, allowing models within a collection to represent views.

