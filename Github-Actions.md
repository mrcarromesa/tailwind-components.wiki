With github actions is possible automate some process such as tests and deploy.

In this project we are with github actions:

- run the tests
- build the project
- bump of the version
- publish in the npm
- deploy in github pages a storybook docs

The workflows: [workflows](https://github.com/mrcarromesa/tailwind-components/tree/main/.github/workflows)

---

## Make bump of version

The workflow to publish package is:
- Create a new branch from the main
- Create a pull request to main branch
- Make merge to main branch

- create a release and tag
- when the tag is created, the github actions deploy is trigged
the a new package version is published with the version number from the tag name!

- To make the bump of version are these steps:

```yml
update_version:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Use Node.js
        uses: actions/setup-node@v2
        with:
          node-version: '18'
      - name: Install dependencies
        run: npm ci
      
      - name: Extract Tag Name
        id: extract_tag
        run: echo "TAG=${GITHUB_REF#refs/tags/}" >> $GITHUB_ENV
      
      - name: Echo Tag name
        run: |
          TAG=${{ env.TAG }}
          echo $TAG
          
      - name: Configure SSH
        run: |
          mkdir -p ~/.ssh
          echo "${{ secrets.TOKEN_GH }}" > ~/.ssh/id_rsa
          chmod 600 ~/.ssh/id_rsa
          ssh-keyscan github.com >> ~/.ssh/known_hosts
          git config --global user.email "github-actions@users.noreply.github.com"
          git config --global user.name "GitHub Actions"
      - name: set origin
        run: |
          git remote set-url origin ${{secrets.REPOSITORY}}

      - name: Set Version in package.json
        run: |
          TAG=${{ env.TAG }}
          VERSION=$(echo $TAG | sed 's/v//')
          echo "Updating package.json version to $VERSION"
          # Update package.json version
          jq ".version = \"$VERSION\"" package.json > tmp.json && mv tmp.json package.json

      - name: Commit and push
        run: |
          git add package.json
          git commit -m "Bump version to $(jq -r '.version' package.json) [skip ci]"
          git push origin HEAD:main
```

- To make the push of the package.json with the new version to main branch, before is necessary make somethings...

- Generate the pub and private certificate with the command:

```shell
ssh-keygen -t ed25519 -f ./ed25519 -C "email@emai.com"
```

In Settings from project Security > Deploy keys `settings/keys` add the value from `ed25519.pub`
After this, create the repository secret in Settings > Security > Secrets and variables > Actions, with value from private key. In this project was created with `TOKEN_GH` name.


----

## Publishing source for Github Pages site

- This documentation help to make this: [Publishing with a custom GitHub Actions workflow](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site#publishing-with-a-custom-github-actions-workflow)

- Basically make some configurations like this:

<img width="1234" alt="image" src="https://github.com/mrcarromesa/tailwind-components/assets/17169973/2015758f-dcac-4f7c-b348-9103fe136f66">

Choose the Static HTML and make some configurations, like this: [static.yml](https://github.com/mrcarromesa/tailwind-components/blob/main/.github/workflows/static.yml)

And when you make some merge in the main branch the action update the GitHub page with changes.


----

## Publishing in NPM

- To publish the package in npm we need create a Access Tokens, after this created, we need create a variable in github, with value from the npm token, the token starts with `npm_`, then in the github actions file we need add this:

```yml
publish:
    runs-on: ubuntu-latest
    needs: update_version
    steps:
      - uses: actions/checkout@v4
      # Setup .npmrc file to publish to npm
      - uses: actions/setup-node@v4
        with:
          node-version: '18'
          registry-url: 'https://registry.npmjs.org'
      - run: git pull origin main
      - run: npm ci
      - run: npm publish
        env:
          NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}
```
