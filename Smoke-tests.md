Use this guide to run smoke tests on the plugin. You can copy and paste this into a new GitHub issue for carrying out compatibility testing work. If there's a common use case or cause of errors that's not included, please add it!

After each step during testing, be sure to check the debug logs as well as the browser console for errors, warnings or notices.

Prerequisites: Facebook account, WooCommerce store with existing products and categories. (For example, see [Importing WooCommerce Sample Data](https://docs.woocommerce.com/document/importing-woocommerce-sample-data/)).

Note:

1. If you are creating a new Facebook account, you will need to wait one hour before you can proceed to create a new Facebook business account.

2. It seems like the plugin does not work very well with "External/Affiliate product", so when you are doing the following testing, the product and category mentioned below should not be related to "External/Affiliate product" (the product does not have a "Facebook" tab in the Edit Product > Product data section); "Simple product" or "Variable product" would work fine.

- [ ] Activate/deactivate the plugin.
- [ ] Connect to a Facebook business account.
- [ ] Enable "Log plugin events for debugging" after connecting an account.
- [ ] Product Sync tab
    - [ ] Click "Sync Products" and confirm everything syncs to Facebook (commerce > catalog > items)
    - [ ] Choose a category to exclude.
    - [ ] Change a product's name and save
    - [ ] Change a variable product's name + price, and save.
    - [ ] Add a new product
        - [ ] Use the excluded category
        - [ ] Confirm a warning notice pops up on the edit page when saving:  
          "This product belongs to a category or tag that is excluded from the Facebook catalog sync"
        - [ ] Choose not to save, then remove the excluded category.
    - [ ] Confirm that the changed product name and new product are synced to Facebook after saving.
    - [ ] Change the new product to Do Not Sync on Product Edit > Product Data > Facebook > "Unsync and delete".
    - [ ] After saving, confirm that it's no longer listed on Facebook.
    - [ ] Go to WooCommerce > Settings > Products > Inventory. `wp-admin/admin.php?page=wc-settings&tab=products&section=inventory`
    - [ ] Check the "Enable stock management" option and Save changes.
    - [ ] Go to a product and mark it as out of stock (Inventory > Manage stock. Quantity: `0`. Backorders `Do not allow`)
    - [ ] Save the product, then confirm on Facebook that the product now shows as out of stock.
    - [ ] Bump the stock quantity to 20 in WooCommerce, and add some Facebook attributes (Facebook Description and Facebook Price, for example).
    - [ ] Save and confirm the product is back in stock on Facebook, and the attributes have been updated (click the product, and then "View More Fields").
- [ ] Product Sets tab
    - [ ] Create a new set.
    - [ ] Add an existing category that has products.
    - [ ] Go to Facebook commerce > catalog > sets and confirm the set is there and has the expected products.
    - [ ] Create a new set and add only the excluded category from above.
    - [ ] Click on the new product set, and confirm that there is an error "Facebook for WooCommerce error: Cannot create an empty product set".
    - [ ] Go to Facebook commerce > catalog > sets and confirm the new product set is not there.
- [ ] Messenger tab
    - [ ] Enable messenger
    - [ ] Go to the public store and confirm the chat loads
