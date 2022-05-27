> Speaker: [Matej Polak](https://github.com/matejpolak/)

## Resources

- [Pull Request](https://github.com/strvcom/frontend-academy-2022/pull/2)
- [Recording](https://drive.google.com/file/d/16lRtUUawNtyp2fP9LynP-Yof604WpUlh/view?usp=sharing) (Gdrive)
- [Slides](https://docs.google.com/presentation/d/1tmaJLQbxUNVj0rwTTXxO1RucKY_GfcACxAaoLGBViKw/edit?usp=sharing) (Google Slides)
- [Slides](https://drive.google.com/file/d/1_WpIyQNr57V2fq6vJkgFNrLxvGcL7yXn/view?usp=sharing) (PDF)

***

## Coding Steps

### 1. [Next.js Cleanup](https://github.com/strvcom/frontend-academy-2022/pull/2/commits/130c0d8cf28bbd88a551a3b989aee9bda7673344)

- Removal of `pages/api/hello`, `public/vercel.svg`, `styles/Home.modules.css`, and placeholder code in `pages/index`
- `git commit -m 'refactor: next.js bootstrap cleanup'`

### 2. [src/](https://github.com/strvcom/frontend-academy-2022/pull/2/commits/405dbce50a8957e0acbb177c610047d8ac034204)

- Create `src/` and move all the app related files into it
- `git commit -m 'refactor: moved app related code into src/ dir'`

### 3. [features/ and simple navigation](https://github.com/strvcom/frontend-academy-2022/pull/2/commits/7fd95e189da9ce680ac0f62562d26ccb8f777a41)

- Add `features/` with following structure
```
- features/
  - events/
    - pages/
      - CreateEventPage/
        - index.jsx
      - DashboardPage/
        - index.jsx
  - login/
    - pages/
      - LoginPage/
        - index.jsx
```
- Implement all these pages into Next.js routing (`src/pages/`)
- `git commit -m 'feat: added features dir and implemented navigation'`

### 4. [Path aliases](https://github.com/strvcom/frontend-academy-2022/pull/2/commits/53698148d861937483a902556f2be3d63a6d2126)

- Configure `~/*` path alias in `tsconfig.json`
- Update nested imports in `src/pages/` to use the new alias
- `git commit -m 'refactor: add path aliases'`

### 5. [Header and Layout (common components and component parts demonstation)](https://github.com/strvcom/frontend-academy-2022/pull/2/commits/ef120c70427e9e1ac9159387356e6eb953aaf717)

- Create `constants/` to specify `Routes` enum (to be used in `<Header />`)
- Create `<Header />` and `<Layout />` and its flavor `<DefaultLayout />`
- Use all these in all previously created pages
- `git commit -m 'feat: created and implemented Header and Layout components'`

### 6. [Theme](https://github.com/strvcom/frontend-academy-2022/pull/2/commits/060be8cd803d9f69229116f2245d47f84152d167)

- Create `theme/` dir with example `palette.ts` and `colors.ts`
- Move `globals.css` from `styles` to `theme`
- `git commit -m 'feat: added theme dir with example palette and colors'`

### 7. [Example utility](https://github.com/strvcom/frontend-academy-2022/pull/2/commits/b01d1f8727e51144af3b8c1d7883db6a1760efb4)

- create `utils/`
- create example `example.ts` with exported `getExampleValue: () => number`
- `git commit -m 'feat: added example utility'`

### 8. [Example hook](https://github.com/strvcom/frontend-academy-2022/pull/2/commits/7a819fb7849d96ee2a15f6e58caf042333a8ef0b)

- create `hooks/`
- create example `useExampleValue.ts` with exported `useExampleValue: () => {exampleValue: number, setExampleValue: (newValue: number) => void}`
- `git commit -m 'feat: added example hook'`

### 9. Re-organize codebase into features:

- [UI](https://github.com/strvcom/frontend-academy-2022/pull/2/commits/8c7fd34ce66bee33c62949922ac3d8669457a6bd)
- [Core](https://github.com/strvcom/frontend-academy-2022/pull/2/commits/fd047d83717050c284f04f2432f64184433d38c7)
