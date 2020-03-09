# `appFactory`

```ts
function appFactory(options?: AppFactoryOptions): App;
```

Function that returns a [Next.js custom App component](https://nextjs.org/docs/advanced-features/custom-app). Takes an optional argument where you can specify options to customize the output of the factory.

## `AppFactoryOptions`

```ts
interface AppFactoryOptions {
  stringResourcesPath?: string;
  Wrapper?: typeof React.ReactNode;
}
```

All fields are optional.

### `Head`

You can pass a [`Head`](https://nextjs.org/docs/api-reference/next/head) component here that will be included in every page.

### `Wrapper`

Any component that wraps its children. Here you can inject UI that persists across all the site's pages.

For example:

```jsx
import appFactory from "nextjs-global-app-state";

import { Fragment } from "react";
import Navbar from "./navbar";

function Wrapper({ children }) {
  return (
    <Fragment>
      <Navbar />
      {children}
    </Fragment>
  );
}

export default appFactory({ Wrapper });
```

### `properties`

An array of objects describing the global app state properties that the `appFactory` will implement into the [`App`](https://nextjs.org/docs/advanced-features/custom-app) component. Read the documentation for the [`GlobalAppStatePropertyParameters`](https://github.com/DanielGiljam/nextjs-global-app-state/wiki/GlobalAppStatePropertyParameters) (TypeScript) interface for what the objects should look like.
