This discussion is related to and goes beyond what's described on issues [#672](https://github.com/code-corps/code-corps-ember/issues/672) and [#698](https://github.com/code-corps/code-corps-ember/issues/698).

I'd like that by the end of the [CSS Refactoring Milestone](https://github.com/code-corps/code-corps-ember/milestone/3) we achieve not only the decoupling of styles and testing, proper BEM naming of classes and semantic HTML but also a rearranged folder structure for `/app/styles`. All of this while making the most out of SASS's built-in features.

### 1. Topics Covered

#### 1.1 Architecture

The main idea here is to reorganize our `/app/styles` folder structure to follow the [the 7-1 pattern](https://sass-guidelin.es/#the-7-1-pattern) (or as close as we can get to it). With this new approach the folder structure would look something like this:

    |-- styles/
    |--|-- abstracts/
    |--|--|-- _functions.scss
    |--|--|-- _mixins.scss
    |--|--|-- _variables.scss
    |--|-- base/
    |--|--|-- _base.scss (standard styles for HTML elements)
    |--|--|-- _fonts.scss
    |--|--|-- _helpers.scss (e.g. .clearfix, .container, etc.)
    |--|--|-- _typography.scss
    |--|-- components/
    |--|--|-- categories-list.scss
    |--|--|-- category-item.scss
    |--|--|-- ...
    |--|-- layout/
    |--|--|-- _footer.scss
    |--|--|-- _header.scss
    |--|--|-- ...
    |--|-- templates/
    |--|--|-- about.scss
    |--|--|-- home.scss
    |--|--|-- projects.scss
    |--|--|-- team.scss
    |--|--|-- ...
    |--|-- themes/
    |--|--|-- code-corps/
    |--|--|--|-- code-corps.scss
    |--|--|-- another-theme/
    |--|--|--|-- another-theme.scss
    |--|--|-- ...
    |--|-- app.scss
    |--|-- main.scss

##### 1.1.1 References

* [Sass Boilerplate](https://github.com/HugoGiraudel/sass-boilerplate)
* [A Vision for Our Sass](http://alistapart.com/article/a-vision-for-our-sass)
* [Meaningful CSS: Style Like You Mean It](http://alistapart.com/article/meaningful-css-style-like-you-mean-it)

#### 1.2 Typography

##### 1.2.1 References

* [Neat](http://neat.bourbon.io/)
* [Sassline](https://sassline.com/)

#### 1.3 Color Palettes

##### 1.3.1 References

* [Dealing with Color Schemes in Sass](https://www.sitepoint.com/dealing-color-schemes-sass/)
* [Using Sass to Build Color Palettes](https://www.sitepoint.com/using-sass-build-color-palettes/)

#### 1.4 Themes

##### 1.4.1 References

* [How to Use Sass to Build One Project With Multiple Themes](https://webdesign.tutsplus.com/tutorials/how-to-use-sass-to-build-one-project-with-multiple-themes--cms-22104)
* [Themed Styles with Sass](https://seesparkbox.com/foundry/themed_styles_with_sass)
* [Sass Theming with Configuration Files](https://www.sitepoint.com/sass-theming-withconfiguration-files/)
* [Sass Theming: The Neverending Story](https://www.sitepoint.com/sass-theming-neverending-story/)
* [Efficient theming with Sass](http://mikefowler.me/2012/08/14/efficient-theming-with-sass/)

#### 1.5 Media Queries

##### 1.5.1 References

* [Google Resizer](http://material.io/resizer/)
* [CSS Element Queries](http://marcj.github.io/css-element-queries/)
* [Breakpoint](http://breakpoint-sass.com/)
* [There's no Breakpoint](https://seesparkbox.com/foundry/there_is_no_breakpoint)

#### 1.6 Guidelines and Documentation

##### 1.6.1 References

* [CSS Guidelines](http://cssguidelin.es/)
* [Sass Guidelines](https://sass-guidelin.es/)
* [SassDoc](http://sassdoc.com/)
* [stylelint](http://stylelint.io/)
* [EditorConfig](http://editorconfig.org/)
* [Atom EditorConfig](https://github.com/sindresorhus/atom-editorconfig)
* [Bourbon](http://bourbon.io/docs/)
* [When to use @extend; when to use a mixin](http://csswizardry.com/2014/11/when-to-use-extend-when-to-use-a-mixin/)
* [Sass Placeholders](https://www.sitepoint.com/sass-reference/placeholders/)
* [Dealing with Constants in Sass](https://www.sitepoint.com/dealing-constants-sass/)
* [Using Sass Maps](https://www.sitepoint.com/using-sass-maps/)
* [Understanding Sass Lists](http://hugogiraudel.com/2013/07/15/understanding-sass-lists/)
* [Magic Number in CSS](https://css-tricks.com/magic-numbers-in-css/)
* [All You Ever Need to Know About Sass Interpolation](https://webdesign.tutsplus.com/tutorials/all-you-ever-need-to-know-about-sass-interpolation--cms-21375)

#### 1.7 Style Guide

##### 1.7.1 References

* [SC5 Style Guide Generator](http://styleguide.sc5.io/)
* [Style-guide the smaller things](http://varya.me/en/posts/sc5-styleguide-for-smallers/)

### 2. Exploratory

#### 2.1 CSS Modules, Shadow DOM & Web Components

##### 2.1.1 References

* [CSS Modules](https://github.com/css-modules/css-modules)
* [Shadow DOM v1: Self-Contained Web Components](https://developers.google.com/web/fundamentals/getting-started/primers/shadowdom)
