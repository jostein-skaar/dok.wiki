La meg skrive det ned, så kanskje jeg husker det.

# TypeScript

## [tsconfig.json](https://www.typescriptlang.org/tsconfig)

- "files": [] - Liste med filer. Trenger egentlig bare "include" eller denne, men kan bruke begge.
- "include": [] - Filer og patterns som skal være med
- "exclude": [] - Filer og patterns fra include som skal ekskluderes
- "compilerOptions": {}
  - "target": ES2015/ES6 er et fint utgangspunkt
  - "rootDir":
  - "outDir":
  - "sourceMap": true: Trengs for debugging.
  - module:
    - CommonJS: Sannsynligvis det man ønsker for node-prosjekter. (Default hvis target er ES3 eller ES5.)
    - ES2015/ES6: Default dersom target er ES2015/ES6 eller nyere.
    - ES2020
    - ESNext: Betyr den høyeste versjonen som installert TypeScript-versjon støtter.
  - lib: []: Matcher det som står i "target". Kan endres hvis man for eksempel trenger DOM (windows, document, etc).

# NPM

- Fra NPM 7 vil peerDependencies automatisk installeres.

## [packages.json](https://docs.npmjs.com/cli/v7/configuring-npm/package-json)

- "files": []:
