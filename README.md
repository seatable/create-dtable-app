# create-dtable-app

[简体中文](./README.zh-CN.md)

`create-dtable-app` is a command-line tool for scaffolding React apps for SeaTable. It clones the [`seatable-app-template`](https://github.com/seatable/seatable-app-template) repository into a new directory, removes the template's Git history, and creates a fresh Git repository with an initial commit.

## Requirements

- Node.js and npm.
- Git with an author name and email configured for the initial commit.
- Network access to the npm registry and GitHub.

## Create an app

```sh
npm install -g create-dtable-app
create-dtable-app init my-seatable-app
```

The CLI creates `my-seatable-app/` in the current directory. Choose an available directory name.

You can also run the CLI directly with npx.

```sh
npx create-dtable-app init my-seatable-app
```

Run `create-dtable-app --help` for usage and `create-dtable-app --version` to check the installed version.

## Work on the generated app

After scaffolding, enter the project directory, install its dependencies, and copy the local settings example.

```sh
cd my-seatable-app
npm ci
cp src/setting.local.dist.js src/setting.local.js
```

Fill in `src/setting.local.js` with the settings for your SeaTable environment and app instance, then start the development server.

```sh
npm start
```

The template's application component is in `src/app.js`, with an example page under `src/pages/`. Run `npm run build` to build the app into `build/`. See the [template README](https://github.com/seatable/seatable-app-template#readme) for SeaTable configuration and integration.
