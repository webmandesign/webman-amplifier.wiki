## Info

Displays a divider horizontal line or empty space. Separates elements vertically.

<br>

## Example

```
[wm_divider appearance="double-line" space_before="100" space_after="100" /]
```

<br>

## Parameters

_Please note that **you can omit parameters with empty values** when writing the shortcode._ 

| Parameter | Type | Value&nbsp;example&emsp;&emsp;&emsp; | Description |
|---|---|---|---|
| `appearance` | _predefined_  | `dashed`, `dotted`, `double-line`, `line` or `whitespace` | This actually depends on the styles your theme supports, but usually the example values are supported. `whitespace` will not display a line, just a gap, an empty space. All other values are related to divider line style. |
| `class` | [_string_](http://php.net/manual/en/language.types.string.php) | `my-class` | Adds a custom [CSS class(es)](https://www.w3schools.com/cssref/sel_class.asp) onto shortcode wrapper. |
| `space_after` | [_integer_](http://php.net/manual/en/language.types.integer.php) | `0`, `120`, or even `-` | The space size in pixels. If you set `-`, the theme's default value is used. |
| `space_before` | [_integer_](http://php.net/manual/en/language.types.integer.php) | `0`, `120`, or even `-` | The space size in pixels. If you set `-`, the theme's default value is used. |

<br>

## Compatibility

**Please, make sure your theme supports this shortcode, before using it.**  
Some themes may not be compatible with certain shortcodes as they may use different approach to displaying similar elements. In that case the shortcode is displays in its raw code format on your website front-end.

<br>
