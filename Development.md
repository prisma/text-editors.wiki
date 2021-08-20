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

- **appearance**

  The [appearance(https://github.com/prisma/text-editors/blob/main/src/extensions/appearance/index.ts) extension bundles up a bunch of extensions that relate to how an editor looks 