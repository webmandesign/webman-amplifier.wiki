## Info

Displays tabs.  
You can display tabs in multiple layouts (on top or on sides) and also with a tour (navigation guiding from one tab to another).

<br>

## Example

This shortcode is a wrapper for an additional [`item` child shortcode](/webmandesign/webman-amplifier/wiki/Item-Shortcode) and requires it to work properly.  
Use both shortcodes to create a full tabs element, such as:

```
[wm_tabs active="1" layout="left" tour="1"]
[wm_item title="First tab"]
Tab text here.
[/wm_item]
[wm_item title="Second tab"]
Tab text here.
[/wm_item]
[wm_item title="Last tab"]
Tab text here.
[/wm_item]
[/wm_tabs]
```

Add as many `item` sub-shortcodes as you need. Each item represents a tab.

<br>

## Parameters

_Please note that **you can omit parameters with empty values** when writing the shortcode._ 

| Parameter | Type | Value&nbsp;example&emsp;&emsp;&emsp; | Description |
|---|---|---|---|
| `active` | [_integer_](http://php.net/manual/en/language.types.integer.php) | `0`, `1`, `2`,&hellip; | Order number of the tab to be shown by default. For example, `1` stands for first tab shown. |
| `class` | [_string_](http://php.net/manual/en/language.types.string.php) | `my-class` | Adds a custom [CSS class(es)](https://www.w3schools.com/cssref/sel_class.asp) onto shortcode wrapper. |
| `layout` | _predefined_ | `top`, `left` or `right` | Sets the tabs layout, default is `top`. |
| `tour` | [_boolean_](http://php.net/manual/en/language.types.boolean.php) | `0` (false) or `1` (true) | Enables or disables a tour - navigation guiding from one tab to another. |

<br>

## Compatibility

**Please, make sure your theme supports this shortcode, before using it.**  
Some themes may not be compatible with certain shortcodes as they may use different approach to displaying similar elements. In that case the shortcode is displays in its raw code format on your website front-end.

<br>
