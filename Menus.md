Almost application requires some structured navigation. These are captured by the MenuButton and MenuList widgets.

    {
        "id": "views:btn_test",
        "widget": "MenuButton",
        "collection": [
            { "id": "views:my_view", "label": "View 1" },
            { "id": "views:my_view_2", "label": "View 2" }
        ]
    }

Both of these widgets fire "select", "action" and "navigate" events whenever an option is chosen. They **do not** invoke the actual navigation process directly.

Instead, navigation-aware widgets like <a href="Home">Home</a> and <a href="Regions">Regions</a> listen to their sub-views for those events and invoke the corresponding view.

The two widgets, the trigger source and the listener, must share a common ancestor.

Since in practice, all views are children of the 'home' view - this should happen auto-magically.

To distinguish one 'action' or 'navigate' from another, a second parameter is passed that gives the action a unique name. 

For action events, a second event is fired. This event is the action name with the 'action:' prefix. So a 'download' action would trigger an 'action:download' event. This makes it easy to handle them using the "when" syntax.

        "when": {
            "action:views:my_view": "scripts:debug.js",
            "action:views:my_view_2": "scripts:debug.js"
        }

