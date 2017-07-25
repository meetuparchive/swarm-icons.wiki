
### Distributions
SVG files are generated from sketch files using `sketchtool`. Ensure that the following distributions are
updated for each modified or added icon:

- `dist/svg/`
- `dist/optimized/`
- `dist/js/`
- `dist/sprite/`

### Sketch files
Sketch file names should be lower case. Third party icons (eg. facebook, twitter) should be prefixed with `external-`. Native-only sketch icon files should be prefixed with `native-`.

### Default size
Check the icon updates in `dist/optimized/` for the correct default sizing attributes:
```
width="28" height="28" viewBox="0 0 28 28"
```

### Fills
The `fill-rule` attribute should always be `evenodd`. Verify that any `fill` property defined
in an svg (`dist/svg`) is set to black (`#000000`).

### Transforms
The `svg` paths should not contain any `transform` or `translate` attributes.

### Shape constants
The array in `dist/js/shapeConstants.js` should contain modified or added icons in `snake-case` format.


