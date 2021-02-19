We're building an open source, configurable, extensible text editor for the Flutter Community. It's called Super Editor.

We've implemented a number of early features in a prototype spike. It's important for the configurability and extensibility of the editor to have an API designed for those purposes. To that end, we'd appreciate an early review of our approach to help ensure that we're on a path that's likely to succeed.

# Current state

At the moment, a spike has been completed that implements enough features to give us confidence in the abstracts within the spike.

No code has been added to the package itself. We'd like to get some feedback on the API before moving the code to the package.

The spike contains many minor areas for improvement. There are a number TODOs, the code is littered with `print()` statements, and some corners were cut along the way. For the most part, these are non-issues. They'll be dealt with during the migration to the package. What we'd really like to know is if the abstractions look sound and the API helps us achieve the project priorities.

# Project priorities

These are the highest priorities for the Super Editor project.

1. Super Editor, at a minimum, provides an MVP experience for editing documents in Flutter for desktop and web
1. Super Editor can add new features without making significant changes to core APIs
1. Super Editor is thoroughly tested in a way that maintainers can understand and maintain
1. Users can configure Super Editor to handle nearly any Flutter-based document editing task

# Project principles

We think the following principles help serve the project priorities.

1. **Composition, wherever possible.** Users who need a truly unique experience can re-use as much of the existing experience as possible.
1. **Demo everything.** Make the editor's feature set clear by providing visual demos for everything that is implemented, for example, cmd + left arrow moves the caret to the beginning of the line.

# Understanding the current code

At a high level, the spike code can be broken down as follows:

* Code that's useful beyond the scope of a text editor, e.g., `SelectableText` and `MultiTapGestureDetector`.
* Core APIs: fundamental concepts that every text editor is likely to need.
* Default editor experience: definition of document content and visuals that are extremely common, e.g., paragraphs, list items, images.
* Spike configuration: the code that implements the spike UI, itself, which represents an end-user's code that utilizes Super Editor.

# Understanding the current API

