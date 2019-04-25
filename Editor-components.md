@refract-cms/core comes with built-in editor components (react based) for the basic input types:

## Text editor
```typescript
import { RefractTypes, createTextEditor } from '@refract-cms/core';

properties: {
  ...
  myProperty: {
    displayName: 'My property',
    editorComponent: createTextEditor({
      maxLength: 30
    }),
    defaultValue: '',
    type: RefractTypes.string
  }
}
```
## Date picker editor
```typescript
import { RefractTypes, createDatePickerEditor } from '@refract-cms/core';

properties: {
  ...
  myProperty: {
    displayName: 'My property',
    editorComponent: createDatePickerEditor(),
    type: RefractTypes.date
  }
}

```

```typescript
import {
  createTextEditor,
createDatePickerEditor,
  createLocationEditor,
  createSingleDropdownEditor,
  createMultipleDropdownEditor,
  createMultipleEntityPickerEditor,
  
  createFileUploadEditor,
  createImagePickerEditor,
  createListEditor,
  createSingleEntityPickerEditor
} from '@refract-cms/core';
```

