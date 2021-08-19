### Dependencies

We use `yarn` for package management. After cloning the respository, you'll want to first install dependencies:

```
yarn
```

All dependency versions are pinned. If you add a new dependency, make sure it is pinned as well.

### Development

To start a local development server that opens up a demo page, run:

```
yarn dev
```

You can then head over to `http://localhost:3000/demo/index.html` to view the demo page.

If you use VSCode, you can also use the `dev` VSCode task to start this development server.

### Code Style

We use Prettier to format code. You'll find the config in the library's `package.json`

If you use VSCode, code you type will be automatically formatted & imports will be sorted and pruned on file save.

### File structure

j

### Committing

While it isn't enforced, it is recommended to use [semantic commit messages](https://www.conventionalcommits.org/en/v1.0.0/#summary)  whenever possible