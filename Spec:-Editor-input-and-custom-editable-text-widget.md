# Spec: Editor input and custom editable text widget

## Editor

An editor should take care to implement the following behaviors:

* Focus
  * When focus is gained, begin listening for keyboard input and apply appropriate actions to the document.
  * When focus is lost, stop listening for keyboard input.
  * Check for use-cases where an editor without focus might still be expected to process certain keys or commands.
* Drag selection
  * Text selection
    * Per-character selection by default.
    * Per-word selection when initiated by double-tap.
    * Per-paragraph selection when initiated by triple-tap.
  * Copy all selected content, including images and other media assets.
  * Delete all selected content, including images and other media assets.
* Scrolling
  * Mouse scrolling.
  * Scrolling while dragging selection.
  * **DO NOT** scroll during a drag (this would break drag selection).

## Custom Editable Text

A custom editable text widget is not really editable. It's just a combination of painting strategies to give the appearance of editing.

The reason that an editable text widget should not edit anything directly is because the underlying document needs to be the source of truth for the text in the document.

A custom editable text widget should take care to implement the following behaviors:

* Paint Text: Paint the text that is given to the widget with the specified text style.
  * Report text at `Offset`: Offer methods to obtain a `TextPosition` at a given `Offset` within the painted text. Consider offering similar methods to get a nearby word, or entire paragraph.
  * Report if any text exists at a given `Offset` to easily facilitate cursor changes.
  * Report `Rect`s for a `TextPosition` or `TextRange`.
  * Report all text `Rect`s to facilitate easy visual selection of all text.
* Paint Text Selection: Paint selected text given a painting strategy. Facilitate different colors, border radius, and rect insets.
* Paint Cursor: Paint a cursor given a painting strategy. Facilitate different colors, border radius, width/height, flash rate.
* Change cursor to/from I-beam when hovering over text. Make this overridable in case the broader editor needs to take over.
* Make it easy to dock a menu near selected text.
* Track corresponding content within a broader document.