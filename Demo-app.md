![Demo app screenshot](https://github.com/prisma/text-editors/raw/main/wiki/demo-app.png)

The demo app is a standalone React app that consumes this library. It resides in the `demo` directory, and it renders two editors: a TypeScript Editor, and a (readonly) JSON editor. It is supposed to be a simplified version of the [Prisma Data Platform](https://cloud.prisma.io)'s Query Console. It allows you write Prisma Client queries on the left, and renders the response of the query as JSON on the right.

We do not rely on monorepos to make this happen. The demo app simply `import`s files from the `src` directory. This keeps out a ton of complexity that comes with monorepos.

The demo app is used during development. It is also deployed to Vercel, and serves as, well, a demo of the capabilities of this library.

## API Endpoints

The demo app only has a single API endpoint. The `/run` endpoint contains a very simple implementation of running a Prisma Query. The idea is that the frontend sends over the query to be run, and the backend runs this query against a database it has access to. During development, this database may be a local one. The demo deployment naturally gives full access to everyone to modify the database, but this is not a problem because it does not contain sensitive information, and can be reset if things get too chaotic.

## Deployment

The demo app is deployed to Vercel, under the `prisma-adp` team. All merges to `main` will trigger a new production deployment. All PRs get preview deployments.