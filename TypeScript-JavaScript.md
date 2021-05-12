# TypeScript

## [tsconfig.json](https://www.typescriptlang.org/tsconfig)

- "files": [] - Liste med filer. Trenger egentlig bare "include" eller denne, men kan bruke begge.
- "include": [] - Filer og patterns som skal være med
- "exclude": [] - Filer og patterns fra include som skal ekskluderes
- "compilerOptions": {}
  - "target": ES2015/ES6 er et fint utgangspunkt
  - "rootDir": "src": Jeg bruker "src" her. Default er den lengste felles stien for ts-filer.
  - "outDir": "out": Jeg bruker "out" her. Default er side om side med ts-filene.
  - "sourceMap": true: Trengs for debugging.
  - module: Default via target er kanskje bra nok i mange tilfeller nå. Altså utelat hele feltet.
    - ESM ble fullt støttet fra Node.js 13.2.0. Tidligere kunne man bruke et flagg.
    - CommonJS: Sannsynligvis det man ønsker for node-prosjekter. Hvorfor? (Default hvis target er ES3 eller ES5.)
    - ES2015/ES6: Default dersom target er ES2015/ES6 eller nyere.
    - ES2020
    - ESNext: Betyr den høyeste versjonen som installert TypeScript-versjon støtter.
  - "moduleResolution": "node": Dette er det som gjelder nå. "classic" var standard for TypeScript tidligere, men er nå med kun for bakoverkompatibilitet [mer info](https://www.typescriptlang.org/docs/handbook/module-resolution.html).
  - lib: []: Matcher det som står i "target". Kan endres hvis man for eksempel trenger DOM (windows, document, etc).

Sjekk ut muligheter for å lage en base [tsconfig.json](https://github.com/sindresorhus/tsconfig/blob/main/tsconfig.json).

# [Node.js](https://nodejs.org/api/packages.html) og NPM
Node.js 13.2.0 kommer med full ESM-støtte. Node.js 12 støtter ESM via flagget --experimental-module.

Nyttig lesestoff rundt Node og ESM:
- [Pure ESM package](https://gist.github.com/sindresorhus/a39789f98801d908bbc7ff3ecc99d99c)
- [Get Ready For ESM](https://blog.sindresorhus.com/get-ready-for-esm-aa53530b3f77)
- [Node Modules at War: Why CommonJS and ES Modules Can’t Get Along](https://redfin.engineering/node-modules-at-war-why-commonjs-and-es-modules-cant-get-along-9617135eeca1)
- [Node.js/api/esm](https://nodejs.org/api/esm.html)
- [MDN: JavaScript modules](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules)
- Using ES Modules [del 1](https://gils-blog.tayar.org/posts/using-jsm-esm-in-nodejs-a-practical-guide-part-1/), [del 2](https://gils-blog.tayar.org/posts/using-jsm-esm-in-nodejs-a-practical-guide-part-2/), [del 3](https://gils-blog.tayar.org/posts/using-jsm-esm-in-nodejs-a-practical-guide-part-3/).


> Pure ESM: This has the benefit that it’s easier to set up. You just add "type": "module" to your package.json, require Node.js 12, update docs & code examples, and do a major release. - Sindre Sorhus 

## [packages.json](https://docs.npmjs.com/cli/v7/configuring-npm/package-json)

- "main": "": 
- "[exports](https://nodejs.org/api/packages.html#packages_exports)": Object | string | string[]: Kom med Node.js 12 som alternativ til "main".
- "private": true: Da blir den ikke publisert til npm.
- "files": []: Hvilke filer som skal være med når pakken installeres av noen. Default er ["*"], som betyr alle filer (unntatt hvis det er en .gitignore eller .npmignore). Noen filer er alltid med uansett (package.json, README.md, m.fl.) mens noen er alltid unntatt (.git, .npmrc, node_modules).
- "[scripts](https://docs.npmjs.com/cli/v7/using-npm/scripts)": {}: Noen nyttige:
  - "start": 
  - "test": 
  - "build": 
  - "prepare": Kjører blant annet i forbindelse med `npm publish`.


- "peerDependencies": []: Fra NPM 7 vil denne installeres automatisk.
- "devDependencies": []
- "dependencies": []
- "type": "module": Da sier vi at js-filer lastes som ESM.
- "engines": {"node": ">= 12"}: Da krever vi node 12 eller nyere.
