## Introduction

ERWT is a minimal boilerplate for writing Desktop Applications using [Electron](https://www.electronjs.org/), [React](https://reactjs.org/), [Webpack](https://webpack.js.org/) & [TypeScript](https://www.typescriptlang.org/). <br /> This project makes use of latest packages and configurations to serve the best environment for development.

You are welcome to this project, feel free to use or contribute!

<br />

<img src="https://raw.githubusercontent.com/codesbiome/electron-react-webpack-typescript-2022/master/assets/images/intro.png" />

------------------

## Requirements

* [NodeJS](https://nodejs.org/en/download/)
* [Yarn](https://www.npmjs.com/package/yarn) or [NPM](https://www.npmjs.com/) package manager


------------------

## Installation

To clone the ERWT boilerplate, you need to run following commands:

![status](https://img.shields.io/badge/ERWT-Master-blue.svg)

Master version of ERWT contains project files in separate context for main and renderer process, uses custom window, custom titlebar & menus.

```bash
git clone --recurse-submodules https://github.com/codesbiome/electron-react-webpack-typescript-2022
```

<div align="center">
    OR
</div>

![status](https://img.shields.io/badge/ERWT-Minimal-0a922a.svg)

Minimal version of ERWT contains very simple project files structure, no custom window, no custom titlebar & menus.

```bash
git clone -b minimal https://github.com/codesbiome/electron-react-webpack-typescript-2022
```

<br>

Install dependencies using [Yarn](https://www.npmjs.com/package/yarn) or [NPM](https://www.npmjs.com/) :

```bash
yarn install
```


------------------

## Features

- 📐 Custom Window & Titlebar with Menus
- 🌟 Electron
- 🌀 TypeScript
- ⚛️ React
- 🛶 LESS Loader
- 🎨 CSS Loader
- 📸 Image Loader
- 🆎 Font Loader
- 🧹 ESLint
- 📦 Electron Forge
- 🔱 Webpack & Configuration
- 🧩 Aliases for project paths
- 🔥 Hot Module Replacement (Live Reload)
- 🎁 Package Bundling (Distribution / Release)