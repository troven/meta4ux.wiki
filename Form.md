The "Form" widget is another major component that encapsulates a lot of behaviour. It's job is to render a web form containing multiple fields, apply validate and display appropriate prompts to the user.

    {
        "id": "views:my_view_2/edit",
        "widget": "Form",
        "schema": {
            "label": {
                "editor": "Text",
                "label": "Model Label",
                "required": true
            }
        }
    }

The Form widget requires a "schema" definition to function. It follows a similar structure used to define a <a href="Models">Model's</a> schema.

Form Fields
-----------

There are many types of Field editors available, including:

    "Text"      - a simple text box
    "LongText"  - a longer text box
    "TextArea"  - a text area
    "Date"      - a simple date picker
    "Password"  - a password text box
    "Number"     - a text box with Numeric validation
    "Currency"   - a text box with Currency validation
    "URL"       - a text box with URL validation
    "Email"     - a text box with Email validation
    "HTML"      - a rich HTML editor
    "Boolean"   - a Boolean drop down
    "Button"    - a Button that triggers an Action declared by it's 'id'
    "Select"    - a drop down based on a "collection"
    "Tags"      - a text box based on a "collection"
    "Upload"    - a file upload box with automatic uploading

