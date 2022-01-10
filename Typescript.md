This page is not about the Typescript you write, but rather the Typescript Compiler API that we use extensively.

### Intellisense

Ever wonder how there's thousands of different IDEs with support for thousands of different ways to write plugins for them, and thousands of programming laguages to support? If one were to "add support" for a language in an IDE, that support would probably not be very reusable. For example, adding support for Javascript in Sublime is probably very different from adding support for Javascript in Atom. But at the end of the day, the intellisense (autocomplete, jump-to-definition, hover tooltips) pretty much remains the same across IDEs for a specific language. So ultimately, you're implementing all this logic multiple times, across IDEs per language.

To solve this, Microsoft came up with [Language Server Protocol](https://microsoft.github.io/language-server-protocol/), which is a way to split the Intellisense from IDE-specific logic. Essentially, you have a server that holds a copy of a file (along with the IDE), and knows how to do very specific stuff if you ask it. For example, you can ask it what kind of autocomplete items are possible on line 21, column 32 of a file. This server then returns with a bunch of completion items. This logic isn't tied to a specific IDE. It does not matter if you request completions on Sublime / VSCode / Atom, for the same, they will always be the same.

So LSPs essentially treat the IDE as a client. Then, "adding support" for a language can benefit from a lot of code sharing. These LSP servers can be written and maintained separately, and editor-specific things can be maintained separately.

To conclude, the way modern IDE Intellisense works is:

- You open up an IDE and it starts up an LSP server
- When you open a file in the IDE, the IDE tells the LSP server that this file was opened, and gives the server the file contents. The LSP server then stores this "view" of a file
- So essentially, there are two version of an open file, one that the IDE (LSP client) stores (and displays on screen), and another that the LSP server stores. These two versions MUST stay in sync so that intellisense works ocrrectly.
- When you change this file, the IDE tells the LSP server that the file has changed, and gives the LSP server the new file contents
- Now let's say you hover over a specific keyword in the IDE. The IDE takes the line & column number of the file your mouse cursor is at, and asks the LSP server for all the information it has about this line / column number. The LSP server responds with, let's say type information, and the IDE then displays this information. All this is extremely quick, so it feels instant to you.

This is exactly how our TS Editor also works.

### tsserver

At the heart of the TS API is `tsserver`, which is TypeScript's Language Server. tsserver is a very unique language server in that it is built to be able to run completely in the browser. This is how VSCode runs in your browser on StackBlitz etc., and also how Github Codespaces is a fully functional IDE right in your browser.

Anyway, we can make use of this API as well, it's not some obscure closed-source implementation. The [@typescript/vfs](https://npmjs.com/@typescript/vfs) package is a wrapper around tsserver and is very well typed and documented. This is what we use to power our editor's Intellisense.

Read the documentation of the NPM package and our `typescript` extension to learn more about how this works.