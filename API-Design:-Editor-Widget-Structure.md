# Editor Widget Structure
A rich text editor will eventually require a **document semantics model**, as well as a **document layout model**. Both will evolve throughout the development of the rich text editor. This page discusses a simple, early approach to the **document layout model** that merely composes widgets to achieve the desired editor layout.

Consider the initial requirements of a linear group of interact-able, selectable, and editable text and media elements.

For example, consider editor content that looks like the following:
1. Title
2. Paragraph
3. Header
4. Paragraph
5. List Item
6. List Item
7. List Item
8. Paragraph
9. Image
10. Paragraph
11. Paragraph

Can we implement a rich text editor by representing each of these items with their own type of `Widget`?

If we can, then the rich text editor structure reduces to something like:

```
RawGestureDetector(
  child: MouseRegion(
    child: Column(
      children: [
        Title(),
        // ...
        Paragraph(),
      ],
    ),
  ),
);
```

At the moment, I don't have any strong counter-arguments to this approach and I think it's worth experimenting with it. That said, there are definitely behaviors that cross those widget boundaries. Therefore, every such widget will need to implement certain behaviors.

## Common Behaviors
If the rich text editor is implemented with a series of widgets then each of those widgets must cooperate in certain shared behaviors.

### Drag Selection
As the user drags, every widget has a role to play in that process.

The user might begin a drag selection from some empty whitespace outside the editor area, or the user might begin a drag selection within a specific widget, dragging across multiple widgets. The user, of course, has no idea that multiple widgets exist. The user only perceives a single editor.

Each widget may also need to implement rules for how selections begin and how those selections spread. For example:

* Double-clicking on a word selects the whole word.
* Double-clicking and dragging selects entire words.
* Triple-clicking on a paragraph selects the whole paragraph.
* Triple-clicking and dragging selects entire paragraphs.

The above clicking and dragging behaviors indicate 3 things:

1. Each widget may need custom recognition for when a selection begins.
1. Each widget may need to contribute information about the "type" of selection that is happening.
1. Other widgets need to be able to access and understand the "type" of selection that is happening, e.g. other `Paragraph` widgets need to know that we're in "word" or "paragraph" selection mode, but an `Image` widget may not care.

Questions:

1. **How should a widget notify the editor that a selection has started?**
1. **How should a widget contribute information about the type of selection?**
1. **How should other widgets be notified that they're participating in a selection?**
1. **How should other widgets contribute content to the selection? This is needed for copy functionality, as well as editor actions like bolding the text that is currently selected.**
1. **What information should each widget receive about selection? For example, text selection requires the specific intersecting rectangle bounds within the `Paragraph`.**

### Command Selection
There might be special interactions to should result in certain content being selected, even without dragging.

For example, `CMD+A` should select all content in the editor. This can be thought of as a "select everything" command that is delivered to every editor widget.

It's conceivable that there might be other interactions that require only certain types of content to be selected, or might require that specific pieces of content within multiple widgets is selected.

For example, running a "find" operation for some text should select and highlight that text within every `Paragraph`, `ListItem`, and other text-based widgets within the editor.

### Cursor Style
Any widget might have unique rules for how the cursor looks at any moment. Typical Flutter cursor control is based on widget boundaries. This is generally not what we want for rich text widgets because the content boundaries sit within the widget boundaries. For example, lines of text within a `Paragraph` do not completely fill the `Paragraph` bounding box. Also, an image that is centered in the editor may not take up the full width of the editor, even though the `Image` widget does. Each widget needs to decide how the cursor should look based on where the cursor sits within each widget.

### Possible Implementation
The canonical approach to "shared control" between widgets in Flutter is to define some kind of "controller" class and then pass an instance of that controller to the various widgets that want to participate. That seems like a reasonable starting point to orchestrate common editor behaviors.

Here is a jumping-off point for an API:

**TODO: This API is still being brainstormed.**

**RichTextEditorComponent**
 * onSelectionBoundsChange(Rect bounds)
 * onSelectAllRequested()

**RichTextEditorController**
 * addComponent(RichTextEditorComponent component)
 * removeComponent(RichTextEditorComponent component)
 * setHoverCursor(CursorStyle cursor)
 * setOverrideCursor(CursorStyle cursor) // e.g., drag selection might want to impose constant cursor while dragging

** Obvious Limitations of the API **
 * Cursor control is not extensible. It's either based on the current hovering widget or a singular override
 * Select-All is a special command. It's unclear if other commands can be implemented without controller API changes.