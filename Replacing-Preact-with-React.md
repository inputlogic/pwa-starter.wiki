While replacing Preact with React isn't recommended, there could be some situation where it's necessary. Here is a quick guide on swapping them out.

Because Preact is [already aliased](config/base.js) to `react` and `react-dom` it's actually really simple:

1. Add React dependencies `npm i --save react react-dom`
2. Remove Preact `npm un --save preact`
3. Remove the Preact aliases in [`config/base.js`](config/base.js)
4. Add React and related libraries to the `cjs.include` array
```javascript
  'node_modules/react/**',
  'node_modules/react-dom/**',
  'node_modules/scheduler/**', 
```
5. Remove Preact settings in `.eslintrc.js`
```javascript
  // Delete this whole block
  settings: {
    react: {
      pragma: "h",
      version: "preact",
    },
  },
```
6. Update any file that imported `render` directly from `react`, as it now needs to be imported from `react-dom`
7. Remove these 3 aliases from the `moduleNameMapper` object in `jest.config.js`
```json
    '^react$': 'preact/compat',
    '^react-dom$': 'preact/compat',
    '^react-dom/test-utils$': 'preact/test-utils'
```