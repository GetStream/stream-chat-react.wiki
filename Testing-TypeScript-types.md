Typescript type checking on JS files based on JSDoc instead of converting all files to typescript. 
More info: https://www.typescriptlang.org/docs/handbook/type-checking-javascript-files.html#supported-jsdoc

### To check a file:
Add the following line to the top of the file:
```
// @ts-check
```

### Add the types to the comments: 
```
/**
 * Card - Simple Card Layout
 *
 * @example ./docs/Card.md
 * @type Card { import("../../types/index.d.ts").CardProps }
 */
```

### Ignore lines with:
```
// @ts-ignore
import giphyLogo from '../assets/Poweredby_100px-White_VertText.png';
```

### Adding types for internal methods:
```
/** @type {(url: string) => any} Typescript syntax */
trimUrl = (url) => {
  let trimmedUrl;
  if (url !== undefined && url !== null) {
    trimmedUrl = url
      .replace(/^(?:https?:\/\/)?(?:www\.)?/i, '')
      .split('/')[0];
  }
  return trimmedUrl;
};
```

### Adding types for dependencies
If a dependency's types are missing or wrong you can provide your own by adding a file in the `src/@types` folder:
```
declare namespace vfileMessage {
  // declare dependency's types here
}

export = vfileMessage;
```

### Running the check
```
tsc --strict
```