# The WordPress Plugin repo
The plugin can be added to any WordPress installation through the official WordPress plugin directory. Plugins are submitted to, and updated in, the directory using an SVN repo created and maintained by the WordPress organization.

* The URL for the Stock Dependencies for WooCommerce plugin repo is `https://plugins.svn.wordpress.org/wc-stock-dependencies`

## Repo structure
There are four directories created by default in the plugin repo:
* assets - this contains images and icons used in the plugin directory listing only and does not contain any plugin assets
* branches - this "is a place that you can use to store branches of the plugin" and the WordPress.org system does not use the branches directory for anything at all. Since we're using our own git repo to manage the development of the plugin, this directory will remain empty.
* tags - this is where we put versions of the plugin at some specific point in time. Each release will have a subdirectory with the name of it's version number and a copy of all the plugin files from that release. The files in each release directory are not updated with later releases.
* trunk - this is where the plugin code changes are saved and tracked in SVN. Once the changes for a plugin release have been saved in git and tested, the updated files will be copied from the git repo into the trunk directory, overwriting the files from the previously release.

The repo directory structure will look similar to this:
```
assets/
branches/
tags/
├── 1.0/
trunk/
```
# Updating the plugin

## Update readme.txt
1. Update the plugin version number in the file header beside the label `Stable tag`:
```
Contributors: KevinMcCall
Tags: woocommerce,stock,dependencies,product,simple,variation,inventory,dependency
Requires at least: 5.0
Tested up to: 5.4
Stable tag: 1.0
Requires PHP: 7.0
License: MIT
License URI: https://github.com/kmac420/stock-dependencies-for-woocommerce/blob/master/LICENSE
```
2. At a minimum, update the Changelog section using the WordPress plugin [readme document standard](https://wordpress.org/plugins/readme.txt), e.g.
```
== Changelog ==

= 1.0 =
* Initial release of Stock Dependencies for WooCommerce
```
## Update wc-stock-dependencies.php
Update the plugin version number in the comment at the beginning of the plugin file wc-stock-dependencies.php:
```
/*
Plugin Name: Stock Dependencies for WooCommerce
Plugin URI: https://github.com/kmac420/stock-dependencies-for-woocommerce
Description: Make the products and variations in your WooCommerce store dependent on the inventory of your other products or variations with Stock Dependencies for WooCommerce.
Version: 1.1.1
Author: Kevin McCall
Author URI: https://kef.ca
License: MIT
License URI: https://github.com/kmac420/stock-dependencies-for-woocommerce/blob/master/LICENSE
WC requires at least: 4.0
WC tested up to: 4.2
*/
```
## Commit changes
To update the Stock Dependencies for WooCommerce plugin, the following steps are needed:
1. Once the plugin code changes are complete and committed to the stock-dependencies-for-woocommerce git repo, the plugin code is copied to your local SVN repo:
```shell
# Dry-run the rsync first
$ rsync -v --dry-run --delete --archive --exclude vendor --exclude node_modules --exclude tests --exclude composer.\* --exclude phpcs.xml --exclude phpunit.\* ~/Documents/GitHub/stock-dependencies-for-woocommerce/wc-stock-dependencies/* trunk

# Actual rsync for trunk
$ rsync -v --delete --archive --exclude vendor --exclude node_modules --exclude tests --exclude composer.\* --exclude phpcs.xml --exclude phpunit.\* ~/Documents/GitHub/stock-dependencies-for-woocommerce/wc-stock-dependencies/* trunk

# rsync for assets
$ rsync --archive --delete ~/Documents/GitHub/stock-dependencies-for-woocommerce/assets/* assets
```
2. Create a directory for the release in the `tags` subdirectory:
```
cd /path/to/svn/repo && mkdir tags/X.Y.Z
```
3. Copy the plugin files into the new release directory:
```
cp -r /path/to/svn/repo/trunk/wc-stock-dependencies /path/to/svn/repo/tags/X.Y.Z/
```
4. Add changes to SVN and commit
```
cd /path/to/svn/repo
svn add trunk
svn add tags/X.Y.Z
svn commit -m "vX.Y.Z"
```