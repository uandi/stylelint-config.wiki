## Formatting

* Use soft tabs (4 spaces) for indentation
* Add line break at EOF
* Prefer dashes over camelCasing in class names.
    * Underscores are okay if you are using BEM (BEM below).
* Do not use ID selectors
* When using multiple selectors in a rule declaration, give each selector its own line.
* Put a space before the opening brace `{` in rule declarations, add line break after
* In properties, put a space after, but not before, the `:` character.
* Put closing braces `}` of rule declarations on a new line
* Put blank lines between rule declarations
* Put a space around combinators `+`, `>`, `~`
* Avoid empty rulesets
* Always use semicolon on properties end
* Use lowercase color values
* User shorthand values for hexadecimal colors if possible
* Use single quotes for strings
* Only place one property per line
* Don't use units for zero-value dimensions (except where 0 has a meaning, e.g. `0deg`)

**Bad**

```css
.avatar{
  border-radius:50%;
  border:2px solid white; }
.no, .nope, .not_good {
  // ...
}
#lol-no {
    // ...
}
```

**Good**

```css
.avatar {
    border-radius: 50%;
    border: 2px solid white;
}

.one,
.selector,
.per-line {
    // ...
}
```

## Encoding

The charset has to be set in every (compiled) stylesheet file and has to be the first rule in the document.

```css
@charset "utf-8";
```

## Quotes

Strings are always set in single-quotes (`'`).

Sass handles string in quotes as same as without.

```scss
// Nope
$direction: left;

// Yep
$direction: 'left';
```

## CSS values

Some CSS values like `initial` or `sans-serif` must not be set in quotes. The declaration `font-family: 'sans-serif';` would fail without any error response.

```scss
// Nope
$font-type: 'sans-serif';

// Yep
$font-type: sans-serif;
```

## Comments

* Prefer line comments (`//` in Sass-land) to block comments.
* Prefer comments on their own line. Avoid end-of-line comments.
* Write detailed comments for code that isn't self-documenting:
    * Uses of z-index
    * Compatibility or browser-specific hacks

## BEM

We encourage some combination of OOCSS and BEM for these reasons:

* It helps create clear, strict relationships between CSS and HTML
* It helps us create reusable, composable components
* It allows for less nesting and lower specificity
* It helps in building scalable stylesheets

**OOCSS**, or “Object Oriented CSS”, is an approach for writing CSS that encourages you to think about your stylesheets as a collection of “objects”: reusable, repeatable snippets that can be used independently throughout a website.

* Nicole Sullivan's [OOCSS wiki](https://github.com/stubbornella/oocss/wiki)
* Smashing Magazine's [Introduction to OOCSS](http://www.smashingmagazine.com/2011/12/12/an-introduction-to-object-oriented-css-oocss/)

**BEM**, or “Block-Element-Modifier”, is a naming convention for classes in HTML and CSS. It was originally developed by Yandex with large codebases and scalability in mind, and can serve as a solid set of guidelines for implementing OOCSS.

* CSS Trick's [BEM 101](https://css-tricks.com/bem-101/)
* Harry Roberts' [introduction to BEM](http://csswizardry.com/2013/01/mindbemding-getting-your-head-round-bem-syntax/)

Example

```html
<!-- ListingCard.html -->
<article class="listing-card listing-card--featured">

    <h1 class="listing-card__title">Adorable 2BR in the sunny Mission</h1>

    <div class="listing-card__content">
        <p>Vestibulum id ligula porta felis euismod semper.</p>
    </div>

</article>
```

```css
/* ListingCard.css */
.listing-card { }
.listing-card--featured { }
.listing-card__title { }
.listing-card__content { }
```

* `.listing-card` is the “block” and represents the higher-level component
* `.listing-card__title` is an “element” and represents a descendant of `.listing-card` that helps compose the block as a whole.
* `.listing-card--featured` is a “modifier” and represents a different state or variation on the `.listing-card` block.

## ID selectors

While it is possible to select elements by ID in CSS, it should generally be considered an anti-pattern. ID selectors introduce an unnecessarily high level of [specificity](https://developer.mozilla.org/en-US/docs/Web/CSS/Specificity) to your rule declarations, and they are not reusable.

For more on this subject, read [CSS Wizardry's article](http://csswizardry.com/2014/07/hacks-for-dealing-with-specificity/) on dealing with specificity.

## JavaScript hooks

Avoid binding to the same class in both your CSS and JavaScript. Conflating the two often leads to, at a minimum, time wasted during refactoring when a developer must cross-reference each class they are changing, and at its worst, developers being afraid to make changes for fear of breaking functionality.

We recommend creating JavaScript-specific classes to bind to, prefixed with `.js-`:

```html
<button class="btn btn-primary js-request-to-book">Request to Book</button>
```

## Border

Use `0` instead of `none` to specify that a style has no border.

**Bad**

```css
.foo {
    border: none;
}
```

**Good**

```css
.foo {
    border: 0;
}
```
