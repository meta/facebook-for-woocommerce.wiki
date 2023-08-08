## Prerequisites and Reading

#### GitFlow

We use the GitFlow branching model. Check out the Pb0Spc-cM-p2 if you haven't already.

#### Woorelease

*woorelease* is used to deploy to WooCommerce.com: <https://github.com/woocommerce/woorelease>

**⚠ IMPORTANT** Some Woorelease pre-configuration is necessary:
- Download the `woorelease.zip` from [the latest release](https://href.li/?https://github.com/woocommerce/woorelease/releases/latest), then unzip the archive and install the `woorelease.phar` to use locally.      
- <https://github.com/woocommerce/woorelease/wiki/Prerequisites>
   - Retrieve the Ventures WooCommerce.com API Keys (Secret store → "Team Ventures – WooCommerce.com").
   - Generate your own [GitHub API Keys](https://github.com/settings/tokens).
   - Ensure you have your SSH keys [added to GitHub](https://github.com/settings/keys), as Woorelease uses SSH to clone repos.

#### SVN

Ensure you have `svn` installed on your system by running `which svn`. For macOS, `svn` can be installed (if missing) using `brew install svn`.

SVN requires the following to be present in the `~/.subversion/servers` file:

```ini
[groups]
wporgplugins = plugins.svn.wordpress.org
 
[wporgplugins]
username = woocommerce
store-passwords = no
```

You will likely need to have the `woocommerce` WordPress.org password on hand for your first release.

## Release basics

We use GitHub workflow to automate the process. You will still need to use `woorelease` locally and do a few steps manually in GitHub.

1. Go to [Actions > Prepare New Release](https://github.com/woocommerce/facebook-for-woocommerce/actions/workflows/prepare-release.yml).
2. Open the _"Run workflow"_ dropdown, fill in the details, and click _"Run workflow"_ button.
   ![image](https://github.com/woocommerce/pinterest-for-woocommerce/assets/17435/0ecb0189-28ea-48db-bd10-844936fd66ca)



3. Wait for the new release PR to be created by the _github-actions[bot]_.
4. Follow the steps from the new PR.