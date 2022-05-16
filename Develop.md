## Prepare

### Knowledge

Before participating in development, you need to learn React, Material-UI and Redux by yourself.

At the same time, you need to ensure that your code follows ESLint rules, ECMA Script 2016 specification, and TypeScript constraints.

* React: <https://reactjs.org>
* Material-UI: <https://mui.com>
* Redux: <https://redux.js.org>
* Redux Toolkit: <https://redux-toolkit.js.org>

### Node.js

Our program is based on the React JS framework and uses NPM for dependency management, so you need to install Node.js and NPM in your local development environment.

You just need to go to <https://nodejs.org>, download the latest LTS version, install it and add it to the `$Path` environment variable.

After this run the following command to test if the local environment is OK:

```bash
node -v
npm -v
```
### GitHub

Since our program is hosted on GitHub, you will also need to configure your own Git and connect it to your GitHub account.

After confirmation, [fork](https://github.com/fuckur-mom/home/fork) our repository to your own account.

## Start to develop

Efficient development and good code quality are inseparable from a good editor. 

I recommend the WebStorm editor to you, it has comprehensive parsing and testing features to ensure your syntax and code quality meet our requirements.

Our minimum requirement is that WebStorm cannot have excessive warnings after development is over.

And, please use Prettier for code formatting.

More rules make it depend on the situation.

## Commit and Pull Request

We have stricter regulations on Commit Log. The format is as follows:

```
[type]: [major changes description]

* [Detail]
* [Detail]
...
```

For example：

```
Feat: Provides a proof of the grand unified theory.
```

Type can choose from the following:

* **Feat** (For major updates or features)
* **Fix** (For fixing bugs)
* **Chore** (For optimizations, updates but no significant changes)
* **Refactor** (For component refactoring, with optimizations but no obvious features)
* **Doc** (For document updates, minor changes to the document and minor changes to page text)
* **Test** (For adding or changing test cases)
