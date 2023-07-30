## Requirements

* [Homebrew](https://brew.sh/)
* NVM: `brew install nvm`

## Start developing

Check out the code using the git client of your choice.

Navigate to your checked out repository:

```shell
cd gatsby-pcp/
```

Install Node (only required the first time):

```shell
nvm install
```

Switch to the correct Node.js version (any time other than the first time):

```shell
nvm use
```

Install dependencies:

```shell
npm ci
```

If you want Netlify CMS running to edit pages (probably not):

```shell
npx netlify-cms-proxy-server
```

Then start Gatsby (if running Netlify you'll need a new terminal window):

```shell
npm run develop
```

Your site is now running. You can...

* View your site at http://localhost:8000
* View Netlify at http://localhost:8000/admin
* View GraphiQL at http://localhost:8000/___graphql

## Documentation

- [Documentation](https://www.gatsbyjs.com/docs/)
- [Tutorials](https://www.gatsbyjs.com/tutorial/)
- [Guides](https://www.gatsbyjs.com/tutorial/)
- [API Reference](https://www.gatsbyjs.com/docs/api-reference/)
- [Plugin Library](https://www.gatsbyjs.com/plugins)
- [Cheat Sheet](https://www.gatsbyjs.com/docs/cheat-sheet/)
