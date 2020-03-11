```ts
function appFactory(options?: AppFactoryOptions): App;
```

Function that returns a [Next.js custom App component][`app`]. Takes an optional argument where you can specify options to customize the output of the factory.

### `AppFactoryOptions`

```ts
interface AppFactoryOptions {
  Head?: ReactNode;
  Wrapper?: (props: { children: ReactNode }) => JSX.Element;
  getInitialProps?: (appContext: AppContext) => Promise<AppInitialProps>;
  properties?: GlobalAppStatePropertyParameters[];
}
```

All fields are optional.

#### `Head`

You can pass a [`Head`] component here that will be included in every page.

#### `Wrapper`

Any component that wraps its children. Here you can inject UI that persists across all the site's pages.

##### Example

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

#### `getInitialProps`

A [`getInitialProps`] function for the [`App`] component.

#### `properties`

An array of objects describing the global app state properties that [`appFactory`] will implement into the [`App`] component. Read the documentation for [`GlobalAppStatePropertyParameters`] for more what the objects should look like.

[`appfactory`]: #appFactory
[`globalappstatepropertyparameters`]: https://github.com/DanielGiljam/nextjs-global-app-state/wiki/GlobalAppStatePropertyParameters
[`app`]: https://nextjs.org/docs/advanced-features/custom-app
[`head`]: https://nextjs.org/docs/api-reference/next/head
[`getinitialprops`]: https://nextjs.org/docs/api-reference/data-fetching/getInitialProps
