# recma-mdx-import-react

**A robust Next.js newsletter `Next.js Weekly` is sponsoring me** 💖
[![NextjsWeekly banner](https://raw.githubusercontent.com/ipikuka/next-mdx-remote-client/main/assets/next-js-weekly.png)](https://nextjsweekly.com/)

A warm thanks 🙌 to [@ErfanEbrahimnia](https://github.com/ErfanEbrahimnia), [@avitorio](https://github.com/avitorio), [@recepkyk](https://github.com/recepkyk), and [@LSeaburg](https://github.com/LSeaburg) for the [support](https://github.com/sponsors/ipikuka) 💖

---

[![npm version][badge-npm-version]][url-npm-package]
[![npm downloads][badge-npm-download]][url-npm-package]
[![publish to npm][badge-publish-to-npm]][url-publish-github-actions]
[![code-coverage][badge-codecov]][url-codecov]
[![type-coverage][badge-type-coverage]][url-github-package]
[![typescript][badge-typescript]][url-typescript]
[![license][badge-license]][url-license]

This package is a **[unified][unified]** (**[recma][recma]**) plugin **that ensures getting React from argument[0] and inject it as property into the imported components in the compiled source.**

**[unified][unified]** is a project that transforms content with abstract syntax trees (ASTs) using the new parser **[micromark][micromark]**. **[recma][recma]** adds support for producing a javascript code by transforming **[esast][esast]** which stands for Ecma Script Abstract Syntax Tree (AST) that is used in production of compiled source for the **[MDX][MDX]**.

## When should I use this?

If you want to import a React component dynamically into MDX, you should use **`recma-mdx-import-react`**, otherwise imported component throws an error **React/jsx/jsxs is null**. **`recma-mdx-import-react`** ensures the runtime props `{React, jsx, jsxs, jsxDEV, Fragment}` is available in the imported React components (as `runtimeProps`). You can set the [options](#Options) to define which runtime prop is going to be available.

It is a fix for the issues
 * https://github.com/vercel/next.js/issues/76395
 * https://github.com/ipikuka/next-mdx-remote-client/issues/9

**The tool you use should insert `React` instance into function construction arguments to get it in the compiled source !**
+ **`next-mdx-remote-client`** provides the `React` instance available in the compiled source.
+ **`next-mdx-remote`** doesn't provide the `React` instance; and it doesn't support import either.
+ **`@mdx-js/mdx`** doesn't provide the `React` instance yet.

## Installation

This package is suitable for ESM only. In Node.js (version 18+), install with npm:

```bash
npm install recma-mdx-import-react
```

or

```bash
yarn add recma-mdx-import-react
```

## Usage

Say we have the following file, `example.mdx`,

```mdx
import Test from "./context/Test.mjs"

Hello world !

<Test source={source} />
```

And our module, `example.js`, looks as follows:

```javascript
import { read } from "to-vfile";
import { compile } from "@mdx-js/mdx";
import recmaMdxImportReact from "recma-mdx-import-react";

main();

async function main() {
  const source = await read("example.mdx");

  const compiledSource = await compile(source, {
    recmaPlugins: [recmaMdxImportReact],
  });

  return String(compiledSource);
}
```

Now, running `node example.js` produces the `compiled source` like below:

```diff
// ...
+ const React = arguments[0].React;
const {Fragment: _Fragment, jsx: _jsx, jsxs: _jsxs} = arguments[0];
// ...
const {default: Test} = await import(_resolveDynamicMdxSpecifier("./context/Test.mjs"));
function _createMdxContent(props) {
  // ...
  return _jsxs(_Fragment, {
    // ...
-   _jsx(Test, { source: source })
+   _jsx(Test, { runtimeProps: { React }, source: source })
    // ...
  })
}
```

## Options

All options are optional and has default values.

```typescript
export type ImportReactOptions = {
  arguments?: string[]; // default is ["React"]
  runtimeProps?: ("React" | "jsx-runtime" | "jsx-dev-runtime" | [string, string])[]; // default is ["React"]
};
```

### arguments

It is an **array** option to get arguments from arguments[0] in the compiled source.

The default is `["React"]`.

```javascript
use(recmaMdxImportReact, { arguments: ["Preact"] } as ImportReactOptions);
```

Now the statement will be `const Preact = arguments[0].Preact;` in the compiled source.

### runtimeProps

It is an **array of `("React" | "jsx-runtime" | "jsx-dev-runtime" | [string, string])`** option to inject **`runtimeProps`** into the imported components in the compiled source.

The default is `["React"]`.

```javascript
use(recmaMdxImportReact, { runtimeProps: ["React", "jsx-runtime"] } as ImportReactOptions);
```

Now, `React` and `jsx-runtime` as `{ runtimeProps: { React, jsx: _jsx, jsxs: _jsxs, Fragment }}` will be provided to the imported React components in the compiled source.

## Syntax tree

This plugin only modifies the ESAST (Ecma Script Abstract Syntax Tree) as explained.

## Types

This package is fully typed with [TypeScript][url-typescript]. The plugin options is exported as `ImportReactOptions`.

## Compatibility

This plugin works with `unified` version 6+. It is compatible with `mdx` version 3+.

## Security

Use of **`recma-mdx-import-react`** does not involve user content so there are no openings for cross-site scripting (XSS) attacks.

## My Plugins

I like to contribute the Unified / Remark / MDX ecosystem, so I recommend you to have a look my plugins.

### Support My Work ([become a sponsor](https://github.com/sponsors/ipikuka) 🚀)

If you find **`recma-mdx-import-react`** or any of my projects is useful and helpful, please consider supporting my work. Your sponsorship means a lot to me and keeps these projects alive and updated! 💖

My sponsors are going to be featured at the very top of the page and proudly displayed on my [Sponsor Wall](https://github.com/sponsors/ipikuka).

Thank you for supporting open source! 🙌

### My Remark Plugins

- [`remark-flexible-code-titles`](https://www.npmjs.com/package/remark-flexible-code-titles)
  – Remark plugin to add titles or/and containers for the code blocks with customizable properties
- [`remark-flexible-containers`](https://www.npmjs.com/package/remark-flexible-containers)
  – Remark plugin to add custom containers with customizable properties in markdown
- [`remark-flexible-paragraphs`](https://www.npmjs.com/package/remark-flexible-paragraphs)
  – Remark plugin to add custom paragraphs with customizable properties in markdown
- [`remark-flexible-markers`](https://www.npmjs.com/package/remark-flexible-markers)
  – Remark plugin to add custom `mark` element with customizable properties in markdown
- [`remark-flexible-toc`](https://www.npmjs.com/package/remark-flexible-toc)
  – Remark plugin to expose the table of contents via `vfile.data` or via an option reference
- [`remark-ins`](https://www.npmjs.com/package/remark-ins)
  – Remark plugin to add `ins` element in markdown
- [`remark-underline-u`](https://www.npmjs.com/package/remark-underline-u)
  – Remark plugin to add `u` element in markdown
- [`remark-guillemets`](https://www.npmjs.com/package/remark-guillemets)
  – Remark plugin to turn paired `<<` `>>` into guillemets `«` `»` with a customizable inner space, the same way in markdown and MDX
- [`remark-mdx-tolerant`](https://www.npmjs.com/package/remark-mdx-tolerant)
  – Remark plugin to tolerate the `<` sequences that can never be JSX (`<<`, `<=`, `<-`, `<3`), the unclosed `<br>` and `<hr>`, and optionally the custom id `{#id}` in MDX, instead of throwing an error
- [`remark-mdx-remove-esm`](https://www.npmjs.com/package/remark-mdx-remove-esm)
  – Remark plugin to remove import and/or export statements (mdxjsEsm)
- [`remark-mdx-remove-expressions`](https://www.npmjs.com/package/remark-mdx-remove-expressions)
  – Remark plugin to remove MDX expressions within curlybraces {} in MDX content

### My Rehype Plugins

- [`rehype-pre-language`](https://www.npmjs.com/package/rehype-pre-language)
  – Rehype plugin to add language information as a property to `pre` element
- [`rehype-code-meta`](https://www.npmjs.com/package/rehype-code-meta)
  – Rehype plugin to copy `code.data.meta` to `code.properties.metastring`
- [`rehype-highlight-code-lines`](https://www.npmjs.com/package/rehype-highlight-code-lines)
  – Rehype plugin to add line numbers to code blocks and allow highlighting of desired code lines
- [`rehype-image-toolkit`](https://www.npmjs.com/package/rehype-image-toolkit)
  – Rehype plugin to enhance Markdown image syntax `![]()` and Markdown/MDX media elements (`<img>`, `<audio>`, `<video>`) by auto-linking bracketed or parenthesized image URLs, wrapping them in `<figure>` with optional captions, unwrapping images/videos/audio from paragraph, parsing directives in title for styling and adding attributes, and dynamically converting images into `<video>` or `<audio>` elements based on file extension.
- [`rehype-flexible-slug`](https://www.npmjs.com/package/rehype-flexible-slug)
  – Rehype plugin to add IDs to headings with customizable prefixes
- [`rehype-flexible-toc`](https://www.npmjs.com/package/rehype-flexible-toc)
  – Rehype plugin to expose the table of contents via `vfile.data` or via an option reference

### My Recma Plugins

- [`recma-mdx-escape-missing-components`](https://www.npmjs.com/package/recma-mdx-escape-missing-components)
  – Recma plugin to set the default value `() => null` for the Components in MDX in case of missing or not provided so as not to throw an error
- [`recma-mdx-html-override`](https://www.npmjs.com/package/recma-mdx-html-override)
  – Recma plugin to allow selected raw HTML elements to be overridden via MDX components.
- [`recma-mdx-interpolate`](https://www.npmjs.com/package/recma-mdx-interpolate)
  – Recma plugin to enable interpolation of identifiers wrapped in curly braces within the `alt`, `src`, `href`, and `title` attributes of markdown link and image syntax in MDX.
- [`recma-mdx-change-props`](https://www.npmjs.com/package/recma-mdx-change-props)
  – Recma plugin to change the `props` parameter into the `_props` in the `function _createMdxContent(props) {/* */}` in the compiled source in order to be able to use `{props.foo}` like expressions. It is useful for the `next-mdx-remote` or `next-mdx-remote-client` users in `nextjs` applications.
- [`recma-mdx-change-imports`](https://www.npmjs.com/package/recma-mdx-change-imports)
  – Recma plugin to convert import declarations for assets and media with relative links into variable declarations with string URLs, enabling direct asset URL resolution in compiled MDX.
- [`recma-mdx-import-media`](https://www.npmjs.com/package/recma-mdx-import-media)
  – Recma plugin to turn media relative paths into import declarations for both markdown and html syntax in MDX.
- [`recma-mdx-import-react`](https://www.npmjs.com/package/recma-mdx-import-react)
  – Recma plugin to ensure getting `React` instance from the arguments and to make the runtime props `{React, jsx, jsxs, jsxDEV, Fragment}` is available in the dynamically imported components in the compiled source of MDX.
- [`recma-mdx-share-react`](https://www.npmjs.com/package/recma-mdx-share-react)
  – Recma plugin to share the React instance of the page with the components that MDX imports, so that they can use hooks and JSX.

### My Utilities and Unified Plugins

I also build low-level utilities and plugins for the Unified ecosystem that can be used across Remark, Rehype, Recma, and other unist-based abstract syntax trees (ASTs).

- [`unified-log-tree`](https://www.npmjs.com/package/unified-log-tree)
  – Unified plugin to log abstract syntax trees (ASTs) for debugging without mutating.
- [`unified-ast-transform`](https://www.npmjs.com/package/unified-ast-transform)
  – Utility to transform syntax trees with Unified-compatible transformers, without a processor.
- [`unified-mdx-expression-values`](https://www.npmjs.com/package/unified-mdx-expression-values)
  – Unified plugin wrapper to show the values of MDX expressions to the remark or rehype plugin it wraps, and to restore the expressions afterwards.
- [`unist-util-find-between`](https://www.npmjs.com/package/unist-util-find-between)
  – Unist utility to find the nodes between two nodes.
- [`hast-util-compose`](https://www.npmjs.com/package/hast-util-compose)
  – Hast utility to compose multiple independent trees into a single mutable tree without mutating the original trees.
- [`mdast-util-compose`](https://www.npmjs.com/package/mdast-util-compose)
  – Mdast utility to compose multiple independent trees into a single mutable tree without mutating the original trees.
- [`mdast-util-mdx-tolerant`](https://www.npmjs.com/package/mdast-util-mdx-tolerant)
  – Mdast utility to turn the tolerated MDX tokens into text and JSX element nodes, for `micromark-extension-mdx-tolerant`.
- [`micromark-extension-mdx-tolerant`](https://www.npmjs.com/package/micromark-extension-mdx-tolerant)
  – Micromark extension to parse the `<` sequences that can never be JSX (`<<`, `<=`, `<-`, `<3`) as text, the unclosed `<br>` and `<hr>` as JSX elements, and optionally the custom id `{#id}` as text in MDX.

## License

[MIT License](./LICENSE) © ipikuka

[unified]: https://github.com/unifiedjs/unified
[micromark]: https://github.com/micromark/micromark
[recma]: https://mdxjs.com/docs/extending-mdx/#list-of-plugins
[esast]: https://github.com/syntax-tree/esast
[estree]: https://github.com/estree/estree
[MDX]: https://mdxjs.com/

[badge-npm-version]: https://img.shields.io/npm/v/recma-mdx-import-react
[badge-npm-download]:https://img.shields.io/npm/dt/recma-mdx-import-react
[url-npm-package]: https://www.npmjs.com/package/recma-mdx-import-react
[url-github-package]: https://github.com/ipikuka/recma-mdx-import-react

[badge-license]: https://img.shields.io/github/license/ipikuka/recma-mdx-import-react
[url-license]: https://github.com/ipikuka/recma-mdx-import-react/blob/main/LICENSE

[badge-publish-to-npm]: https://github.com/ipikuka/recma-mdx-import-react/actions/workflows/publish.yml/badge.svg
[url-publish-github-actions]: https://github.com/ipikuka/recma-mdx-import-react/actions/workflows/publish.yml

[badge-typescript]: https://img.shields.io/npm/types/recma-mdx-import-react
[url-typescript]: https://www.typescriptlang.org/

[badge-codecov]: https://codecov.io/gh/ipikuka/recma-mdx-import-react/graph/badge.svg?token=kyhrfChvkO
[url-codecov]: https://codecov.io/gh/ipikuka/recma-mdx-import-react

[badge-type-coverage]: https://img.shields.io/badge/dynamic/json.svg?label=type-coverage&prefix=%E2%89%A5&suffix=%&query=$.typeCoverage.atLeast&uri=https%3A%2F%2Fraw.githubusercontent.com%2Fipikuka%2Frecma-mdx-import-react%2Fmaster%2Fpackage.json
