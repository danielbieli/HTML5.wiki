<img src="https://raw.githubusercontent.com/PageSpeedPlus/easyengine/master/docs/assets/img/WP-CLI-logo-landscape-black-white.png" align="right">
# Markdown



<p align="center"><a href="#"><img class="emoji" title=":arrow_backward:" alt=":arrow_backward:" src="https://camo.githubusercontent.com/afef7c72d3002ffd7863d4e203b609e60d2b2006/68747470733a2f2f6173736574732d63646e2e6769746875622e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323563302e706e67" height="20" width="20" align="absmiddle" data-canonical-src="https://assets-cdn.github.com/images/icons/emoji/unicode/25c0.png"> Zurück</a> <a href="/"><img class="emoji" title=":house:" alt=":house:" src="https://camo.githubusercontent.com/bf8c306ccd39e7aafcde0fb4e448ce8f3278fca9/68747470733a2f2f6173736574732d63646e2e6769746875622e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f31663365302e706e67" height="20" width="20" align="absmiddle" data-canonical-src="https://assets-cdn.github.com/images/icons/emoji/unicode/1f3e0.png"></a> <a href="#">Vorwärts <img class="emoji" title=":arrow_forward:" alt=":arrow_forward:" src="https://camo.githubusercontent.com/2702b24e533c011f20d22aaf8c3a8d481f37dcea/68747470733a2f2f6173736574732d63646e2e6769746875622e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323562362e706e67" height="20" width="20" align="absmiddle" data-canonical-src="https://assets-cdn.github.com/images/icons/emoji/unicode/25b6.png"></a></p>

Markdown is a lightweight and easy-to-use syntax for styling your writing. It includes conventions for

```markdown
Syntax highlighted code block

# Header 1
## Header 2
### Header 3

- Bulleted
- List

1. Numbered
2. List

**Bold** and _Italic_ and `Code` text

[Link](url) and ![Image](src)
```

For more details see [GitHub Flavored Markdown](https://guides.github.com/features/mastering-markdown/).

## _Inhaltsverzeichnis_

  * [Titel](#titel)
  * [Inhaltsverzeichnis](#inhaltsverzeichnis)
  * [Code Highlight](#code-highlight)
    * [Unterstütze Sprachen](#unterstütze-sprachen)

***

## Titel

```markdown
<img src="https://raw.githubusercontent.com/PageSpeedPlus/easyengine/master/docs/assets/img/WP-CLI-logo-landscape-black-white.png" align="right">

# Markdown

[:arrow_backward: Zurück](#) [:house: Home](/) [:arrow_forward: Vorwärts](#)
```

***

## Inhaltsverzeichnis

Das Inhaltsverzeichnis

## _Inhaltsverzeichnis_

  * [Unterpunkt 1](#unterpunkt-1)
    * [Unterpunkt 1.1](#idea)
    * [Unterpunkt 1.2](#features)
  * [Unterpunkt 2](#installation)
  * [Unterpunkt 3](#uninstallation)
  * [Unterpunkt 4](#available-plugins)
  * [Unterpunkt 5](#usage)
    * [Unterpunkt 5.1](#check-available-plugins)
    * [Unterpunkt 5.2](#check-available-versions-for-each-plugin)
    * [Unterpunkt 5.3](#create-an-environment)
    * [Unterpunkt 5.4](#activatedeactivate-environment)
      * [Unterpunkt 5.4.1](#activating-in-a-new-shell)
      * [Unterpunkt 5.4.2](#activating-in-the-same-shell)
    * [Unterpunkt 5.5](#get-list-of-environments)
    * [Unterpunkt 5.6](#get-current-activated-environment)
    * [Unterpunkt 5.7](#do-something-in-environment-without-enabling-it)
    * [Unterpunkt 5.8](#get-help)
    * [Unterpunkt 5.9](#get-help-for-a-command)
  * [Unterpunkt 6](#how-to-add-a-plugin)
    * [Unterpunkt 6.1](#mandatory-elements)
      * [Unterpunkt 6.1.1](#plug_list_versions)
      * [Unterpunkt 6.1.2](#plug_url_for_download)
      * [Unterpunkt 6.1.3](#plug_build)
    * [Unterpunkt 6.2](#optional-elements)
      * [Unterpunkt 6.2.1](#variables)
      * [Unterpunkt 6.2.2](#functions)
    * [Unterpunkt 6.3](#examples)
  * [Unterpunkt 7](#example-of-the-usage)
  * [Unterpunkt 8](#dependencies)
  * [Unterpunkt 9](#supported-os)
  * [Unterpunkt 10](#tests)
  * [Unterpunkt 11](#version-history)
  * [Unterpunkt 12](#license)
  * [Unterpunkt 13](#readme-in-another-language)

[:arrow_up: Zum Inhaltsverzeichnis](#inhaltsverzeichnis)
```markdown


## _Inhaltsverzeichnis_

  * [Unterpunkt 1](#unterpunkt-1)
    * [Unterpunkt 1.1](#idea)
    * [Unterpunkt 1.2](#features)
  * [Unterpunkt 2](#installation)
  * [Unterpunkt 3](#uninstallation)
  * [Unterpunkt 4](#available-plugins)
  * [Unterpunkt 5](#usage)
    * [Unterpunkt 5.1](#check-available-plugins)
    * [Unterpunkt 5.2](#check-available-versions-for-each-plugin)
    * [Unterpunkt 5.3](#create-an-environment)
    * [Unterpunkt 5.4](#activatedeactivate-environment)
      * [Unterpunkt 5.4.1](#activating-in-a-new-shell)
      * [Unterpunkt 5.4.2](#activating-in-the-same-shell)
    * [Unterpunkt 5.5](#get-list-of-environments)
    * [Unterpunkt 5.6](#get-current-activated-environment)
    * [Unterpunkt 5.7](#do-something-in-environment-without-enabling-it)
    * [Unterpunkt 5.8](#get-help)
    * [Unterpunkt 5.9](#get-help-for-a-command)
  * [Unterpunkt 6](#how-to-add-a-plugin)
    * [Unterpunkt 6.1](#mandatory-elements)
      * [Unterpunkt 6.1.1](#plug_list_versions)
      * [Unterpunkt 6.1.2](#plug_url_for_download)
      * [Unterpunkt 6.1.3](#plug_build)
    * [Unterpunkt 6.2](#optional-elements)
      * [Unterpunkt 6.2.1](#variables)
      * [Unterpunkt 6.2.2](#functions)
    * [Unterpunkt 6.3](#examples)
  * [Unterpunkt 7](#example-of-the-usage)
  * [Unterpunkt 8](#dependencies)
  * [Unterpunkt 9](#supported-os)
  * [Unterpunkt 10](#tests)
  * [Unterpunkt 11](#version-history)
  * [Unterpunkt 12](#license)
  * [Unterpunkt 13](#readme-in-another-language)

[:arrow_up: Zum Inhaltsverzeichnis](#inhaltsverzeichnis)
```

***

## Code Highlight

```markdown
```html
Code
Highlighten beenden mit ```
```

[:arrow_up: Zum Inhaltsverzeichnis](#inhaltsverzeichnis)

***

### Unterstütze Sprachen

```markdown
```apacheconf
```nginxconf
```html
```css
```javascript
```markdown
```

[:arrow_up: Zum Inhaltsverzeichnis](#inhaltsverzeichnis)


***



<p align="center"><a href="#"><img class="emoji" title=":arrow_backward:" alt=":arrow_backward:" src="https://camo.githubusercontent.com/afef7c72d3002ffd7863d4e203b609e60d2b2006/68747470733a2f2f6173736574732d63646e2e6769746875622e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323563302e706e67" height="20" width="20" align="absmiddle" data-canonical-src="https://assets-cdn.github.com/images/icons/emoji/unicode/25c0.png"> Zurück</a> <a href="/"><img class="emoji" title=":house:" alt=":house:" src="https://camo.githubusercontent.com/bf8c306ccd39e7aafcde0fb4e448ce8f3278fca9/68747470733a2f2f6173736574732d63646e2e6769746875622e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f31663365302e706e67" height="20" width="20" align="absmiddle" data-canonical-src="https://assets-cdn.github.com/images/icons/emoji/unicode/1f3e0.png"></a> <a href="#">Vorwärts <img class="emoji" title=":arrow_forward:" alt=":arrow_forward:" src="https://camo.githubusercontent.com/2702b24e533c011f20d22aaf8c3a8d481f37dcea/68747470733a2f2f6173736574732d63646e2e6769746875622e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323562362e706e67" height="20" width="20" align="absmiddle" data-canonical-src="https://assets-cdn.github.com/images/icons/emoji/unicode/25b6.png"></a></p>