Regions are named areas of the UI - for example, 'header', 'body' and 'footer'.

They are rendered by Widgets such as Home, Regions and CRUD. 

The actual regions name are usually fixed by the implementation of the widget itself. 

However, what gets rendered into those regions is under the control of the UX component.

Regions react to 'navigate' events, they change their body view to one specified by the event's parameters:

    this.trigger("navigate", "views:my_view", { data: "goes here" })
  
Menu widgets, for example, use their 'id' attribute as the view.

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


