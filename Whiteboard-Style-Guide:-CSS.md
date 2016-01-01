# Code Style Guide for CSS

----

## The purpose of this style guide
In branding, style guides serve to retain the integrity of a brand's presentation to the world. The point of this is to not only ensure the high quality of that brand, but also to ensure that those consuming the material FROM that brand can understand it. If, for example, a designer at Coke put out a version of their logo that was set against a blue and green background, despite how good it may look, it would confuse consumers.

This style guide serves as a foundation for understanding how Whiteboard writes CSS, so that when we pass the CSS between developers or to external teams, we have a cohesive understanding and a unified style.

The following is a conglomeration of "best practices", as well as practices we retain. It is necessarily intertwined with some of our HTML style guide and usage.

### Overall flow

Whiteboard exclusively uses [SCSS](http://sass-lang.com/) syntax compiled by [libsass](http://sass-lang.com/libsass).

Compilation is typically triggered by Gulp JS and executed through Node JS bindings.

Various tools are used in the intermediate steps of compilation, including (but not necessarily limited to) Autoprefixer, linters, and compressors.

#### 1. Start with type styles and variables
#### 2. Next, modify the grid
#### 3. Responsive type/spacing sizes
#### 4. Survey the project for "modular" elements
#### 5. Homepage-specific work
#### 6. Primary pages
#### 7. Secondary pages, auxiliary pages
#### 8. Enhancement (breakpoints and device capabilities)

### File Structure

When building a project, a significant amount of CSS should be shared. However, sometimes CSS is specific to a given page. (This is less often, but still necessary.) When using multiple CSS files, break them down by component instead of page. Pages can be rearranged and components moved, and reusability is highly valued for all projects.

Name your files the first thing that comes to mind for future development retrieval.

- Inputs? `forms.css`
- Header nav? `header.css` or `nav.css`
- Homepage slider? `home.css`
- Anchor tag defaults? `elements.css` or `defaults.css`

The main exceptions:

- All type declarations should go in `type.css`
- All utilities, mixins, etc go in `wb-mixins.scss`
- All body-level declarations go in `body.css`
- All reset information should go in `normalize.css`

These files should be processed (linted, prefixed, concat'd, and minified) using Gulp.

### Hacks.css

Sometimes, we do things of which we are not so proud. When that happens, put them in Hacks.css. The bigger that file gets, the higher it climbs on the priority list. Limit `Hacks.css` to 100 lines. (Sort of arbitrary, sure, but a limit is necessary.)

- Note that the `hacks.css` file will not be linted.
- Examples of things that would go in `hacks.css`:
  - ALL `!important` rules
  - Any nesting deeper than 4 levels
  - Any browser-specific hacks (these are older now, but they may happen again in the future)
  - Anything else that might break the linter, but that is necessary for the moment


### Specificity and Selectors

Rules regarding specificity and selectors:

- Selector chains should not be nested more than 4 selectors deep. The only exception to this rule is `:before` and `:after` elements, which are technically nested 5 elements deep, including their attached parent.
- When possible, choose direct child selectors (`>`)
- Never use `!important`
- Prefer classes over any other type of selector; Consider using attributes as an alternative if the project warrants this decision
- Avoid base level element styling; exceptions *might* include styling anchor (`<a>`) elements or list elements (`ul`, `ol`), but avoid if possible by using utility classes and modular classes.
- 

### Declaration block styling

When declaring a basic style, always use the format below:

```css
.my-selector {
  margin: 12px auto;
  padding: 6px;
  padding-left: 10px;
  transition: all 0.4s;
}
```

Notice the following rules related to this style declaration:

- Always break declarations into the block between the brackets, even if there is only one style declaration in the block.
- place a space between the selector and the bracket
- use 2 spaces for indentation instead of tabs
- Use shorthand when possible
- When overriding previous rules (like with padding in the example), group the relevant rules together
- Leave no space between the property and the colon, but *do* leave a space *after* the colon
- Always use semicolons after each property declaration, including the last property in the block

### Class Naming Structures

In general, classes should be named semantically in relation to the content they describe. This rule can be broken without much negative consequence, but should be followed as a good practice.

Whiteboarders always name classes with lower-case only, opting for dashes as separators between words.

Here's an example structure:

```html
<div class="slider">
    <div class="slider-wrap js-initialized">
        <div class="slider-slide slider-slide--active">
            <div class="slider-slide--image full-bg"></div>
            <div class="slider-slide--title u-upcase"></div>
        </div>
        <div class="slider-slide">
            <div class="slider-slide--image full-bg"></div>
            <div class="slider-slide--title u-upcase"></div>
        </div>
    </div>
</div>
```

Here's another example structure:

```html
<div class="slider">
    <div class="slider__wrap js-initialized">
        <div class="slider__slide slider__slide--active">
            <div class="slide__image full-bg"></div>
            <div class="slide__title u-upcase"></div>
        </div>
        <div class="slider-slide">
            <div class="slide__image full-bg"></div>
            <div class="slide__image__title u-upcase"></div>
        </div>
    </div>
</div>
```
Notice a few important pieces of the above scenario:

- We utilize the BEM inspired `module__subpiece--modifier` pattern to "extend objects", conceptually speaking
- It's okay to have a class name without a dash
- It's okay to add multiple classes to a given element, as long as those classes are easily understood
- Avoid adding more than 5 or 6 classes to an element, as this becomes difficult to reason about when looking at the markup at a glance.

Furthermore, the above example also includes a few special class-naming structures. Classes starting with `js-` should never be referenced in the stylesheets (these are intended to be used only as hooks for JavaScript functionality). Classes starting with a `u-` (for "utility") should always be top-level classes, and should modify a specific, narrow set of style declarations.

Avoid creating a large number of utility modifiers, as this results in unnecessarily long strings of classes on elements. If possible, create JavaScript triggers that are in line with the name of the function they provide.

Instead of creating a large number of utility classes, opt for extending ghost utility classes in SCSS for a module-oriented style:

```
%u-primary-text {
  color: $brand-primary;
}
//...
.hero-heading {
  @extend %u-primary-text;
}
```

Be careful when using `extend`, however, and always prefer silent classes when using `@extend`. The algorithm for `@extend` doesn't always output the expected CSS, so in scenarios where the selection nesting is deep, avoid extend; one or two levels deep is typically the best place to use `@extend`.

If a particular module seems to be getting to detailed in its class naming structure, it should be separated into smaller modules. Smaller, in general, is better when it comes to object modeling, and this is no different in conceptual object modeling in CSS. This naturally presents some hierarchical challenges, most of which may be overcome by relying on classes for styling to avoid specificity issues.

Avoid styling based on page-level classes. This pattern closes off the reusability of code, and because of the distance between the page-level class and the class being used, often is difficult to decode.

### Fonts

Rules:

- Use no more than 6 non-native fonts (including individual weights) in a given project; for example, 3 weights from two families is the maximum before font resources cause significant slow-down and overhead.
- Set a body font size
- Rely on `rem` as often as possible; `1rem = body font size * 1`
- Do NOT set font size in your primary stylesheet; instead, create a dedicated type scaffold that allows for a more natural font scaling strategy. Determine all sizes of the fonts at the beginning of the project, and re-use those sizes.
- Utilize a font-scaling tool like [Modular Scale](https://github.com/modularscale/modularscale-sass) for all font-sizes. It should be the exception that font sizes are hard coded; only one actual font size should be determined, and all others determined by the scaling tool.

Note on font size scaffolds: Using h-classes (`.h1`, `.h2`, etc) can provide a natural rhythm that is reusable across the project. Determine these font sizes up front, and reuse them throughout the process as much as possible, relying on base level styles for font-sizes.

### Resets, Boilerplates, etc.

We use `normalize.css`. Boilerplate code in Launchframe is built on the newest version of Bootstrap.

### Grid class information
Grid classes are kind of ugly, but their usefulness generally justifies their use in most cases for Whiteboard. We use the following pattern for grid classes:

`modifier-breakpoint[-direction]-count`

Where modifier is one of:

- vp (vertical padding)
- vm (vertical margin)
- col (width)

Breakpoint is one of `xs`, `sm`, `md`, `lg`, or `xl`, each breakpoints defined in the grid itself.

Direction is applicable to the vertical margin and padding classes only, and is one of `top` or `bottom`.

Count is the number to apply to the modification, typically from 1 to 16 (in a 16 column grid).

### Media Queries

All `@media` queries, at all points, should be of a singular bottom-up dimension. `@media only screen and (min-width: $some-variable)` is the format we prefer. The driving philosophy is that all responsive work should be based on the concept of progressive enhancement; as the screen gets larger (or the device becomes more capable), progressively add detail. Thus, developing for non-media-query-enabled devices is analogous to developing "mobile first".

If you find yourself needing to do a "max-width" breakpoint, it is likely that the problem has not yet been solved properly, and the code needs to be restructured or re-thought. Common examples include duplicating HTML for navigation, hiding elements at a given maximum point, or re-ordering items on a page by duplicating content blocks. Each of these practices are poor and result in markup that is both non-standard and difficult to manage in the long term. If you still are determined to add the `max-width` rule, do so only in the `Hacks.css` file. The linter will bark at you otherwise.

#### A Note About Query Placement

All media queries should be placed after the non-media-query rule declarations. No media queries should have elements nested inside of them. All nesting of elements should appear *after* all media queries.

Correct:
```scss
header {
  @media only screen and (min-width: $screen-md-min){
    background: black;
  }
  nav {
    font-size: 23px;
    @media only screen and (min-width: $screen-md-min){
      background: orange;
    }
  }
}
```

Incorrect:
```scss
header {
  @media only screen and (min-width: $screen-md-min){
    background: black;
    nav {
      background: orange;
    }
  }
  nav {
    font-size: 23px;
  }
}
```