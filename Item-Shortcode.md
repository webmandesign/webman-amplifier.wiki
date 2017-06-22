## Info

This is a child shortcode required to be used inside the [`accordion`](/webmandesign/webman-amplifier/wiki/Accordion-Shortcode) and [`tabs`](/webmandesign/webman-amplifier/wiki/Tabs-Shortcode) shortcode. It does not work on its own.

<br>

## Example

```
[wm_item title="Title text" tags="Tag one, Tag two" icon="icon-class" heading_tag="h3"]
Item text. Will become an accordion section, or a tab.
[/wm_item]
```

<br>

## Parameters

_Please note that **you can omit parameters with empty values** when writing the shortcode._ 

| Parameter | Type | Value&nbsp;example&emsp;&emsp;&emsp; | Description |
|---|---|---|---|
| `icon` | [_string_](http://php.net/manual/en/language.types.string.php) | `icon-class` | Use one of predefined icons classes here. For the complete list of icons (and their classes) please see **Appearance &raquo; Icon Font** in your WordPress dashboard (_your theme has to support this feature_). |
| `heading_tag` | _predefined_  | `h2`, `h3`, `h4`, `h5` or `h6` | Sets the item title [HTML heading tag](https://www.w3schools.com/tags/tag_hn.asp) for headings cascade control (for better [accessibility](https://codex.wordpress.org/Accessibility)). Although, the title might be (accessibly) hidden, you should always set this properly. |
| `tags` | [_string_](http://php.net/manual/en/language.types.string.php) | `A tag`, or even multiple tags, such as `Tag one, Tag two` | If you set tag(s) for an item, you can filter items in [`accordion` shortcode](/webmandesign/webman-amplifier/wiki/Accordion-Shortcode). When setting multiple tags, separate them with `, ` (a comma and space). |
| `title` | [_string_](http://php.net/manual/en/language.types.string.php) | `Item title` | The title will determine the [accordion section caption](/webmandesign/webman-amplifier/wiki/Accordion-Shortcode) or [tab caption](/webmandesign/webman-amplifier/wiki/Tabs-Shortcode). You should always set it. |

<br>

## Compatibility

**Please, make sure your theme supports this shortcode, before using it.**  
Some themes may not be compatible with certain shortcodes as they may use different approach to displaying similar elements. In that case the shortcode is displays in its raw code format on your website front-end.

<br>
