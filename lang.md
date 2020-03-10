```ts
function lang(options: LangOptions): GlobalAppStatePropertyParameters;
```

A ready-made global app state property which constitutes in a minimal yet powerful internationalization solution. It also serves as an example of what can be accomplished with the interface exposed by [`nextjs-global-app-state`] for creating global app state properties, since it utilizes the same interface to achieve all of its functionality. To use [`lang`], call it with a [`LangOptions`] object. [`lang`] returns a [`GlobalAppStatePropertyParameters`] object which you can then pass to the [`appFactory`] function as an element in the [`properties`] array.

##### Features

- Automatic language detection
  - Based on cookies and HTTP headers server-side
  - Based on cookies and web storage client-side
- Way to allow the client to express explicit preference that persists across sessions
- Solution for separating UI-visible text from the source code
  - Inspired by the concept of string resources when developing Android applications
  - Flexible — as long as the function signature is correct, [`getStrings`] can retrieve the string resources however you want
  - Powered by [React's Context API] and [React Hooks] — use [`useStrings`] to use the string resources in your pages and components

### `LangOptions`

```ts
interface LangOptions {
  defaultLang: string;
  defaultSupportedLanguages: Set<string>;
  getStrings: (lang: string) => Promise<Strings>;
  getSupportedLanguages?: {
    serverSide?(): Promise<Set<string>>;
    clientSide?(): Promise<Set<string>>;
  };
}
```

All fields are required, except [`getSupportedLanguages`] and its fields.

#### `defaultLang`

Get forwarded to [`GlobalAppStatePropertyParameters.defaultValue`].

#### `defaultSupportedLanguages`

Gets forwarded to [`GlobalAppStatePropertyParameters.defaultValues`].

#### `getStrings`

```ts
function getStrings(lang: string): Strings | Promise<Strings>;
```

Gets forwarded to [`GlobalAppStatePropertyParameters.controlContext.transformValue`]. The return value must be a [`Strings`] object.

#### `getSupportedLanguages`

Gets forwarded to [`GlobalAppStatePropertyParameters.getValues`].

## Miscellaneous Functions

### `useStrings`

```ts
function useStrings(): Strings;
```

A [React Hooks] -style function which returns string resources.

## Miscellaneous Types

### `Strings`

```ts
type Strings = { [key: string]: string & Strings & Strings[] };
```

Describes the shape of string resources.

[`lang`]: #lang
[`langoptions`]: #LangOptions
[`getstrings`]: #getStrings
[`getsupportedlanguages`]: #getSupportedLanguages
[`usestrings`]: #useStrings
[`strings`]: #strings
[`globalappstatepropertyparameters`]: https://github.com/DanielGiljam/nextjs-global-app-state/wiki/GlobalAppStatePropertyParameters
[`globalappstatepropertyparameters.defaultvalue`]: https://github.com/DanielGiljam/nextjs-global-app-state/wiki/GlobalAppStatePropertyParameters#defaultValue
[`globalappstatepropertyparameters.defaultvalues`]: https://github.com/DanielGiljam/nextjs-global-app-state/wiki/GlobalAppStatePropertyParameters#defaultValues
[`globalappstatepropertyparameters.controlcontext.transformvalue`]: https://github.com/DanielGiljam/nextjs-global-app-state/wiki/GlobalAppStatePropertyParameters#controlContextTransformValue
[`globalappstatepropertyparameters.getvalues`]: https://github.com/DanielGiljam/nextjs-global-app-state/wiki/GlobalAppStatePropertyParameters#getValues
[`appfactory`]: https://github.com/DanielGiljam/nextjs-global-app-state/wiki/appFactory
[`properties`]: https://github.com/DanielGiljam/nextjs-global-app-state/wiki/appFactory#properties
[`nextjs-global-app-state`]: https://www.npmjs.com/package/nextjs-global-app-state
[react's context api]: https://reactjs.org/docs/context.html
[react hooks]: https://reactjs.org/docs/hooks-intro.html
