## Fonts

Adding fonts is as simple as dropping them into Hyphen's Documents in iTunes (or iFunBox). `.otf` and `.ttf` fonts are supported.

## CSS

Hyphen currently only accepts a single `.css` file placed in its Documents folder. You can use additional assets like images, if you wish, so long as they are in the same directory as your `.css` file.

You can also use separate styling for Hyphen's Night Mode using the `html.hyphen-night-mode` selector. For example:

```css
/* makes all images grayscale */

html.hyphen-night-mode img, html.hyphen-night-mode svg {
   -webkit-filter: grayscale(1); /* or */
   -webkit-filter: grayscale(1) invert(1);
}
```