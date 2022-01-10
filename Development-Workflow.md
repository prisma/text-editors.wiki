Since the end product of this repository is a library, there's a demo project set up that we use for development. Running `yarn dev` will start this demo project in watch mode. If you're on VSCode, running the `dev` task also does the same thing (<kbd>Cmd</kbd><kbd>Shift</kbd><kbd>P</kbd> > `Tasks: Run task` > `dev`)

Once the development server starts, you can visit the demo entrypoint in a browser (`http://localhost:3000/demo/index.html`), and start working. If you're thinking about contributing, it will be immensely helpful to skip through this wiki.

## Code Style

We use Prettier to format code. You'll find the config in the library's `package.json`

If you use VSCode, code you type will be automatically formatted & imports will be sorted and pruned on file save.

## Dependencies

All dependency versions are pinned. If you add a new dependency, make sure it is pinned as well. You can set a yarn config to make sure that happens by default by running:

```
yarn config set save-prefix ""
```

## Contributing

If you're thinking about contributing, it will be immensely helpful to skip through this wiki.

While it isn't enforced, it is recommended to use [semantic commit messages](https://www.conventionalcommits.org/en/v1.0.0/#summary) whenever possible. PRs are welcome, but please discuss changes before implementing them.
