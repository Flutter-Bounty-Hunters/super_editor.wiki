Consider key presses like arrow keys, backspace, delete, and enter.

The behaviors that correspond to these key presses might be limited to a single node/component, or the behaviors might impact multiple nodes.

Consider a paragraph with multiple lines of text...

**Isolated behaviors:**
 - left arrow moves back one character, when extent is not zero
 - right arrow moves forward one character, when extent is not at length
 - up arrow moves up a line, when extent is not in first line
 - down arrow moves down a line, when extent is not in last line
 - all arrow keys also support cmd and alt to move by line or word
 - backspace deletes the previous character, when extent is not zero
 - backspace deletes multiple characters when selection is within paragraph
 - delete deletes the next character, when extent is not at length
 - delete deletes multiple characters when selection is within paragraph
 - enter + shift is pressed, a newline character is inserted

**Inter-node behaviors:**
 - left arrow is pressed at the zero-position, selection moves to the node above
 - up arrow is pressed from the first line, selection moves to the node above
 - right arrow is pressed at the end of the paragraph, selection moves to the node below
 - down arrow is pressed from the last line, selection moves to the node below
 - enter is pressed, this paragraph is split into 2 paragraphs
 - backspace is pressed at the zero-position
   - if this paragraph is beneath another paragraph, list item, or block quote, then this paragraph is merged with the node above.
   - if this paragraph is beneath an incompatible node and this paragraph is non-empty, selection moves to node above
   - if this paragraph is beneath an incompatible node and this paragraph is empty, this paragraph is deleted and selection moves to node above
   - if this paragraph is at the top of the doc, nothing happens
 - delete is pressed at the end of the paragraph
  - if this paragraph is above another paragraph, list item, or block quote, then the node below is merged with this paragraph.
  - if this paragraph is above an incompatible node, nothing happens
  - if this paragraph is at the end of the document, nothing happens

## Implementing selections and edits

There are a few possible approaches to implementing intra-node and inter-node selections and edits.

### Delegation 
Structure the implementation such that there exists an entity for each type of content, e.g., paragraph, list item, blockquote, image, etc.

When a command needs to be acted up, e.g., "move forward", the entity that currently contains the selection extent is told to execute the command. 

If the entity reports that the command was executed, the process ends.

If the entity reports that the command was not handled, the overall document composer attempts to handle the command in an inter-node manner.

For example, consider a paragraph. Given the "move forward" command, if the extent position is not at the end of the paragraph, the paragraph moves the selection one character forward and reports that it handled the command. If the extent position is at the end of the paragraph, the paragraph does nothing and reports that the command is unhandled. Then, the composer steps in, sees that there is a node below the paragraph and moves the selection extent to the next node.

**Counter-example:** Consider a paragraph node where the user has selected from the start of the paragraph to halfway across the last line of the paragraph. The user is holding the shift key so that the selection expands when arrow keys are pressed. The user pressed the down arrow, which should result in the 2nd half of the last line of text being selected in the current paragraph, as well as the first half of the first line of the next paragraph (assuming the next node is a paragraph, too).

Notice that this behavior involves a selection change within the current paragraph, as well as a selection expansion into the next paragraph. This is both an intra-node and inter-node change. If the stated contract says that either a node handles a command or it doesn't, then this situation can't be handled. Only if the paragraph lied, changed the selection, and then pretended that it didn't change the selection, causing the composer to take over and move to the next node, would this situation end up in the correct state.

There may be a more sophisticated contract that would allow for the counter-example to work, but the counter-example shows how a very simple operation can fail when applying simple delegation.

**CORRECTION:** This counter-example is only true in a situation where every node must maintain its individual selection range. In reality, the current implementation only maintains 2 selection properties: a base position and an extent position. In this scenario, the paragraph should ignore the command, then the composer should move the document extent down to the next node. This automatically implies that the remainder of the first paragraph is selected.

**Counter-example #2:** Consider a paragraph. The user presses `enter` within the paragraph. The meaning of this command is only understood by the paragraph, itself. But the resulting action requires the creation and insertion of a new node in the document. This can be accomplished by giving the `paragraph` access to manipulate the overall document, but if the idea is that we're dealing with an intra-node behavior, should that behavior be capable of causing inter-node side effects?

**Pro's:**
 * Easy to reason about what will happen.
 * Easy to test. All intra-node rules can be tested with just a single entity instead of an entire document.

**Con's:**
 * The rigid delegation structure could prove to be an issue. Can we truly represent selection and edit rules of arbitrary complexity?
 * Might be difficult to customize rules on a per-editor basis. If a rule is baked into a given entity, how can you turn it off?

### Priority list of actions
Structure the implementation such that all selection and edit rules sit in a single, priority list.

Some rules are entity-specific, while other rules apply to the overall document.

Each rule can take action, or not. Regardless of whether the rule takes action, the rule can instruct the composer to `continue execution` or `halt execution`.

A list of rules allow for document-wide rules and entity-specific rules to be interleaved in any order that results in the desired behavior. There may be some document-wide rules that need to validate first, followed by very specific rules like list item indentation, followed by semi-specific rules like text manipulation, followed lastly by any document-wide rules that should apply if no intra-node rules took action.

**Pro's:**
 * No structural limitations - make decisions in whatever order is necessary to achieve a behavior.
 * Easy to customize rules on a per-editor basis, include only the rules that your editor wants.

**Con's:**
 * Easy to make mistakes by ordering the rules incorrectly.
 * Difficult to reason about what might happen given a large number of rules with complicated internal decisions.
 * Many rules may repeat the same condition, like `if (node is TheNodeICareAbout)`, because all rules have equal opportunity to run.