This document collects our known list of platform IME bugs for specific platforms and keyboards, e.g., Samsung, Microsoft SwiftKey.

## GBoard
GBoard is Google's keyboard. It's used (I think) by default on devices like Google Pixel.

### Aggressive space removal on newline button in empty paragraph
GBoard creates a problem for us when the caret sits in an empty paragraph and the user presses `newline` to insert a 2nd paragraph.

We encode empty paragraphs as ". " in the IME. We do this so there's something to backspace, and also to trick the IME into auto-capitalizing the first character we type.

When the user presses `newline` in an empty paragraph, the IME thinks the user pressed `newline` at the end of ". " which looks like there's a dangling space after the end of a sentence. GBoard assumes this was a mistake and aggressively removes the empty space at the end of the paragraph. But our IME editor interprets the deletion of that space as a `backspace` from the user, indicating a desire to delete the paragraph. 

As a result, we end up both inserting a paragraph and deleting a paragraph at the same time, resulting in no visual change.

We introduced a heuristic to identify and avoid this issue in https://github.com/Flutter-Bounty-Hunters/super_editor/issues/2981

**Note: I think the Microsoft SwiftKey keyboard might also do this same thing**

## Samsung
Samsung is notorious for buggy keyboards and IME behavior. Some of these issues are the result of unfortunate (but legal) Samsung decisions that run up against Flutter's IME method channel asynchronous gap.

### Auto-selection of suggestion upon `newline` button press
In our experience, iOS, Gboards, and the Microsoft SwiftKey keyboard leaves content alone when the user presses the `newline` button. I.e., they don't apply any auto-correction to the upstream word when pressing `newline`.

The Samsung keyboard DOES apply an auto-correction when pressing `newline` (and also when pressing `space`). As a result, two things happen when a single `newline` button is pressed:

 1. The auto-correction is applied with a text editing delta
 2. A hardware `ENTER` key press is reported

Except, at least in Flutter, these events happen in reverse order:

 1. A hardware `ENTER` key press is reported
 2. The auto-correction is applied with a text editing delta

Thus, resulting in an error. By the time we receive the auto-correction delta, we're already editing a new (empty) paragraph. The IME delta doesn't make any sense for where we're editing, and there's no easy way for us to know that the delta should apply to the previous paragraph.

We worked around this issue by swallowing the associated exception, in https://github.com/Flutter-Bounty-Hunters/super_editor/issues/2979