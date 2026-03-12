This document collects our known list of platform IME bugs for specific platforms and keyboards, e.g., Samsung, Microsoft SwiftKey.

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

#### Related Issues:
 * https://github.com/Flutter-Bounty-Hunters/super_editor/issues/2979