- [babel-plugin-module-resolver](https://www.npmjs.com/package/babel-plugin-module-resolver) to avoid `../../../`
  recommended by [SO comment](http://stackoverflow.com/questions/37003898/react-native-how-to-import-project-root-directory#comment73042009_37857112)
  ```json
  [
    "module-resolver", {
      "alias": {
        "root": "./app"
      }
    }
  ]
   ```
  requires [eslint-plugin-import](https://github.com/benmosher/eslint-plugin-import) and [eslint-import-resolver-babel-module](https://github.com/tleunen/eslint-import-resolver-babel-module) for use with eslint
- [babel-plugin-transform-export-extensions](https://www.npmjs.com/package/babel-plugin-transform-export-extensions) 
  recommended by [babel docs](http://babeljs.io/docs/plugins/transform-export-extensions/)
  Allows 
  ```js
  export * as ns from 'mod';
  export v from 'mod';
  export default from "./App.js"
  ```