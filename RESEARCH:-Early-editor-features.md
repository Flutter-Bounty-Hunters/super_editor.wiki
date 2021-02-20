# Early editor features

The initial Super Editor spike implements the following variety of features to help stress test the API/abstractions.

## Content Types

Documents may contain:

 * Paragraphs
 * Ordered list items
 * Un-ordered list items
 * Network images
 * Horizontal rules

## Mouse Interactions

The user can...

 * Tap anywhere within a paragraph or list item to place the caret
 * Tap anywhere within an image or horizontal rule to select it
 * Tap anywhere outside of content to deselect all content
 * Double-tap within a paragraph or list item to select a word
 * Double-tap within a paragraph or list item and drag to select word-by-word
 * Triple-tap within a paragraph or list item to select the entire paragraph or list item
 * Triple-tap within a paragraph or list item and drag to select paragraph-by-paragraph
 * Drag from any point to another other point and select all content that falls within the selection rectangle

## Keyboard Interactions

The user can...
 * Press the right arrow key within a paragraph or list item to move the caret forward one character, or to the next node
 * Press alt + right arrow within a paragraph or list item to move the caret to the next word
 * Press cmd + right arrow within a paragraph or list item to move the caret to the end of the line
 * Press the left arrow key within a paragraph or list item to move the caret back one character, or to the previous node
 * Press alt + left arrow within a paragraph or list item to move the caret to the previous word
 * Press cmd + left arrow within a paragraph or list item to move the caret to the beginning of the line

 * Press the up arrow key within a paragraph or list item to move the caret up one line, or to the previous node
 * Press the up arrow key within an image or horizontal rule to move the caret up to the previous node
 * Press the down arrow key within a paragraph or list item to move the caret down one line, or to the next node
 * Press the down arrow key within an image or horizontal rule to move the caret down to the next node

 * Press shift while doing any of the movements above to expand the selection to the new extent.

 * Press a latin character or symbol character within a paragraph or list item to add the character
 * Press a latin character or symbol character while text is selected, deletes the selected text and inserts the character
 * Press backspace to delete the previous character in a paragraph or list item
 * Press delete to delete the next character in a paragraph or list item

 * Press cmd + c to copy selected content as plain text
 * Press cmd + v to paste clipboard content as plain text

## Scrolling

The user can scroll up and down through the document with the mouse wheel.

The document auto-scrolls as the user moves the selection extent to ensure that the extent is always visible.

The document auto-scrolls as the user drags up/down.