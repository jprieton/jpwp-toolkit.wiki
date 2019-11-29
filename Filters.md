> **Important:** This documentation is still under construction, some filters may be missing  or not fully documented

## jpwp_toolkit_social_network_links

Filters the array of list of social network links that can be edited in the **Social** page of the **Settings** section in the WordPress admin.

```php
apply_filter('jpwp_toolkit_social_network_links', array $networks );
```
**$networks** _(array)_ <br>
The `keyword => label` array of social networks.

**return** _(array)_ <br>
The updated social network array

The following example the code adds the GitHub field.
```php
function add_github_link($networks) {
  $networks['github'] = 'GitHub';
  return $networks;
}

add_filter('jpwp_toolkit_social_network_links', 'add_github_link');
```
