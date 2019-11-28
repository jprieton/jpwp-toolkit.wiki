# Filters

> **Important:** This documentation is still under construction, some filters may be missing  or not fully documented

## jpwp_toolkit_social_network_links

Filters the array of list of social network links that can be edited in the **Social** page of the **Settings** section in the WordPress admin.

```php
apply_filter('jpwp_toolkit_social_network_links', $networks );
```
**$networks** _(array)_ <br>
The `keyword => label` array of social networks.

**return** _(array)_ <br>
The updated social network array

The following example the code adds the Github field.
```php
function add_github_link($networks) {
  $networks['github'] = 'Github';
  return $networks;
}

add_filter('jpwp_toolkit_social_network_links', 'add_github_link');
```
