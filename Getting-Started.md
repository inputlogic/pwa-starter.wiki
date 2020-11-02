Welcome to the **PWA-Starter** getting started guide!

This guide assumes you are familiar with NodeJS and React.

If you have questions about anything related to **PWA-Starter**, feel free to open an [issue](https://github.com/inputlogic/pwa-starter/issues).

### Contents

- [Setup](#setup)
- [Apps](#apps)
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


## Apps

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
