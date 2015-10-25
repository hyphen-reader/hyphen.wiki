## Fonts

Adding fonts is a simple as dropping them into Hyphen's Documents in iTunes (or iFunBox) for how to do this). `.otf` and `.ttf` fonts are supported.

## CSS

Hyphen currently only accepts a single `.css` file placed in its Documents folder. You can use additional assets like images, if you wish, so long as they are in the same directory as your `.css` file.

You can also use separate styling for Hyphen's Night Mode using the `html.hyphen-night-mode` selector. For example:

```css
html.hyphen-night-mode img {
    -webkit-filter: grayscale(1); // makes all images grayscale
}
```