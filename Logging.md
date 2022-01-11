There's a simple logging library built into the codebase (https://github.com/prisma/text-editors/blob/main/src/logger.ts)

The idea is that every component that needs a logger uses this function to create one with a few settings that they can control. An example is here: https://github.com/prisma/text-editors/blob/main/src/extensions/typescript/log.ts

This makes every component have a distinct-colored logs that makes them easy to track. All logs are also collapsed by default, so you can also log large amounts of data without clogging your DevTools Console