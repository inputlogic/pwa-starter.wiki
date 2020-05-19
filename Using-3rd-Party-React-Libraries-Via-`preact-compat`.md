By default, `pwa-starter` aliases 'react' to 'preact/compat'.

### Update CommonJS config

The `cjs` (or CommonJS) plugin handles bundling libraries that follow the CommonJS pattern of import/exports: `module.exports = ...`.

You may need to add your 3rd party library to the `cjs` plugin config. For example, if you were adding `react-responsive` you would add this line to the `include` array within `config/base.js`:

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