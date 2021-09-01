## Prerequisites

* Ensure you have `svn` installed on your system by running `which svn`. For macOS, `svn` can be installed (if missing) using `brew install svn`.
* Ensure you have [Woorelease](https://github.com/woocommerce/woorelease/blob/develop/README.md) installed and configured.

In this guide, we will assume that the Woorelease script is aliased to `wr`.

SVN requires the following to be present in the `~/.subversion/servers` file:

```ini
[groups]
wporgplugins = plugins.svn.wordpress.org
 
[wporgplugins]
username = automattic
store-passwords = no
```

## Preparing the release

1. Create a `release/X.X.X` branch based off `master`. Copy the URL for the branch from GitHub for use later (e.g. `https://github.com/woocommerce/facebook-for-woocommerce/tree/release/X.X.X`)
2. Ensure the `readme.txt` and `changelog.txt` files have changelog entries for the changes included in the new version (note the header formatting difference in `readme.txt`)
    * In the `readme.txt` file the heading format is `= X.X.X - 2021-xx-xx =`
    * In the `changelog.txt` file the heading format is `2021-xx-xx - version X.X.X`
3. Using the URL from step 1, run `wr simulate --product_version=X.X.X https://github.com/woocommerce/facebook-for-woocommerce/tree/release/X.X.X`
4. Validate that there are no errors generated from the `simulate` command.

## Deploy

Deployment involves substituting the `simulate` command with the `release` command:

```shell
wr release --product_version=X.X.X https://github.com/woocommerce/facebook-for-woocommerce/tree/release/X.X.X
```

If you encounter an error with the SVN portion of the process, it's possible that you need to clear out the SVN cache:

```shell
rm -rf ~/.subversion/auth/
```

If an error occurs during the `release` command above due to SVN, you can re-run just the release portion:

```shell
wr wporg:release --product_version=X.X.X --release https://github.com/woocommerce/facebook-for-woocommerce/tree/release/X.X.X
```

## After deploy

1. Confirm the release deployed correctly to [GitHub](https://href.li/?https://github.com/woocommerce/facebook-for-woocommerce/releases) and [WPORG](https://href.li/?https://wordpress.org/plugins/facebook-for-woocommerce/).
    * Ensure you can download and install the latest release from WPORG and WCCOM. 
    * We’ve had an issue where the release tag (e.g. 2.6.1) wasn’t present in the svn `tags/` folder.
2. Merge the release PR. 
3. Close the release milestone.
5. Publish any documentation updates relating to the release:
    * [User documentation](https://href.li/?https://docs.woocommerce.com/document/facebook-for-woocommerce) 
    * [Any changes to privacy/tracking](https://href.li/?https://woocommerce.com/usage-tracking/)
