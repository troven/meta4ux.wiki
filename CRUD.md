CRUD View
---------

Most applications need to create, read, update & delete (CRUD) data. Meta4 includes a CRUD view that provides the necessary plumbing to make wire-framing simple.

A CRUD view introduces a number of new capabilities. The first, Nested Views, 

    { "id": "views:my_view_2",
      "widget": "CRUD",
      "collection": "models:my_list",
      "views" {
        "create": "views:my_view_2/create",
        "read": "views:my_view_2/read",
        "update": "views:my_view_2/update"
     }
    }

The sub-views are rendered when the related action is triggered. You'll note that the "views" and the "collection" are resolved automatically.

Using the reference approach it's possible to build modular applications, re-use views and collections in multiple places.


