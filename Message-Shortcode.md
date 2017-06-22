## Info

Displays a notification message.

<br>

## Example

```
[wm_message title="Optional message title" color="warning" size="l" icon="icon-class"]
Message text here.
[/wm_message]
```

<br>

## Parameters

_Please note that **you can omit parameters with empty values** when writing the shortcode._ 

| Parameter | Type | Value&nbsp;example&emsp;&emsp;&emsp; | Description |
|---|---|---|---|
| `class` | [_string_](http://php.net/manual/en/language.types.string.php) | `my-class` | Adds a custom [CSS class(es)](https://www.w3schools.com/cssref/sel_class.asp) onto shortcode wrapper. |
| `color` | _predefined_ | `accent`, `error`, `info`, `success` or `warning` | The values actually depend on the theme you are using. The theme might support some custom set of colors. Anyway, you can use whatever value here and style it later using some custom CSS. |
| `heading_tag` | _predefined_  | `h2`, `h3`, `h4`, `h5` or `h6` | Sets the caption [HTML heading tag](https://www.w3schools.com/tags/tag_hn.asp) for headings cascade control (for better [accessibility](https://codex.wordpress.org/Accessibility)). |
| `icon` | [_string_](http://php.net/manual/en/language.types.string.php) | `icon-class` | Use one of predefined icons classes here. For the complete list of icons (and their classes) please see **Appearance &raquo; Icon Font** in your WordPress dashboard (_your theme has to support this feature_). |
| `size` | _predefined_ | `s` (small), `m` (medium), `l` (large) or `xl` (extra large) | Sets the button size. You can also set empty value (this is default, actually), which basically stands for `m`. |
| `title` | [_string_](http://php.net/manual/en/language.types.string.php) | `Title text` | Optional message title text. |

<br>

## Compatibility

**Please, make sure your theme supports this shortcode, before using it.**  
Some themes may not be compatible with certain shortcodes as they may use different approach to displaying similar elements. In that case the shortcode is displays in its raw code format on your website front-end.

<br>
