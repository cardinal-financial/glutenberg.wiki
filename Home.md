The Isolated Block Editor package built as a module enables an app to have finer control of the editor, ease of use, and more features to take advantage of such as access to when the editor has loaded and `CollaborativeEditing`.

## Requirements:
* Yarn v1.x (dependency handling)
* @automattic/isolated-block-editor >= 2.26.0
* @wordpress/element >= 5.14.0
* react >= 18.2.0
* react-dom >= 18.2.0

## Usage
```js
// app.jsx
import { StrictMode, createRoot } from '@wordpress/element';
import IsolatedBlockEditor, { EditorLoaded, ToolbarSlot } from '@automattic/isolated-block-editor';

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

### Settings
The settings definition is declared in the Isolated Block Editor [here](https://github.com/Automattic/isolated-block-editor/blob/trunk/src/index.js#L109)