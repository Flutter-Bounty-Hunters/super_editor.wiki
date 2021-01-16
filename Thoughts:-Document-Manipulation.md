# Thoughts: Document Manipulation

The user can manipulate different document fragments in different ways.

### Document Title
A Medium-style editor has a singular title at the top of the document. Its entry area is always available, and it can only ever be a single line. The cursor can sit anywhere in the entry, and single character addition/deletion operates as expected. However, pressing `enter` anywhere in the line either moves the rest of the title to a header beneath the title, or does nothing and simply jumps down into the content area.

### Header
Similar to a title, but a document can contain multiple headers. A header still needs to consist of a single line, therefore pressing `enter` within a header should split one header into two consecutive headers. When the user presses `enter` at the end of a header, a new paragraph is added.

### Paragraph
A paragraph works like a header except that when the user presses `enter` within the paragraph, it splits into 2 paragraphs. Also, when a user presses `enter` at the end of a paragraph, a new paragraph is added.

### List Item
Works in a similar fashion to a paragraph, except:
* Pressing `enter` at the end of a non-empty list item creates another list item after it.
* Pressing `enter` at the end of an empty list item replaces the list item with a paragraph.

A list item also needs to contribute an editor command that knows how to convert a non-empty list item to a paragraph and vis-versa.

### Image
An image can be selected by tapping on it. Some editors may want an image to be selectable via cursor. However, based on current plans, there is no cursor position before or after an image because we don't support in-line images. The only possible cursor locations are within the fragment before the image, selecting the entire image, or within the fragment after the image. Pressing `delete` while selecting an image removes it from the document.

### Horizontal Rule
A horizontal rule should operate in a similar or identical fashion to an image. It just happens to paint a line instead of a bitmap.

## Editor Actions
Every change that takes place in the editor, including individual character additions/deletions, need to correspond to serializable actions.

We need actions because editors will want an "undo/redo" feature.

We need the actions to be serializable so that "undo/redo" works with documents that are saved and opened. This includes the notion of auto-saving, which is important for unexpected computer crashes, even if the editor does not offer explicit document saving/opening.

### Multi-Node Actions
An action on a single node: create, edit, delete, is relatively simple. But, how do we handle multi-node, partial edits.

The user begins selecting text half-way through a paragraph, then selects a few list items, then selects half of another paragraph, and then presses `delete`. How should this deletion be represented as an action? Deleting entire list items is relatively simple, but we also need to encode the deletion of the 2nd half of one paragraph, and the 1st half of another paragraph.

## Visual Compositions
How might a developer implement an image that displays an optional, editable caption beneath it?

How might a developer implement footnotes?

How might a developer implement some kind of custom footer UI?