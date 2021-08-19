The first thing to realize is that this is not a React codebase. Sure, the export is a React component, but CodeMirror itself does not need a UI framework, it operates directly on the DOM (and you're supposed to as well).

React components are exported mostly so that it is easy to consume, but one can very easily also export Vue or Svelte components that wrap the editor as well.

Before we dive into the architecture, there's a bunch of terminology that needs to be discussed. I would also recommend reading the CodeMirror 6 [System Guide](https://codemirror.net/6/docs/guide/), although I will cover everything in that guide on this page.

There's a lot to take in, but CodeMirror 6 is a really well designed system, and by the time you finish reading this page, I hope you'll appreciate it as much as I do! Try not to get overwhelmed if you can help it!

### Terminology

- **CodeMirror 6**

  CodeMirror is a library to help build _code_ editors. CodeMirror 5 was extremely popular, and version 6 is a complete rewrite. If you've ever used CodeMirror (abbreviated as CM from now on) 5 before, forget everything you know. For the rest of this page, CM = CM6

- **Immutability**

  CM is built around the idea of immutability: any object, once created, cannot be changed. This might seem counter-intuituve at first, but immutability opens the door to some really nice-to-consume API design, as well as performance optimizations. The general idea is that you take the current value of the object & a changeset (a description of a set of changes), and you use these two things to generate a new object, instead of directly mutating the original object. (you'll see this in practice on the [Development](https://github.com/prisma/text-editors/wiki/Development) page.

- **EditorView**

  An `EditorView` is the top-most container that holds everything. It is also responsible for rendering what you see on your screen.

- **EditorState**

  At any point in time, the state fully describes all the data in the editor. This includes almost everything: the document, selection ranges, extensions, decorations, and a ton more stuff. We'll work with this extensively on the [Development](https://github.com/prisma/text-editors/wiki/Development) page.

- **Document**

  This is a representation of the "value" of the editor at any given point in time, aka the text you see on the screen. The text is not stored directly as a string, but rather as a data structure that makes operating on the content more efficient. You'll never _need_ to know what this data structure actually is, but just know that if you log the document, you won't see the current value.

- **EditorSelection**

  This represents "selections" within the editor, aka the thing that happens when you drag your mouse across some text on a website.

