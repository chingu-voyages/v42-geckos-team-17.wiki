# Welcome to the v42-geckos-team-17/Okane wiki!

## VS Code extensions you will need:
* [Headwind](https://marketplace.visualstudio.com/items?itemName=heybourn.headwind)
* [Tailwind Twin IntelliSense](https://marketplace.visualstudio.com/items?itemName=lightyen.tailwindcss-intellisense-twin)
* [Tailwind CSS IntelliSense](https://marketplace.visualstudio.com/items?itemName=bradlc.vscode-tailwindcss)
* [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)

## To run the project:
```
npm install
```
```
cd client
npm run dev
```

## Before the first commit run:
```
npm run prepare
```
❗️This is need to make husky work. Husky has pre-commit hooks that run eslint and prettier before commit is made. If eslint has no error it passes and commit is made and if eslint has any error it exits from commit.