The first thing to realize is that this is not a React codebase. Sure, the export is a React component, but CodeMirror itself does not need a UI framework, it operates directly on the DOM (and you're supposed to as well).

React components are exported mostly so that it is easy to consume, but one can very easily also export Vue or Svelte components that wrap the editor as well.

Before we dive into the architecture, there's a bunch of terminology that needs to be discussed. I would also recommend reading the CodeMirror 6 [System Guide](https://codemirror.net/6/docs/guide/), although I will cover everything in that guide on this page.

There's a lot to take in, but CodeMirror 6 is a really well designed system, and by the time you finish reading this page, I hope you'll appreciate it as much as I do! Try not to get overwhelmed if you can help it!

### Terminology

- **CodeMirror 6**

  CodeMirror is a library to help build _code_ editors. CodeMirror 5 was extremely popular, and version 6 is a complete rewrite. If you've ever used CodeMirror (abbreviated as CM from now on) 5 before, forget everything you know. For the rest of this page, CM = CM6

- **Immutability**

  CM is built around the idea of immutability: any object once created, cannot be changed.

- **EditorView**

  An `EditorView` is the top-most container that holds everything. It is also responsible for rendering what you see on your screen.

- **EditorState**

  Stores editor state. This includes almost everything: the document, selection ranges, extensions, decorations, and a ton more stuff. We'll work with this extensively on the [Development]() page

