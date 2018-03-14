## Info

Displays list of posts of any post type.  
You can enable a filter for displayed posts, or display posts in a carousel.

<br>

## Example

Displays 4 newest Posts tagged with "My tag" (tag slug should be `my-tag`) in 4 columns:

```
[wm_posts post_type="post" columns="4" count="4" taxonomy="post_tag:my-tag" /]
```

Displays filtered Projects ordered by name in 3 columns (filter is set from Project Categories in this case):

```
[wm_posts post_type="wm_projects" order="name" columns="3" count="60" filter="project_category" /]
```

<br>

## Parameters

_Please note that **you can omit parameters with empty values** when writing the shortcode._ 

| Parameter | Type | Value&nbsp;example&emsp;&emsp;&emsp; | Description |
|---|---|---|---|
| `class` | [_string_](http://php.net/manual/en/language.types.string.php) | `my-class` | Adds a custom [CSS class(es)](https://www.w3schools.com/cssref/sel_class.asp) onto shortcode wrapper. |
| `columns` | _predefined_ | `1`, `2`, `3`, `4`, `5` or `6` | Number of columns items are displayed in. |
| `count` | [_integer_](http://php.net/manual/en/language.types.integer.php) | `6` | Number of items to display. From performance perspective it is not recommended to use a value of `-1` to display all items, instead use `50`, for example. |
| `filter` | [_string_](http://php.net/manual/en/language.types.string.php) | `taxonomy_name` or `taxonomy_name:term_slug` | If set, it enables the posts list filtering. You can use any taxonomy for filtering, but make sure the taxonomy is related to the post type you are displaying. For example, you can set `category` or `post_tag` for default WordPress Posts. You can further specify to display a filter from sub-categories of a specific parent category if you set a parent category slug, such as `category:parent-category-slug-here` (this logic can be applied for any hierarchical taxonomy).  |
| `filter_layout` | [_string_](http://php.net/manual/en/language.types.string.php) | `masonry` | The filter uses Isotope JavaScript library and you can optionally set [its layout](https://isotope.metafizzy.co/layout-modes.html) here. |
| `heading_tag` | _predefined_  | `h2`, `h3`, `h4`, `h5` or `h6` | Sets the caption [HTML heading tag](https://www.w3schools.com/tags/tag_hn.asp) for headings cascade control (for better [accessibility](https://codex.wordpress.org/Accessibility)). |
| `image_size` | _predefined_  | `thumbnail` | One of image sizes registered on your WordPress site. |
| `no_margin` | [_boolean_](http://php.net/manual/en/language.types.boolean.php) | `0` (false) or `1` (true) | Removes or minimizes the gap between the items. Your theme must provide the related styles. |
| `order` | _predefined_  | `custom`, `menuasc`, `menudesc`, `name`, `new`, `old` or `random` | Sets the order in which posts display. Default is `new`. The `custom` is synonym for `menuasc`. Also, it is not really recommended to use `random` as it slows down your website performance. |
| `pagination` | [_boolean_](http://php.net/manual/en/language.types.boolean.php) | `0` (false) or `1` (true) | Whether to display a multi-page navigation ([pagination](https://en.wikipedia.org/wiki/Pagination)). |
| `post_type` | [_string_](http://php.net/manual/en/language.types.string.php) | Any existing post type of your WordPress website, such as `post` or `page`. | Use your website post type IDs (you can [get it from your WordPress dashboard when editing a post type](http://easycaptures.com/fs/uploaded/1073/2143744936.jpg)). |
| `related` | [_string_](http://php.net/manual/en/language.types.string.php) | `taxonomy_name` | If you display the shortcode on a single post page, you may use it for displaying related posts. Just specify the taxonomy that should be used for the relation. The taxonomy must be related to the post type you are using. You can use `category` for default WordPress Posts, for example. This is optional parameter. |
| `scroll` | [_integer_](http://php.net/manual/en/language.types.integer.php) | `0` or `1` or `5000` | Enables horizontal carousel scrolling. `0` stands for disabled, `1` enables manual carousel, `1000` and more enables automatic carousel where the value sets the carousel pause in milliseconds (so, `5000` sets the carousel pause to 5 seconds, for example). Default is `0`. |
| `taxonomy` | [_string_](http://php.net/manual/en/language.types.string.php) | `taxonomy_name:term-slug` | If you specify this parameter, only posts from specific term of a specific taxonomy are going to be displayed. You can use it to display default WordPress Posts from a specific category, for example. In that case you would set `category:my-category-slug` value. Please note that the taxonomy must be related to the post type you are displaying. |

<br>

## Compatibility

**Please, make sure your theme supports this shortcode, before using it.**  
Some themes may not be compatible with certain shortcodes as they may use different approach to displaying similar elements. In that case the shortcode is displays in its raw code format on your website front-end.

<br>
