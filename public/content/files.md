# Important Files

---

1. `app/assets/fonts` for storing custom fonts. Recommended format <b>[woff, woff2]</b>.
2. `app/styles/_fonts.scss` is for declare font-faces.
3. `app/styles/_mixins.scss` where we define some utility functions with the help of scss mixin to makes life bit easy.

```scss
// Uses
@include line-clamp(line-number);
@include flex(justify, align, direction, wrap, gap);
@include size(width, height);
@include clamp-property(property, min-value, max-value);

// and some others. Please go throw the file to checkout other functions.
```

4. `app/styles/_variable.scss` for globalize the variables.
5. `app/styles/components/blocks` for holding individual page sections (we can call it block).
   Ex: `Homepage` has `Hero`, `Category` and `Story` block.
6. `app/styles/components/pages` for holding different page which will dynamically render from `[...slug].vue` file.
