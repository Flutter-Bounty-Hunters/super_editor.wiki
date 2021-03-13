These are notes that I'm taking as I migrate the initial text editor spike into production-ready package code.

# How should core artifacts be packaged?

Initially, all core artifacts including `Document`, `DocumentEditor`, `DocumentComposer`, `DocumentLayout`, `DocumentEditor`, `DocumentSelection`, and `EditContext` sit in a `core` directory.

However, some of these concepts like `Document`, `DocumentLayout`, and `DocumentSelection` apply to non-editable document display as well as editable document display.

Should the internal package structure reflect the difference between non-editable and editable document behavior?