# Avoiding `TextInputClient`

`TextInputClient` is the interface between Flutter's standard text input controls and the underlying iOS and Android platforms. This interface exists to allow the mobile platform to auto-correct text and make other adjustments. This behavior may also exist on desktop, but it's much more prevalent in mobile.

Super Editor is currently aimed at desktop and web environments. Given that `TextInputClient` is primarily focused on mobile, and implementing `TextInputClient` is non-trivial, Super Editor is avoiding `TextInputClient` for early releases. A `RawKeyboardListener` is used instead. Every keystroke is handled explicitly.

# Creating a custom selectable text widget

Super Editor provides its own implementation of a selectable text widget based on the following analysis:
https://github.com/superlistapp/rich_text_editor/wiki/RESEARCH:-Can-we-use-existing-widgets%3F
