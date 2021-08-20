The first thing to realize is that this is not a React codebase. Sure, the export is a React component, but CodeMirror itself does not need a UI framework, it operates directly on the DOM (and you're supposed to as well).

React components are exported mostly so that it is easy to consume, but one can very easily also export Vue or Svelte components that wrap the editor as well.

Before we dive into the architecture, there's a bunch of terminology that needs to be discussed. I would also recommend reading the CodeMirror 6 [System Guide](https://codemirror.net/6/docs/guide/), although I will cover everything relevant on this page.

There's a lot to take in, but CodeMirror 6 is a really well designed system, and by the time you finish reading this page, I hope you'll appreciate it as much as I do! Try not to get overwhelmed if you can help it!

---

### Terminology

- **CodeMirror 6**

  CodeMirror is a library to help build _code_ editors. CodeMirror 5 was extremely popular, and version 6 is a complete rewrite. If you've ever used CodeMirror (abbreviated as CM from now on) 5 before, forget everything you know. For the rest of this page, CM = CM6

- **Immutability**

  CM is built around the idea of immutability: any object, once created, cannot be changed. This might seem counter-intuituve at first, but immutability opens the door to some really nice-to-consume API design, as well as performance optimizations. The general idea is that you take the current value of the object & a changeset (a description of a set of changes), and you use these two things to generate a new object, instead of directly mutating the original object. (you'll see this in practice on the [Development](https://github.com/prisma/text-editors/wiki/Development) page.

- **EditorView**

  An `EditorView` is the top-most container that holds everything. It is also responsible for rendering what you see on your screen.

- **EditorState**

  At any point in time, the state fully describes all the data in the editor. This includes almost everything: the document, selection ranges, extensions, decorations, and a ton more stuff. We'll work with this extensively on the [Development](https://github.com/prisma/text-editors/wiki/Development) page. The editor state is immutable.

- **Document**

  This is a representation of the "value" of the editor at any given point in time, aka the text you see on the screen. The text is not stored directly as a string, but rather as a data structure that makes operating on the content more efficient. You'll never _need_ to know what this data structure actually is, but just know that if you log the document, you won't see the current value.

- **State Fields**

  A state field is a part of the state that holds a value. The state is built out of multiple state fields.

- **Transactions**

  Changes to the editor state are made via transactions. Since the editor state is immutable, a transaction is a changeset: a description of a change that is combined with an existing state to produce new state. For example, every time you type a character into the editor, a transaction is dispatched, that produces new state from the old state.

- **EditorSelection**

  This represents "selections" within the editor, aka the thing that happens when you drag your mouse across some text on a website. You'll also see these called selection ranges. There might be multiple selections in an `EditorState` (in case of multiple cursors), and a single cursor is treated as an empty selection.

- **Extension**

  Anything that adds functionality to the editor is an extension. A major change in CM6 is that the base editor is very lean, and almost everything is an extension: syntax highlighting, themes, code folding, linting, everything adds functionality to the core editor.

- **Facets**

  A `Facet` is a slot in the state for configuration. Multiple extensions can provide a value for a facet, and the facet is respsonsible for accumulating all these values into one. A common usage for this would be tab size. If two different extensions are loaded and they both want a different tab size, they'll provide different values of the tab size to the `EditorState.tabSize` facet, and the facet will consolidate the two values into one. How it does that is up to the facet. In this case, for example, it might want to choose the larger value. An extension can create an expose facets when it is defined. It can be a little tricky to understand its utility without looking at an example usage, so don't despair.

- **Decorations**

  A decoration is anything that is drawn into the editor that isn't the document itself. So, line numbers, the green bar for Prisma queries, tooltips, are all decorations. Even syntax highlighting is done with decorations. There are 4 kinds of decorations, which you can read about [here](https://codemirror.net/6/examples/decoration/). An extension can define decorations it wants to draw when it is defined.

----

### Architecture

Now that you know basic terminology, we can take a look at the editors' architecture.

Every editor starts by creating an `EditorView`. This takes in an initial value for the `EditorState` (among other things). An `EditorState`, in turn, takes in an initial value of the `Document`, and an array of extensions. You need all this to be able to create a simple editor.

Extensions are at the heart of all functionality. The core editor (without any extensions) is basically just a textarea.
An extension is anything that adds functionality to the editor. This can be something as simple as a theme that changes the background color of the editor, to something as big as support for a custom language (like Javascript).

A lot of things can be coerced (implicitly type-casted) into an extension, keep that in mind so you don't get confused when you look at the code. Even an array of extensions can be coerced into a single extension. This means one extension can be built out of many other extensions. This is a very common pattern. You'll see that our Prisma Query extension is built out of multiple extensions, all of which provide one kind of functionality: https://github.com/prisma/text-editors/blob/main/src/extensions/prisma-query/index.ts

In this codebase, I've bundled up all functionality into 6 extensions, which are applied to the 4 different kinds of editors that we expose (Typescript / JSON / SQL / Prisma Schema).