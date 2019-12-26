## Top Navigation

### Add New Tab 

You may use `anycomment/admin/tabs` filter to add new tab into the list. 

Here is an example taken from [AnyComment Analytics](https://github.com/bologer/anycomment-analytics) plugin:


```php
add_filter('anycomment/admin/tabs', function ($tabs, $active_tab) {
    $tabs['analytics'] = [
        'url'      => menu_page_url($_GET['page'], false) . '&tab=analytics',
        'text'     => __('Analytics', 'anycomment-analytics'),
        'callback' => ANYCOMMENT_ANALYTICS_ABSPATH . '/templates/graphs',
    ];

    return $tabs;
}, 11, 2);
```