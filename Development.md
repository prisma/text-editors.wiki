It is important to have read the [Architecture](https://github.com/prisma/text-editors/wiki/Architecture) & the [Development Workflow](https://github.com/prisma/text-editors/wiki/Development-Workflow) pages before diving into this. Additionally, it will help TREMENDOUSLY if you read through all the [Examples](https://codemirror.net/6/examples/) that the documentation website has put together. The examples are very carefully crafted to demo everything you'll need in this codebase, so it is 100% worth it to go through them, in my opinion.

### Development

All of the functionality of the editors is packaged up into 6 extensions that are applied across 4 editors. The correct way to start exploring the codebase is to start at the library entrypoint.

Start at the [React component](https://github.com/prisma/text-editors/blob/main/src/react/Editor.tsx). For the most part, it is a straight-forward wrapper around `TSEditor`, `JSONEditor`, `SQLEditor` & `PrismaSchemaEditor`. The main responsibility of this React component is to make sure that props provided to it are always reflected in the CM editor. Since the CM editor isn't a React component itself, it has its own render loop that does not react to the React component's props / state.

Lets start investigating one of the CM editors by looking at a simple one first: the [SQL Editor](https://github.com/prisma/text-editors/blob/main/src/editor/sql-editor.ts). You will see that it is pretty straight-forward as well. We initialize an `EditorView` in the `constructor`, which contains `EditorState`, which is initialized with a `doc` (short for Document), and a bunch of extensions.

You'll see that some of these extensions are directly imported from a `@codemirror/*` package, and some are custom extensions. But if you investigate the custom extensions I use in this editor, you'll realize that the `appearance`, `behaviour` & `keymap` extensions aren't exacly "custom" either. All they do is bundle a bunch of extension together so that I don't have to add all the individual ones all the time. Remember that an array of extensions is an extension as well.

---

### Extensions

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