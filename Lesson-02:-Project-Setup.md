> Speaker: [Lucas Constantino](https://github.com/lucasconstantino/)

## Resources

- [Pull Request](https://github.com/strvcom/frontend-academy-2022/pull/1)
- [Recording](https://drive.google.com/file/d/1U2ZFDH8xycbwAEWh_O5lQ-VRJLu63HzL/view?usp=sharing) (Gdrive; Was recorded separately, not during the live lesson.)
- [Slides](https://docs.google.com/presentation/d/1y_CUAnpLQ97KCFx8xKQRMd1pcFXPAl0ufhQRbatLIU0/edit?usp=sharing) (Google Slides)
- [Slides](https://drive.google.com/file/d/1bZ6Li4IoQHpdMp0AV1bsqpvqEo1bZFGE/view?usp=sharing) (PDF)

#### Other resources

- [SSR vs SSG in Next.js – a practical overview for CTOs and devs](https://tsh.io/blog/ssr-vs-ssg-in-nextjs/)

***

## Coding Steps

### 1. [Create Next App](https://github.com/strvcom/frontend-academy-2022/pull/1/commits/379f7b0f2a4f6aeab00c519db0511715cbe7b4b6)

- `npx create-next-app@latest --ts .`
- `git add .`
- `git commit -m 'chore: create-next-app'`

### 2. [ESLint](https://github.com/strvcom/frontend-academy-2022/pull/1/commits/814cd3ff529cd2928034b5c07004950fdcdea725)

- `yarn add --dev @strv/eslint-config-react @strv/eslint-config-typescript`
- Update `.eslintconfig`:
  ```json
  {
    "extends": [
      "next/core-web-vitals",
      "@strv/react",
      "@strv/typescript",
      "@strv/typescript/react"
    ],

    "parserOptions": {
      "project": "./tsconfig.json"
    }
  }
  ```
- `yarn lint` -> fails
- `yarn lint --fix` -> works
- `git commit -m 'chore: configured eslint'`

### 3. [Prettier](https://github.com/strvcom/frontend-academy-2022/pull/1/commits/35699ee7ed5ec961600cb05e354a488f50fd4a8d)

- `yarn add --dev prettier @strv/prettier-config`
- Add `.prettierrc`: `"@strv/prettier-config"`
- Add `.prettierignore`:
  ```
  # 3rd Party Code
  node_modules
  
  # Generated
  .next
  .vercel
  
  # Misc
  .idea
  ```
- Update `package.json`:
  ```json
  {
    "scripts": {
      "format": "prettier --check ."
    }
  }
  ```
- `git commit -m 'chore: configured prettier'`

### 4. [lint-staged](https://github.com/strvcom/frontend-academy-2022/pull/1/commits/00005a024a7970508427ceb5aace07b435c3a579)

- `yarn add --dev lint-staged`
- Add `.lintstagedrc`:
  ```json
  {
    "*.{js,ts,tsx}": [
      "eslint --fix",
      "prettier --write"
    ]
  }
  ```
- `git commit -m 'chore: configured lint-staged'`

### 5. [Husky](https://github.com/strvcom/frontend-academy-2022/pull/1/commits/22ce8f48e8774dbedf1381bb2fc02ffd553fe0d7)

- `yarn add --dev husky`
- `yarn husky install`
- `yarn husky add .husky/pre-commit "yarn lint-staged"`
- Update `package.json`:
  ```json
  {
    "scripts": {
      "prepare": "husky install"
    }
  }
  ```
- `git commit -m 'chore: configured husky'`
  ```

### 6. [Commit Linting](https://github.com/strvcom/frontend-academy-2022/pull/1/commits/576733d398552ddca6e4f444eca0a76d6c8cb0e9)

- `yarn add --dev @commitlint/cli @strv/commitlint-config`
- `yarn husky add .husky/commit-msg "yarn commitlint --edit $1"`
- Add file `.commitlintrc`:
  ```json
  {
    "extends": ["@strv/commitlint-config"]
  }
  ```
- `git commit -m 'chore: configured commitlint'`


### 8. [Readme](https://github.com/strvcom/frontend-academy-2022/pull/1/commits/418f0bafcc5ec974fb7b662df27223ba9cebeffd)

Create the contents of README.

### 9. Deployment

- Setup Vercel deployment.
- `npx vercel` <- will guide through whole deployment process
