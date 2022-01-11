### `src` directory

All of the functionality of the editors is packaged up into 6 extensions that are applied across 4 editors. The correct way to start exploring the codebase is to start at the library entrypoint.

Start at the [React component](https://github.com/prisma/text-editors/blob/main/src/react/Editor.tsx). For the most part, it is a straight-forward wrapper around `TSEditor`, `JSONEditor`, `SQLEditor` & `PrismaSchemaEditor`. The main responsibility of this React component is to make sure that props provided to it are always reflected in the CM (CodeMirror) editor. Since the CM editor isn't a React component itself, it has its own render loop that does not react to the React component's props / state.

Lets start investigating one of the CM editors by looking at a simple one first: the [SQL Editor](https://github.com/prisma/text-editors/blob/main/src/editor/sql-editor.ts). You will see that it is pretty straight-forward as well. We initialize an `EditorView` in the `constructor`, which contains `EditorState`, which is initialized with a `doc` (short for Document), and a bunch of extensions.

You'll see that some of these extensions are directly imported from a `@codemirror/*` package, and some are custom extensions. But if you investigate the custom extensions I use in this editor, you'll realize that the `appearance`, `behaviour` & `keymap` extensions aren't exacly "custom" either. All they do is bundle a bunch of extension together so that I don't have to add all the individual ones all the time. Remember that an array of extensions is an extension as well.

### `demo` directory

Read [The Demo App](./Demo-app)


### `scripts` directory

Read [Build Scripts](./Build-Scripts)


### `tests` directory

Read [Testing](./Testing)