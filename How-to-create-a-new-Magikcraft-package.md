To create an npm package that is compliant with the magikcraft MGK-006 specification for spell packages and mini-games:

Create a package using `npm init`.

To use the Magikcraft Intellisense:

* Use Visual Studio Code
* Make a new repo with a README and clone it locally - if you are making a minigame, call it `magikcraft-minigame-${name}`. If it's a spell package, call it what you like - but you'll get more discovery if you put `magikcraft` in the name somewhere.
* Do: `npm init`
* Do: `yarn install --dev magikcraft.io typescript@2.4 ts-jest jest husky`
* Do: `tsc --init`
* Edit `tsconfig.json` and:
    * Uncomment `types`, and make it: `types: ["magikcraft.io"]`
    * set `outDir` to `./dst` (create this directory)
    * set `rootDir` to `./src` (create this directory)
* Edit `package.json` and:
    * add this to `scripts`: `"precommit": "tsc -p tsconfig.json` 
    * set `main` to `dst/index.js`
    * set `test` to `"jest"`
    * add the following block:
```
  "jest": {
    "transform": {
      ".(ts|tsx)": "<rootDir>/node_modules/ts-jest/preprocessor.js"
    },
    "testRegex": "(/__tests__/.*|\\.(test|spec))\\.(ts|tsx|js)$",
    "moduleFileExtensions": [
      "ts",
      "tsx",
      "js"
    ]
  }
```

Husky and the precommit hook will build your code on commit. This is important because only the transpiled code can run in Magikcraft.

Now create `src/index.ts`

```
export const spells = {
    _default
};
```

Now create a `function _default()`. This is the entrypoint for a mini-game, or the default export for a spell package.

If you are making a package of spells, then export your other spells there. You might like to emit some kind of documentation from the default entrypoint in that case, via `magik.dixit`.  

