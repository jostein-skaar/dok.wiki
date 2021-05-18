# GitHub Actions

## Bruk
- [Miljøvariabler](https://docs.github.com/en/actions/reference/environment-variables)

### Node.js-versjon:
Kan bruke setup-node og angi versjon som for eksempel '12', '12.x', eller '>=12.0.0'.
```
      - uses: actions/setup-node@v2
        with:
          node-version: '>=12.0.0'
```

Kan bruke en matrix-strategi slik at det lages flere bygg.

```
    runs-on: ubuntu-latest    
    strategy:
      matrix: # Tester ut å bruke både Node.js 12 og 14.
        node-version: [12.x, 14.x]
```

## Lage
- [Creating Actions](https://docs.github.com/en/actions/creating-actions/about-actions)
- [Toolkit for Node.js](https://github.com/actions/toolkit)

### [Create a JavaScript Action using TypeScript](https://github.com/actions/typescript-action)
- Bygger lokalt og ender opp med enten:
-- En enkelt index.js.fil, eller
-- JS-filer, node_modules og alt som trengs.

### [Versjonering](https://github.com/actions/toolkit/blob/master/docs/action-versioning.md)
```
git tag -fa v1 -m "Oppdaterer v1-taggen"
git push origin v1 --force
```