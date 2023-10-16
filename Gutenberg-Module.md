The Isolated Block Editor package built as a module enables an app to have finer control of the editor, ease of use, and more features to take advantage of such as access to when the editor has loaded and `CollaborativeEditing`.

***

## Requirements:
* Yarn v1.x (dependency handling, NPM will not work)
* @automattic/isolated-block-editor >= 2.26.0
* @wordpress/element >= 5.14.0
* react >= 18.2.0
* react-dom >= 18.2.0

## Usage
```js
// app.jsx
import { StrictMode, createRoot } from '@wordpress/element';
import IsolatedBlockEditor, { EditorLoaded, ToolbarSlot } from '@automattic/isolated-block-editor';

import '@automattic/isolated-block-editor/build-browser/core.css';
import '@automattic/isolated-block-editor/build-browser/isolated-block-editor.css';

createRoot(document.getElementById('root'))
  .render(
    <StrictMode>
      <IsolatedBlockEditor settings={{}}>
        <EditorLoaded
            onLoaded={() => { console.log('🚀 Editor initialized') }}
            onLoading={() => { console.log('⏳ Editor loading...') }}
        />  
        <ToolbarSlot>
            <button>Beep!</button>
        </ToolbarSlot>
      </IsolatedBlockEditor>
    </StrictMode>
  );
```

```html
<!-- layout.blade.php -->
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">

    <title>Title</title>

    <!-- Fonts -->
    
    <!-- JS -->
    @viteReactRefresh
    @vite('resources/js/app.jsx')

    <!-- Styles -->
</head>
<body>
    <div id="root"></div>
</body>
```

## Editor
Even though Gutenberg is open-source, the documentation for it is spread around.
The [Wordpress Block Editor Handbook](https://developer.wordpress.org/block-editor/) is the official documentation for the Gutenberg editor, including information on how to use the isolated Gutenberg block editor. It covers topics such as installing the editor, creating custom blocks, and extending the editor’s functionality.

Here is a list of other sources to use:
- [Isolated Block Editor Repo](https://github.com/Automattic/isolated-block-editor/)
  - References on how the package can be implemented
- [Gutenberg Storybook](https://wordpress.github.io/gutenberg)
  - Great for referencing built-in components for the editor and the editor itself. In most cases, a component you need is already made
- [Latest Wordpress Gutenberg Demo](https://wordpress.org/gutenberg/)
- [Drupal Gutenberg Demo](https://drupalgutenberg.org/demo)
- [Frontkom](https://github.com/front)
  - They were one of the first to extract Gutenberg from WordPress and they have great block resources
- [Gutenberg Repo](https://github.com/WordPress/gutenberg)
  - It is a good place to find the latest versions of the editor, as well as to report issues or contribute to the development of the editor
- [WordPress Forums](https://wordpress.org/documentation/)
  - These forums are a good place to ask questions and get help with the Gutenberg editor, including the isolated Gutenberg block editor
- [GutenbergHub](https://gutenberghub.com/)
  - Great reference for all things Gutenberg


### Settings
Use the settings definition declaration in the Isolated Block Editor [here](https://github.com/Automattic/isolated-block-editor/blob/trunk/src/index.js#L109) when wanting to reference/change settings.

### React/Element
`@wordpress/element` is a wrapper around `React` and `ReactDOM` package so that WordPress can control the React version to help compatibility with their components. It is best practice to keep using @wordpress/element for react functions when creating Gutenberg blocks and components. Anywhere outside is safe to use React.

### Updating
_This example will assume you are updating to the latest package version so the repo links will be based on the `trunk` branch of the `@automattic/isolated-block-editor`. If you are updating to an older version, download that release's source code and use those files instead._

To ensure WordPress dependency versions do not get corrupted follow these steps when updating:
* Change `@automattic/isolated-block-editor` version in package.json to latest
* Adjust any `@wordpress/*` package versions to match what `@automattic/isolated-block-editor` uses [here](https://github.com/Automattic/isolated-block-editor/blob/trunk/package.json)
* Run `rm -rf node_modules`
* Replace yarn.lock with the latest `@automattic/isolated-block-editor` yarn.lock [here](https://github.com/Automattic/isolated-block-editor/blob/trunk/yarn.lock)
  * See [Common Problems](https://github.com/cardinal-financial/glutenberg/wiki/Gutenberg-Module#common-problems) section on why this
* Run `yarn` to install

### Common Problems
If you encounter the error in the screenshot or any other unknown error from the editor then there is a chance your lock dependencies are corrupted:

<img width="738" alt="image" src="https://github.com/cardinal-financial/glutenberg/assets/45335671/de29a308-18b4-4cbc-b162-e6498611620a">

Try the following to fix the corrupted dependencies:
* Run `rm -rf node_modules`
* Replace `yarn.lock` with the `yarn.lock` in the Isolated Block Editors repo
  * If running the latest Isolated Block Editor then the `yarn.lock` to copy from is in the `trunk` branch
* Run `yarn`