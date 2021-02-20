# Open Dev Questions

### Should we use a `RawKeyboardListener` instead of a `TextInputClient`?

`EditableText` and its higher-level compositions behave as a `TextInputClient`.

Upon investigation, most of the interaction with a `TextInputClient` revolves around the "client", historically meaning iOS and Android, making implicit changes to the content being edited. For example: Android may offer an auto-correction for a selection of the text, or inject auto-fill content.

My first reaction is that pretty much everything that a `TextInputClient` implements is irrelevant for a desktop and/or web rich text editor. That said, use of this rich text editor on mobile would probably require that these behaviors be implemented.

**This raises an interesting question: Should we abstract keyboard input?**

On desktop and web we could use a `RawKeyboardListener` to process every character that is entered, along with all command keys. When we get to mobile, we can adapt the `TextInputClient` contract to match our abstraction.

**The upside is that for the time being, we can work directly with every keyboard key, which gives us complete control. And we can design whatever abstraction suites us.**

**The downside is that we may design an abstraction that maps poorly to the mobile `TextInputClient`.**

**UPDATE - Feb 19, 2021: We are using `RawKeyboardListener` for early releases and we're avoiding `TextInputClient`. Early releases will not support mobile.**

---

### Is there a better way to handle gesture interactions?

The specified editor behavior requires double-tap to select a word, double-tap and drag to select multiple words, triple-tap to select a paragraph, and triple-tap and drag to select multiple paragraphs. Other editors may want different behaviors.

An early spike to investigate these behaviors used a `RawGestureDetector` that took over gesture handling for the entire editor area. If this is truly necessary, then the editor has to explicitly implement gesture propagation to its children. 

For example, consider an image that the user can tap to select. When selected, the user can press delete to remove it. When the user taps anywhere else, the image is deselected.

The editor gesture detector could forward taps to its children, but that's just one gesture. What if a piece of the editor content wants to respond to pans, or even custom gestures?

It seems like we're re-inventing the gesture system, but I'm not sure how we're supposed to integrate with the existing gesture system if we want to provide the aforementioned selection capabilities.

**Update - Feb 19, 2021: We're baking the gesture controls into a class called `DocumentInteractor`. If needed, this class can be replaced by the end-user. We may also add some configuration options to `DocumentInteractor` to make it a bit more versatile. This doesn't completely solve the issue of per-component gesture detection, but we also don't need per-component gesture detection at this time.**

---

### What, if anything, are we "declaring" about a document or editor?

The Flutter widget system is all about declaring layout and painting expectations. When expectations change, we rebuild the widget tree with a new set of expectations, and a new painting is rendered.

As we consider the appropriate design for a rich text editor, which aspects of such an editor, or document would make sense in a declarative paradigm?

Perhaps we could declare document display fragments: title, paragraph, list item, image, etc. This would make sense for a document at a moment in time. However, an editor is all about the many ways that the document might change: typing new characters, deleting one character at a time, pressing `enter` and creating a new paragraph, selecting across multiple fragments and pressing `delete`, pressing `delete` in an empty fragment, etc. With all of this composing complexity, and considering that a developer would never manually compose a document in a real world scenario, is there any benefit to representing these fragments as widgets?

Another angle might be to think more in terms of editor capabilities. For example, perhaps we introduce widgets like (just spitballing): 

* `Selectable`: takes action based on taps and drag selection inclusion
* `Composable`: similar to `Selectable`, but takes action based on the specific selection rectangle overlap
* `Repositionable`: draggable up and down the editor/document

A strong set of such widgets could alleviate common gesture situations. However, we'd still need a clear path to integrate custom gestures and features without rebuilding the entire editor.

**Update - Feb 19, 2021: Document nodes model things like paragraphs, images, and horizontal rules. However, these nodes do not have corresponding widgets. Instead, we've introduced `DocumentLayout`, `DocumentComponent`, and `TextComposable`, each of which plays a role in the widget tree to implement document editing.**

---

### How do we expect editors to be built?

This package is intended to support arbitrary editor goals. Different editors may select different options for:

* Typography and typesetting
* Surrounding decoration
* Text selection rules (double-tap, triple-tap, drag, etc)
* Text selection appearance
* Which commands are supported, how they're displayed, and what the quick-keys are (`CMD+C`, `CMD+V`, etc)
* Custom serialization formats: HTML, Word, etc.

When a developer sits down to build a new editor with the tools in this package, where do we expect that developer to begin? Is that developer sending lots of properties into a `RichTextEditor` widget? Or is the developer defining his/her own `MyCustomTextEditor` and then building it up with various widgets, render objects, and gesture recognizers that are available in this package?

**Update - Feb 19, 2021: The editor abstraction spike contains 3 editor variations: standard, plain text, and dark mode. These exemplify how editors can/will be customized**

---

### How do we keep a title and one paragraph always in the editor?

The first editor that we're building begins with an empty title and an empty paragraph. These fragments can be empty, but they can't be deleted. Also, while the content entry begins as an empty paragraph, it could become a header, or any other type of content.

This behavior is clearly editor-specific, and yet it reflects constraints on the document. 

How do we plan to implement this, and how do we plan to allow others to do things differently?

What happens if we try to load a document into this editor where the 1st element is not a title?

What happens if we try to load a document into this editor with more than 1 title?

** Update - Feb 19, 2021: Displaying hint text is accomplished by supplying a component builder that returns a special component for the 1st and 2nd nodes, which knows how and when to display hint text. Preventing deletion of the 1st and/or 2nd node currently requires either an intercepting keyboard event handler to prevent it, or a `DocumentEditor` subclass that prevents it. Neither of these options are great and we should look for a more natural place to implement such rules.**