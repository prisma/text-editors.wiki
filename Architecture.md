The first thing to realize is that this is not a React codebase. Sure, the export is a React component, but CodeMirror itself does not need a UI framework, it operates directly on the DOM (and you're supposed to as well).

React components are exported mostly so that it is easy to consume, but one can very easily also export Vue or Svelte components that wrap the editor as well.

Before we dive into the architecture, there's a bunch of terminology that needs to be discussed. I would also recommend reading the CodeMirror 6 [System Guide](https://codemirror.net/6/docs/guide/), although I will cover everything in that guide on this page.

There's a lot to take in, but CodeMirror 6 is a really well designed system, and by the time you finish reading this page, I hope you'll appreciate it as much as I do! Try not to get overwhelmed if you can help it!


