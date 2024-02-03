for let the commit message more pretty and only commit if the code lint, and test are checked before make a commit, we can run husky in pre-commit.

To make this we can flow this documentation: [commitlint with husky](https://commitlint.js.org/#/guides-local-setup?id=add-hook):

![image](https://github.com/mrcarromesa/tailwind-components/assets/17169973/2508b35a-6439-4767-bf87-b3bd09370d0c)

To execute the test, lint and type check we can create the file `.husky/pre-commit` with this:

```
npm run lint && npm run type-check && npm run playwright
```

- Add this script in `package.json` with this:

```
"prepare": "husky && npm run build",
```

** If happen the `Error [ERR_REQUIRE_ESM]` error, is need remove the `"type": "module"` from the `package.json`