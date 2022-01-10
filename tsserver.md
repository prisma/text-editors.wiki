`tsserver` is TypeScript's LSP server. It is maintained by the official TypeScript team at Microsoft.
It is worth repeating that since it is a language server, it does not care if it is consumed by VSCode / Vim or even another CLI tool.

`tsserver` is a very unique language server in that it is built to be able to run completely in the browser. This is how VSCode runs in your browser on StackBlitz etc., and also how Github Codespaces is a fully functional IDE right in your browser! VSCode also uses it under the hood of course, in an Electron context.

We can make use of this API as well, since it is not an obscure, closed-source implementation. The [@typescript/vfs](https://npmjs.com/@typescript/vfs) package is a wrapper around `tsserver` and is very well typed and documented. This is what we use to power our editor's completions, type information tooltips etc.

Read the documentation of the NPM package and our `typescript` extension to learn more about how this works.