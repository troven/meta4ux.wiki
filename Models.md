In meta4, Models capture the meaning of your data. The represent some data within a storage system. Of course, they are declared using JSON objects. These are interpreted by the client and server to manage your storage needs.

Models can be used to persist data in a variety of technologies including: MongoDB, OrientDB, CouchDB, SQL, ElasticSearch, NeDB or even raw JSON files. Most implementations are read/write and support full CRUD operations.

On the client, they are implemented as Backbone models, inheriting their basic behaviours and triggering useful events.

As with most meta4 definitions, a model needs an identity. A simple, short name will suffice.

A Collection of models represent the actual data, each of which conform to the model definition.


	{ 
        "id": "demo",
		"type": "Default",
		"isClient": true,
		"isServer": true,
		"schema": {
            "label": {
                "label": "Label",
			     "type": "string"
		    },
            "comment": {
                "label": "Comment",
			     "type": "string"
		    }
		}
	} 


