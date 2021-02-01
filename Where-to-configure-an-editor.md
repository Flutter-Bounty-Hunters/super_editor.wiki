It's critical that an open source editor support easy configuration of details that are likely to change. 

## Philosophy

* Query a `RichTextDocument`
* Command a `DocumentEditor`
* Query a `DocumentLayout` and `DocumentComponent`s
* Apply a `DocumentSelection`
* Orchestrate user interactions and document editing with a `DocumentComposer`
* Bring everything together in an `EditableDocument`
* Package the `EditableDocument` along with all other bells and whistles in a custom `Editor`.

This page tracks a number of configurations and use-cases that should be easily supported by the editor's abstractions.

### Configure styles for various types of text
TODO

### Implement a new keyboard shortcut
Add a new rule to the `DocumentComposer`'s list of rules.

### Display hint text for title and 1st paragraph
1. Create a new component widget that renders hint text when desired
1. Update/replace the component builder for the `DocumentLayout` widget to return the your hint text component for the 1st and 2nd nodes in the document.

### Prevent the title and 1st paragraph from being deleted
Add a rule to the `DocumentComposer` that catches any input that would delete the title or content and prevent it.

**TODO:** it's really difficult to write this rule because it depends on implicit knowledge about what other composer rules will do. We should find a more appropriate place to introduce rules like this.

### Add a new type of node to the document
TODO

### Add a new auto-conversion rule
For example: turn a " * " into a list item

TODO