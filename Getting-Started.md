Welcome to the **PWA-Starter** getting started guide!

This guide assumes you are familiar with NodeJS and React.

If you have questions about anything related to **PWA-Starter**, feel free to open an [issue](https://github.com/inputlogic/pwa-starter/issues).

### Contents

- [Setup](#setup)
- [Folder Structure](#folder-structure)
- [Routing](#routing)
- [State Management](#state-management)
- [Data Fetching](#data-fetching)
- [CSS Styles](#css-styles)
- [Deployment](#deploying)
- [Cookbook](#cookbook)

## Setup

**PWA-starter** is a [template repository](https://github.blog/2019-06-06-generate-new-repositories-with-repository-templates/). We recommend visiting the following URL to generate your repo from the `pwa-starter` template and then cloning your new repo.

[https://github.com/inputlogic/pwa-starter/generate](https://github.com/inputlogic/pwa-starter/generate)

Once you've generated your repo, clone it, and then simply run:

```bash
npm install
# then
npm start
```

Visit `http://localhost:5000` to view your application.


## Folder Structure

The folder structure of **PWA-Starter** is pretty straightforward. The major structural concept to understand is the `apps/` folders.

- `src/`
  - `consts.js` constant values that will not change during the lifecycle of your app
  - `index.js` the starting point of your app
  - `routes.js` define all of your app routes as well as any API routes
- `src/apps/` Break out your application logic into separate apps, à la Django. More details below.
- `src/assets/` Static assets, such as html, images, fonts, etc.
- `src/elements/` General purpose React Components that are not coupled to an _app_
- `src/store/` Files related to setting up the global store. More details below.
- `src/styles/` General styles setup. More details on styling below.
- `src/util/` Little helper functions.

### The `apps/` Folder

This is where we organize project specific code into logical groupings. Each app will need to export a Component and `{routes}` Object. Inside an _app_ folder you can manage your files how you like. For example, each _page_ could be it's own folder in the _app_ folder like our example `main` app: https://github.com/inputlogic/pwa-starter/tree/master/src/apps/main

Or, you could have screens, elements, modals folder. Or, you could keep it flat with some folders, like our `auth` app: https://github.com/inputlogic/pwa-starter/tree/master/src/apps/auth

The **only** requirement for an _app_ is for the `index.js` file to export a Component to render and a `routes` object. The [included `marketing` app](https://github.com/inputlogic/pwa-starter/blob/master/src/apps/marketing/index.js) is a good basic example.

```javascript
// More details on routing below
export const routes = {
  home: {
    path: url('home'),
    component: Home
  }
}

export function MarketingApp () {
  return (
    <Fragment>
      <Router routes={routes} />
      <MarketingFooter />
    </Fragment>
  )
}
```

The Component exported by your app should include a `<Router />` instance with the local routes object passed in.

## Routing

Routing is based on the [`@app-elements/router`](https://www.npmjs.com/package/@app-elements/router). Routes are _statically_ defined. That is, defined outside of the React render tree, which would by _dynamically_ defined.

The details of routing are covered in the [Router docs](https://www.npmjs.com/package/@app-elements/router#usage).

## State Management

By default, **PWA-Starter** is setup with [atom](staydecent/atom), a Redux-inspired state library.