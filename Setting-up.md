1. Clone this repository: `git clone git@github.com:prisma/text-editors.git`

2. Install dependencies: `yarn`

3. In order to run the demo app, you'll need to set up a locally accessible Postgres database. *Tip*: on macOS, the easiest way to do this is https://postgresapp.com.

4. We'll use Prisma to set up your database. To do so, create a `.env` file in the `demo/prisma` directory with this content:
```
DB_URL="postgresql://siddhant@localhost:5432/query-console-demo" // Replace this with your URL
```
and run `yarn prisma migrate reset` from the `demo` directory. This will create all the right tables for the demo app to work correctly

5. Now, you can run `yarn dev` to start development.