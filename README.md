# eslint-plugin-separate-type-imports

> [!IMPORTANT]
> **This repository is archived.** The rule now ships in
> [@fshowalter/eslint-config](https://github.com/fshowalter/eslint-config)
> (`plugin/separate-type-imports.js`), which enables it for TypeScript files.
> Install that package instead:
>
> ```
> npm install -D @fshowalter/eslint-config
> ```

ESLint rule to enforce separate type imports.

Splits mixed imports like:

```
import { type Foo, bar }
```

into:

```
import type { Foo }
import { bar }
```

Avoids this esbuild behavior: https://github.com/evanw/esbuild/issues/1525
