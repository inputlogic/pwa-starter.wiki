By default, `pwa-starter` aliases 'react' to 'preact'. Much of the time this is enough to use 3rd party libraries built for React. However, there are cases where libraries use some features that are not bundled in the core Preact library. Mainly, `prop-types`.

You can view this PR (private) as an example of adding preact-compat and a 3rd party library to a pwa-starter based project: https://github.com/inputlogic/floorspace-html/pull/8/files

Here are the steps to setup `preact-compat`:

### Install `preact-compat`

`npm i --save --save-exact preact-compat`


### Alias `preact-compat`

Edit `config/base.js`. By default, the alias plugin will consist of:

```javascript
      react: pathResolve(
        __dirname,
        '../node_modules/preact/src/preact.js'
      )
```

We are going to replace that, so that `react` is aliases to preact-compat instead of just preact. And we will alias `react-dom`.

```javascript
alias({
      react: pathResolve(
        __dirname,
        '../node_modules/preact-compat/src/index.js'
      ),
      'react-dom': pathResolve(
        __dirname,
        '../node_modules/preact-compat/src/index.js'
      )
})
```

### Update `cjs` to include `prop-types`

The `cjs` (or CommonJS) plugin handles bundling libraries that follow the CommonJS pattern of import/exports: `module.exports = ...`. `prop-types` uses this syntax so we need to add it to our `cjs` plugin call in `config/base.js`:

Add `'node_modules/prop-types/**',` to the `include` array of the `cjs` plugin call.

You may also need to add your 3rd party library to the `cjs` plugin config. For example, if you were adding `react-responsive` you would add this line (in addition to the previously mentioned) to the `include` array:

```
'node_modules/react-responsive/**'
```

Now, your `cjs` config should look something like this:

```javascript
    cjs({
      exclude: [
        'node_modules/process-es6/**'
      ],
      include: [
        'node_modules/preact/**',
        'node_modules/preact-portal/**',
        'node_modules/prop-types/**',
        'node_modules/atom/**',
        'node_modules/react-responsive/**'
      ]
    }),
```

### Success!

From here, you should be able to use the 3rd party library:

```
import MediaQuery from 'react-responsive'
```