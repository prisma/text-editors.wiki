The first thing to realize is that this is not a React codebase. Sure, the export is a React component, but CodeMirror itself does not need a UI framework, it operates directly on the DOM (and you're supposed to as well).

React components are exported mostly so that it is easy to consume, but one can very easily also export Vue or Svelte components that wrap the editor as well.

Before we dive into the architecture, there's a bunch of terminology that needs to be discussed. I would also recommend reading the CodeMirror 6 [System Guide](https://codemirror.net/6/docs/guide/), although I will try to cover everything relevant on this page.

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

---

It will help TREMENDOUSLY if you read through all the [Examples](https://codemirror.net/6/examples/) that the documentation website has put together. The examples are very carefully crafted to demo everything you'll need in this codebase, so it is 100% worth it to go through them, in my opinion.

### File structure

All of the functionality of the editors is packaged up into 6 extensions that are applied across 4 editors. The correct way to start exploring the codebase is to start at the library entrypoint.

Start at the [React component](https://github.com/prisma/text-editors/blob/main/src/react/Editor.tsx). For the most part, it is a straight-forward wrapper around `TSEditor`, `JSONEditor`, `SQLEditor` & `PrismaSchemaEditor`. The main responsibility of this React component is to make sure that props provided to it are always reflected in the CM editor. Since the CM editor isn't a React component itself, it has its own render loop that does not react to the React component's props / state.

Lets start investigating one of the CM editors by looking at a simple one first: the [SQL Editor](https://github.com/prisma/text-editors/blob/main/src/editor/sql-editor.ts). You will see that it is pretty straight-forward as well. We initialize an `EditorView` in the `constructor`, which contains `EditorState`, which is initialized with a `doc` (short for Document), and a bunch of extensions.

You'll see that some of these extensions are directly imported from a `@codemirror/*` package, and some are custom extensions. But if you investigate the custom extensions I use in this editor, you'll realize that the `appearance`, `behaviour` & `keymap` extensions aren't exacly "custom" either. All they do is bundle a bunch of extension together so that I don't have to add all the individual ones all the time. Remember that an array of extensions is an extension as well.

---

### Custom Extensions

In general, all 6 extensions follow a very similar file structure. There is usually an export at the very bottom that is a function that returns an array of extensions. Try to read extension files from the bottom to top, starting at the `export`, and then jumping to the individual extensions that make it up.

Everything from CM is type-safe and lightly documented, so if you ever feel lost, open up the [Reference Manual](https://codemirror.net/6/docs/ref/), and read up on the thing that is confusing you.

It also does not make sense for me to explain all code in this document, you'll grasp things more quickly if you get your hands dirty and explore the code yourself.

- **appearance**

  The [appearance](https://github.com/prisma/text-editors/blob/main/src/extensions/appearance/index.ts) extension bundles up a bunch of extensions that relate to how an editor looks. This includes the editor dimensions, the editor theme & syntax highlighting colors (this is usually called just "highlighting" in CM6).

- **behaviour**

  The [behaviour](https://github.com/prisma/text-editors/blob/main/src/extensions/behaviour.ts) extension bundles up a bunch of extensions that control some common behaviour of all editors. "behaviour" is a very common word, so just think of this extension as containing everything that does not belong in any other extensions, and that is common to all 4 editors.

- **keymap**

  The [keymap](https://github.com/prisma/text-editors/blob/main/src/extensions/keymap.ts) extension packages up common keyboard shortcuts across the 4 kinds of editors.

- **change-callback**

  The [change-callback](https://github.com/prisma/text-editors/blob/main/src/extensions/change-callback.ts) extension is the first actual custom extension. The goal of this extension is to register a Facet that is a function, and then call that function every time content inside the `EditorState`, aka the `Document` changes its value. As you can imagine, this is used to implement the `onChange` callback prop of the React component. This is your first look at a facet, so if you didn't quite "get" it by reading docs, this should make it clear.

  Remember that a Facet is a slot in the state that anyone (any extension) can provide a value to. The facet takes all these values and generates a single value that ultimately ends up in the state. HOW this single value is generated is up to the facet. You provide a value for a facet by using the `of` function of a facet. So you'll see that in the export, I give the facet a value of a function that is passed to it. A Facet can be coerced into an extension, which is why just `OnChangeFacet.of(...)` is an extension itself.

  If you look at the facet definition next, you'll see how this facet is combining multiple values into a single one. For an onchange listener, probably a good way to "combine" multiple functions is to "chain" them, aka call all of them one after another, so that's what the Facet definition's `combine` function does.

  Next, lets go back to the export and look at the second extension, that actually uses this facet. You'll see that it registers an update listener on the EditorView (which, if you look closely, is ALSO a facet), and inside it, gets the actual value of the facet using the `state.facet(..)` function. Since the value of the facet is a function, is just calls it. The result is that any extension can now register an onChange listener, and it will be called any time the editor's document has changed.

- **typescript**

  The [typescript](https://github.com/prisma/text-editors/blob/main/src/extensions/typescript/index.ts) is responsible for all the Typescript Intellisense that you see in the editor. CM6 does not come with all of this, CM just comes with TS syntax highlighting. Everything else, the type-checking, the tooltips etc. are custom-built. This extension is a little too big to cover here, but make sure you read the [Typescript](https://github.com/prisma/text-editors/wiki/Typescript) Wiki page first before jumping into the code. The code has plenty of comments as well. Again, read from the bottom to the top of files, starting at the export.

- **prisma-query**

  The [prisma-query](https://github.com/prisma/text-editors/blob/main/src/extensions/prisma-query/index.ts) extension is responsible for everything you see that is specific to Prisma Queries in the TS Editor. This includes the green bar in the gutter next to "recognized" prisma queries, the run button in the gutter next to prisma queries, a custom `highlightStyle` that dims everything that isn't a prisma query, and keyboard shortcuts to run a prisma query. Again, this extension is best explored by reading code. The main `index.ts` file explains what components make up this extension.