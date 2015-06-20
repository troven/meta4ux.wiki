Collections represent your data. They are collective nouns - products, people, places.

We talk about Collections of Models. A Model is an instance of a collection's data - an individual person, place or product.

Each collection is described by some meta-data and populated with zero or many instances. Some meta-data applies to the collection, and some to each instance of the model.

For example, a "schema" is interpreted as belonging to each collection. Meta4 favours schema-free databases AKA NoSQL. 

Of course, they are declared using JSON objects. 

Persistence
-----------

Often, collections are persisted to a storage system but can also be declared with hard-coded data.

Collections are flexible in their choice of storage technologies. By default, meta4 includes a MongoDB-like database called <a href="http://lokijs.org/">LokiJS</a>. Internally, they are called "Adapters".

The internal LokiJS database is suitable for thousands of models. It's great for small teams or during development. Switching between data stores is relatively painless.

Swapping out LokiJS for MongoDB, OrientDB, CouchDB, SQL or ElasticSearch is possible too.

Client Models
-------------

On the UX client, they are implemented as <a href="http://backbonejs.org/">Backbone Collections</a>, inheriting their basic behaviours and triggering standard Backbone events.

On the topic of events, you can use the [[Events]] "when" syntax to hook-up your own logic when data changes, or is reloaded from the server.

Schema 
------

Any validation included in the schema is enforced by the client (and soon, the server). However, take care that any Forms editing the data also share the same validation rules.

Remember, you can omit model-level schema and it will be inferred from the View schema. For prototyping this is probably the best idea. It's easy to retrofit the model-level validation once your creation is working.

An Example
----------

	{ 
        "id": "things",
		"type": "Local",
		"isClient": true,
		"isServer": false,
		"when": {
			"change": "scripts:things/change.js"
		},
		"schema": {
            "label": {
                "label": "Label",
			     "type": "string",
				 "validation": ["required"]
		    },
            "comment": {
                "label": "Comment",
			     "type": "string",
				 "required": false
		    }
		},
		"data": [
			{ "id": "t1", "label": "Thing One", "comment": "Comment One" },
			{ "id": "t2", "label": "Thing Two", "comment": "Comment Two" }
		]
	} 


