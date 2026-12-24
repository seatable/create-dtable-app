# create-dtable-app

[English](./README.md)

`create-dtable-app` 是用于创建 SeaTable React 应用的命令行脚手架。它将 [`seatable-app-template`](https://github.com/seatable/seatable-app-template) 仓库克隆到新目录，移除模板的 Git 历史，再初始化独立的 Git 仓库并创建首次提交。

## 环境要求

- Node.js 和 npm。
- Git，并配置用于首次提交的用户名和邮箱。
- 能够访问 npm registry 和 GitHub。

## 创建应用

```sh
npm install -g create-dtable-app
create-dtable-app init my-seatable-app
```

CLI 会在当前目录下创建 `my-seatable-app/`。请使用当前目录中尚未占用的名称。

也可以通过 npx 直接运行。

```sh
npx create-dtable-app init my-seatable-app
```

运行 `create-dtable-app --help` 查看用法，运行 `create-dtable-app --version` 查看已安装的版本。

## 开发生成的应用

项目创建后，进入项目目录，安装依赖并复制本地配置示例。

```sh
cd my-seatable-app
npm ci
cp src/setting.local.dist.js src/setting.local.js
```

根据你的 SeaTable 环境和应用实例填写 `src/setting.local.js`，然后启动开发服务器。

```sh
npm start
```

模板的应用组件位于 `src/app.js`，示例页面位于 `src/pages/`。运行 `npm run build` 将构建产物输出到 `build/`。SeaTable 配置和集成步骤见[模板 README](https://github.com/seatable/seatable-app-template#readme)。
