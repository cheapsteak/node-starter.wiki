- [babel-plugin-module-resolver](https://www.npmjs.com/package/babel-plugin-module-resolver) to avoid `../../../`
  ```
  [
    "module-resolver", {
      "~": ["./app"]
    }
  ]
   ```
  requires [eslint-plugin-import](https://github.com/benmosher/eslint-plugin-import) and [eslint-import-resolver-babel-module](https://github.com/tleunen/eslint-import-resolver-babel-module) for use with eslint
- [babel-plugin-transform-export-extensions](https://www.npmjs.com/package/babel-plugin-transform-export-extensions) - [recommended by](http://babeljs.io/docs/plugins/transform-export-extensions/)