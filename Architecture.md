Now that you know basic terminology, we can take a look at the editors' architecture.

Every editor starts by creating an `EditorView`. This takes in an initial value for the `EditorState` (among other things). An `EditorState`, in turn, takes in an initial value of the `Document`, and an array of extensions. You need all this to be able to create a simple editor.

Extensions are at the heart of all functionality. The core editor (without any extensions) is basically just a textarea.
An extension is anything that adds functionality to the editor. This can be something as simple as a theme that changes the background color of the editor, to something as big as support for a custom language (like Javascript).

A lot of things can be coerced (implicitly type-casted) into an extension, keep that in mind so you don't get confused when you look at the code. Even an array of extensions can be coerced into a single extension. This means one extension can be built out of many other extensions. This is a very common pattern. You'll see that our Prisma Query extension is built out of multiple extensions, all of which provide one kind of functionality: https://github.com/prisma/text-editors/blob/main/src/extensions/prisma-query/index.ts

In this codebase, I've bundled up all functionality into 6 extensions, which are applied to the 4 different kinds of editors that we expose (Typescript / JSON / SQL / Prisma Schema).