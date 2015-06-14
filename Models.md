In meta4, Models capture the meaning of your data. The represent some data within a storage system.

You give them an identity, declare the storage system they use and also define the fields and relationships.

A Collection of models represent the actual data, each of which conform to the model definition.


	{ "id": "demo",
		"isClient": true,
		"isRemote": true,
		"type": "Default",
		"schema": {
            "label": {
                "label": "Label",
			     "type": "string"
		    }
		}
	} 


