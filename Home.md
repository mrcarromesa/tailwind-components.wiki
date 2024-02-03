This project is a package from components styled, made with tailwind and react.

## Technologies

In this project are used the flow technologies:

- vite
- react
- tailwind
- typescript
- playwright
- storybook 

## How configure the vite to build a package with type definitions

- Flow the getting start with vite to start the project [vitejs](https://vitejs.dev/guide/)
- add the `vite-plugin-dts` package:

```shell
npm i vite-plugin-dts -D
```

- In this project were used the tailwind css utility, then, flow the documentation about this: [tailwind with vite](https://tailwindcss.com/docs/guides/vite)

- After all done we can make some adjustments in the vite.config.ts conforme this file [vite.config.ts](https://github.com/mrcarromesa/tailwind-components/blob/main/vite.config.ts)

- To generate the files from types definitions when make the build from project, is necessary add some configurations in tsconfig, but this is only needed in the build, then we can create a custom tsconfig file, like this: [tsconfig.build.json](https://github.com/mrcarromesa/tailwind-components/blob/main/tsconfig.build.json)

- After this, in vite.config.ts need add this config:

```ts
dts({
      exclude: ['**/*.stories.tsx'],
      tsconfigPath: './tsconfig.build.json', // <----- ADD THIS LINE
    }),
```

Create a `index.ts` file, in root from the project, then export the necessary components in this file, like this: [index.ts](https://github.com/mrcarromesa/tailwind-components/blob/main/index.ts)

Make some adjustment in `package.json` like this:

```json
"main": "dist/index.umd.js",
  "module": "dist/index.es.js",
  "types": "dist/index.d.ts",
  "exports": {
    ".": {
      "import": "./dist/index.es.js",
      "require": "./dist/index.umd.js",
      "types": "./dist/index.d.ts"
    },
    "./dist/style.css": "./dist/style.css"
  },
  "files": [
    "/dist"
  ],
  "publishConfig": {
    "access": "public"
  },
```

- To test the build we can run the command:

```
npm run build
```

---

## Storybook

To add the storybook in the project can flow these step-by-step: [storybook](https://storybook.js.org/docs/get-started/install)

After this, to add the tailwind styles in the storybook we can add the style import into the `.storybook/preview.ts` file:

```ts
import '../src/index.css';
```

like this: [preview.ts](https://github.com/mrcarromesa/tailwind-components/blob/main/.storybook/preview.ts)

---

## Playwright

To add the Playwright we can flow these steps [playwright](https://playwright.dev/docs/intro)

Make adjustments in the `playwright.config.ts` file is usefully, this way, we can await run the web server up before run the playwright tests:

```ts
 webServer: {
    ignoreHTTPSErrors: true,
    command: 'npm run build-storybook && npm run storybook:server',
    url: 'http://127.0.0.1:6006',
    reuseExistingServer: !process.env.CI,
  },
```

