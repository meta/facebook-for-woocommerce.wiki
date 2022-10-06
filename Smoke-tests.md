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

## Connect to Facebook Business Account

### Prerequisites

- [ ] You are not connected to Facebook.

### Test

- [ ] Business account details are shown after connecting to Facebook.
- [ ] Page, Pixel and Business Account IDs are all present.
- [ ] Catalog Name link is present and links to Facebook Catalog.

### Details

Open Marketing > Facebook >> Connection and make sure you are not yet connected to Facebook. If you are, please disconnect first.

<img width="1728" alt="Facebook_for_WooCommerce_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/194329234-0c06b9fa-8bda-407f-96e2-f1667b26c028.png">

Click Get Started (blue button) to start Facebook connection process. Follow official documentation regarding connection process which can be found here [Getting Started](https://woocommerce.com/document/facebook-for-woocommerce/#getting-started)

After connecting to Facebook Business Account you should see the page filled with data from your account.
Page, Pixel and Business Account must display corresponding IDs. Catalog name must be clickable and link to Facebook Catalog.

<img width="1728" alt="Facebook_for_WooCommerce_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/194329629-c00b036b-d5b7-40be-b96e-b943ef7d760a.png">

## Product sync

### Test

- [ ] Clicking "Sync products" syncs products to Facebook Catalog.
- [ ] Excluding a Category will exclude products from the category being synced to Facebook Catalog and show the popup.
- [ ] New products added to the excluded Category aren't synced to Facebook Catalog and the message is shown.

### Details

Open Marketing > Facebook >> Product sync

<img width="1728" alt="Facebook_for_WooCommerce_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/194391934-a59e8353-0f58-4db3-a249-b99f7454cbf2.png">

Pick a Category to exclude products from.

<img width="1728" alt="Facebook_for_WooCommerce_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/194392515-508dd3c6-2e69-425c-ae31-47d5cff57518.png">

If you have products from the selected category already synced to Facebook, the message should appear.

<img width="1728" alt="Facebook_for_WooCommerce_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/194393640-0c44dfc3-63a6-4f6f-807b-ed9f35d9ddc4.png">

Trying to sync a product from the excluded category will show the message and the product will not be synced to Facebook Catalog.

<img width="1728" alt="Fullscreen_06_10_2022__22_37" src="https://user-images.githubusercontent.com/9010963/194403809-01c5acb2-cba8-4175-8091-72ba2284d558.png">

## Edit Simple Product

### Prerequisites

- [ ] A Simple Product synced to Facebook Catalog.

### Test

- [ ] Editing the product name will sync the change to Facebook Catalog.

### Details

Open Products > All Products. You should see some products synced to Facebook from the previous steps (when testing Marketing > Facebook >> Product sync). If not, choose any of Simple Products you have in your Catalog and sync it to Facebook Catalog.

<img width="1728" alt="Products_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/194394937-21592e68-c734-430e-b5c4-d6f8cb5d290a.png">

Syncing Simple Product to Facebook Catalog.

<img width="1728" alt="Fullscreen_06_10_2022__22_04" src="https://user-images.githubusercontent.com/9010963/194397490-e9f7981d-b680-479d-af31-7ccb1519904b.png">

