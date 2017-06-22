## Info

Displays date when the last post (or custom post type) was added.

<br>

## Example

```
[wm_last_update post_type="post" /]
```

<br>

## Parameters

_Please note that **you can omit parameters with empty values** when writing the shortcode._ 

| Parameter | Type | Value&nbsp;example&emsp;&emsp;&emsp; | Description |
|---|---|---|---|
| `class` | [_string_](http://php.net/manual/en/language.types.string.php) | `my-class` | Adds a custom [CSS class(es)](https://www.w3schools.com/cssref/sel_class.asp) onto shortcode wrapper. |
| `format` | [_string_](http://php.net/manual/en/language.types.string.php) | [PHP date format](http://php.net/manual/en/function.date.php) | Not really needed to set up as it defaults to **Settings &raquo; General &raquo _"Date Format"_** WordPress setting. |
| `post_type` | [_string_](http://php.net/manual/en/language.types.string.php) | Any existing post type of your WordPress website, such as `post` or `page`. | Use your website post type IDs (you can [get it from your WordPress dashboard when editing a post type](http://easycaptures.com/fs/uploaded/1073/2143744936.jpg)). |

<br>

## Compatibility

**Please, make sure your theme supports this shortcode, before using it.**  
Some themes may not be compatible with certain shortcodes as they may use different approach to displaying similar elements. In that case the shortcode is displays in its raw code format on your website front-end.

<br>
