A lightweight Sass (.scss) flexbox grid system that's easy to setup and offers a lot of customisation. By [VI Company](http://www.vicompany.nl)

# Demo #
* [Default features](http://vicompany.github.io/ezpz-flexbox-grid/)
* [Optional features](http://vicompany.github.io/ezpz-flexbox-grid/optional-features.html)
* [Responsive features](http://vicompany.github.io/ezpz-flexbox-grid/responsive-features.html)
* [Using fractions](http://vicompany.github.io/ezpz-flexbox-grid/fractions.html)
* [Using mixins](http://vicompany.github.io/ezpz-flexbox-grid/mixins.html)

# Is this the grid for you? #
* Easy peasy to setup and use
* Works in all [modern browsers & IE11](http://caniuse.com/#search=flex)
* IE10 when using [Autoprefixer](https://github.com/postcss/autoprefixer)
* Uses [BEM syntax](http://csswizardry.com/2013/01/mindbemding-getting-your-head-round-bem-syntax/) for grid classes
* Many optional features to reduce CSS bloat
* Define and use columns or fractions
* Infinite nesting
* Create and name your own breakpoints
* Custom namespacing

# What about older browsers? #
The aim of the EZPZ Flexbox Grid is to offer an easy to use grid system that takes abundant calculations and classes out of your workflow by leveraging flexbox' "awareness" of available space within a section.

Unfortunately, legacy browsers like IE9 and below do not support the flexbox syntax and won't be able to use these properties. To maintain simplicity, reduce code bloat and in the light of [Microsoft's decision to stop support for IE10 and below](https://www.microsoft.com/en-us/WindowsForBusiness/End-of-IE-support), the decision has been made to not support older browsers.