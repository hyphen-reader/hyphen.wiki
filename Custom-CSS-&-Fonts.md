## Fonts

Adding fonts is as simple as dropping them into Hyphen's Documents in iTunes (or iFunBox). `.otf` and `.ttf` fonts are supported.

## CSS

Hyphen currently only accepts a single `.css` file placed in its Documents folder. You can use additional assets like images as well by specifying the appropriate path to them.

You can also use separate styling for Hyphen's Night Mode using the `html.hyphen-night-mode` selector. For example:

```css
/* makes all images grayscale */

html.hyphen-night-mode img, html.hyphen-night-mode svg {
   -webkit-filter: grayscale(1); /* or */
   -webkit-filter: grayscale(1) invert(1);
}
```