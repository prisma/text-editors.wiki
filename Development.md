### Dependencies

We use `yarn` for package management. After cloning the respository, you'll want to first install dependencies:

```
yarn
```

All dependency versions are pinned. If you add a new dependency, make sure it is pinned as well. You can set a yarn config to make sure that happens by default by running: 

```
yarn config set save-prefix ""
```

---

### Development

To start a local development server that opens up a demo page, run:

```
yarn dev
```

You can then head over to `http://localhost:3000/demo/index.html` to view the demo page.

If you use VSCode, you can also use the `dev` VSCode task to start this development server.

---

### Code Style

We use Prettier to format code. You'll find the config in the library's `package.json`

If you use VSCode, code you type will be automatically formatted & imports will be sorted and pruned on file save.

---

### File structure

There are two main things in this repo: the `@prisma/text-editors` library itself, and a demo app (https://qc.prisma-adp.vercel.app), that is used to deploy a demo, as well as serve as a sandbox for development.

Everything inside the `src` folder belongs to the library, and everything inside the `demo` folder belongs to the demo app.

---

### Contributing

While it isn't enforced, it is recommended to use [semantic commit messages](https://www.conventionalcommits.org/en/v1.0.0/#summary) whenever possible. PRs are welcome, but please discuss changes before implementing them.