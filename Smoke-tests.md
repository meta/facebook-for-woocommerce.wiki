Use this guide to run smoke tests on the plugin. You can copy and paste this into a new GitHub issue for carrying out compatibility testing work. If there's a common use case or cause of errors that are not included, please add it!

After each step during testing, be sure to check the debug logs as well as the browser console for errors, warnings or notices.

Prerequisites: Facebook account, WooCommerce store with existing products and categories. (For example, see [Importing WooCommerce Sample Data](https://docs.woocommerce.com/document/importing-woocommerce-sample-data/)).

Note:

1. If you are creating a new Facebook account, you will need to wait one hour before you can proceed to create a new Facebook business account.

2. It seems like the plugin does not work very well with "External/Affiliate product", so when you are doing the following testing, the product and category mentioned below should not be related to "External/Affiliate product" (the product does not have a "Facebook" tab in the Edit Product > Product data section); "Simple product" or "Variable product" would work fine.

- [ ] Activate/deactivate the plugin.
- [ ] Connect to a Facebook business account.
- [ ] Enable "Log plugin events for debugging" after connecting an account.

# Tests list

Use the list below as a short reference and/or copy it and use it as a checklist when performing your tests.

### WooCommerce Activation Check

#### Tests

- [ ] Install and activate the plugin with WooCommerce de-activated.
- [ ] Install and activate the plugin with WooCommerce activated.


***


### Connect to Facebook Business Account

#### Prerequisites

- [ ] Facebook is not connected.

#### Tests

- [ ] Business account details are shown after connecting to Facebook and aren't empty.
- [ ] Catalog Name link is present and links to Facebook Catalog.

### Product sync

#### Tests

- [ ] Clicking "Sync products" syncs products to Facebook Catalog.
- [ ] Excluding a Category will exclude products from the category being synced to Facebook Catalog and show the popup.
- [ ] New products added to the excluded Category aren't synced to Facebook Catalog and the message is shown.

### New Simple Product

#### Tests

- [ ] Adding new Simple Product should sync the product to Facebook.
- [ ] Adding new Simple Product to Facebook Product sync excluded Category should show a message.

### New Variable Product

#### Tests

- [ ] Adding new Variable Product with attributes should sync to Facebook.

### Simple Product

#### Prerequisites

- [ ] A Simple Product synced to Facebook Catalog.
- [ ] Go to WooCommerce > Settings > Products > Inventory, enable "Hide out of stock items from the catalog" and Save changes.

#### Tests

- [ ] Edited the product name and description will sync to Facebook Catalog.
- [ ] Edited product price will sync to Facebook Catalog.
- [ ] Facebook price will sync to Facebook Catalog and overwrite the regular price.
- [ ] Zero stock quantity should remove a product from Facebook Catalog.
- [ ] Positive stock quantity should put the product back to Facebook Catalog.
- [ ] 'Do not sync' a product and confirm it is removed from Facebook Catalog (after clicking the correct option on the popup).

### Simple Virtual Product

#### Tests

- [ ] Sync virtual product will sync and hide the product on Facebook.

### Variable Product

#### Prerequisites

- [ ] Facebook synced Variable Product.

#### Tests

- [ ] Adding product variations from multiple product attributes should sync to Facebook.
- [ ] Managing stock for a variation and setting stock quantity to zero should remove the product from Facebook.
- [ ] [FAILING] Managing stock for a variation and setting stock quantity to a positive non-zero value should add the product variation to Facebook Catalog Items.
- [ ] Managing stock for variable product at product level should remove the product and all its variations from Facebook.
- [ ] [FAILING] Managing stock for variable product at product level with a positive `Stock quantity` should add an out of stock product back into Facebook Catalog.

### Product Set

#### Prerequisites

- [ ] A Category with products synced to Facebook.
- [ ] A Category with products not synced to Facebook.
- [ ] A Category with products either synced, partially synced or not synced to Facebook.

#### Tests

- [ ] Facebook Set from a Category syncs to Facebook.
- [ ] Facebook Set from excluded Category does not sync to Facebook.
- [ ] [FAILING] Facebook Set from a Category with no products synced to Facebook. (Known issue that no longer seems to appear)

### Messenger

#### Tests

- [ ] Enable Messenger and confirm the chat widget loads.
- [ ] Disable Messenger and confirm no chat widget present.

### Product Feed

#### Prerequisites

- [ ] At least one product synced to Facebook with a status of `Sync and show` or `Sync and hide`.

#### Tests

- [ ] Check Product feed file exists.
- [ ] Check Product Feed has all the products synced to Facebook.
- [ ] Update one of the products and check the changes populated to the feed file.


# Detailed Test Instructions

Below you will find detailed instructions on how to perform each individual test with screens and details.

## Connect to Facebook Business Account

### Prerequisites

- [ ] Facebook is not connected.

### Test

- [ ] Business account details are shown after connecting to Facebook and aren't empty.
- [ ] Catalog Name link is present and links to Facebook Catalog.

### Details

#### Business account details are shown after connecting to Facebook and aren't empty.

<img width="1728" alt="Facebook_for_WooCommerce_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/194329234-0c06b9fa-8bda-407f-96e2-f1667b26c028.png">

Click Get Started (blue button) to start Facebook connection process. Follow official documentation regarding connection process which can be found here [Getting Started](https://woocommerce.com/document/facebook-for-woocommerce/#getting-started)

After connecting to Facebook Business Account you should see the page filled with data from your account.
Page, Pixel and Business Account must display corresponding IDs. 

#### Catalog Name link is present and links to Facebook Catalog.

Catalog section contains a link which represents Facebook Catalog name and links to Facebook Catalog.

<img width="1728" alt="Facebook_for_WooCommerce_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/194329629-c00b036b-d5b7-40be-b96e-b943ef7d760a.png">

## Product sync

### Test

- [ ] Clicking "Sync products" syncs products to Facebook Catalog.
- [ ] Excluding a Category will exclude products from the category being synced to Facebook Catalog and show the popup.
- [ ] New products added to the excluded Category aren't synced to Facebook Catalog and the message is shown.

### Details

#### Clicking "Sync products" syncs products to Facebook Catalog.

Clicking Sync products should sync product to Facebook Catalog.

<img width="1728" alt="Facebook_for_WooCommerce_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/194391934-a59e8353-0f58-4db3-a249-b99f7454cbf2.png">

To check if product were synced click the Catalog name and follow the link to Facebook Catalog Items page to see the items.

<img width="1728" alt="Facebook_for_WooCommerce_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/194556742-901fdc44-b334-438e-9db3-a37b09877976.png">

Facebook Catalog Items

<img width="1728" alt="WooCommerce_Account" src="https://user-images.githubusercontent.com/9010963/194557601-6a07720e-e816-4f8d-a37f-45572b490bd0.png">

Note: You see image warnings because the image provided was made from local installation and image urls aren't accessible from the internet.

#### Excluding a Category will exclude products from the category being synced to Facebook Catalog and show the popup.

Pick a Category to exclude products from.

<img width="1728" alt="Facebook_for_WooCommerce_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/194392515-508dd3c6-2e69-425c-ae31-47d5cff57518.png">

If you have products from the selected category already synced to Facebook, the message should appear.

<img width="1728" alt="Facebook_for_WooCommerce_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/194393640-0c44dfc3-63a6-4f6f-807b-ed9f35d9ddc4.png">

#### New products added to the excluded Category aren't synced to Facebook Catalog and the message is shown.

Trying to sync a product from the excluded category will show the message and the product will not be synced to Facebook Catalog.

<img width="1728" alt="Fullscreen_06_10_2022__22_37" src="https://user-images.githubusercontent.com/9010963/194403809-01c5acb2-cba8-4175-8091-72ba2284d558.png">

## New Simple Product

### Test

- [ ] Adding new Simple Product should sync the product to Facebook.
- [ ] Adding new Simple Product to Facebook Product sync excluded Category should show a message.

### Details

#### Adding new Simple Product should sync the product to Facebook.

Create new product and fill the required fields.

<img width="1728" alt="Add_new_product_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/195037386-4cd6bc16-899d-4250-a3f9-336720c7577a.png">

❗ **Confirm** that the new product is set to `Sync and show in catalog` by default (see [#2473](https://github.com/woocommerce/facebook-for-woocommerce/pull/2473))

Publish the product and see Facebook Product Sync box on the right has Facebook product ID.

<img width="294" alt="Edit_product_“New_product”_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/195037619-029939e5-e83a-489e-bdb7-7926f588c5ae.png">

Open Facebook Commerce Manager and see the product synced.

<img width="1728" alt="_1__WooCommerce_Account" src="https://user-images.githubusercontent.com/9010963/195037871-925655d1-54ca-4058-87bc-4961f0c139ee.png">

#### Adding new Simple Product to Facebook Product sync excluded Category should show a message.

Exclude a Category from Facebook Product sync.

<img width="1728" alt="Facebook_for_WooCommerce_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/195019771-c07cac81-ad19-4237-b1c9-ad4c0c0bd03e.png">

Add a new product to the one of Facebook Product sync excluded categories.

<img width="1728" alt="Add_new_product_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/195019489-b77ca8b1-6963-4f63-b75b-9281e64f011c.png">

You should see a message suggesting to Go to Settings and enable the Category for Facebook Product sync.

<img width="1728" alt="Add_new_product_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/195019919-e9c32f45-1739-474d-adf9-548a45ab8b80.png">

## New Variable Product

### Test

- [ ] Adding new Variable Product with attributes should sync to Facebook.

### Details

#### Adding new Variable Product with attributes should sync to Facebook.

Create Variable Product with attributes.

<img width="1728" alt="Add_new_product_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/195031974-2bfd560a-6c19-4a1d-a0ec-281060f3ae08.png">

With attributes and use those attributes to create product variations.

<img width="1229" alt="Add_new_product_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/195032066-cc9983e2-6157-40a2-9845-c05471ae96e7.png">

<img width="1231" alt="Add_new_product_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/195032390-25f31b41-3d05-4442-9c45-3169cbb9732c.png">

See three product variations were created.

<img width="1232" alt="Add_new_product_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/195032516-77823ed4-b9ce-447f-86ad-e790de9a9047.png">

Set each variation Regular price and Save changes.

<img width="1230" alt="Add_new_product_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/195032847-10216bd4-0400-49bf-80e0-788f662ab090.png">

Publish the Product and see Facebook Product Sync right box with Facebook details for the product.

<img width="299" alt="Edit_product_“New_variable_product”_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/195033329-fca4abeb-0b01-4bbf-8ec3-810f41fe9d5f.png">

<img width="300" alt="Edit_product_“New_variable_product”_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/195033291-c06e0656-a04e-49b6-8717-ebfd4bf42868.png">

Note that product variation IDs are updates in async manner and there is a delay. Refresh the page to see variation ids.

Check Facebook Commerce Manager Catalog Items to find the variable product.

<img width="1728" alt="WooCommerce_Account" src="https://user-images.githubusercontent.com/9010963/195035097-d2a107b3-183f-4a47-b30f-8d2e9206f89c.png">

## Simple Product

### Prerequisites

- [ ] A Simple Product synced to Facebook Catalog.

### Test

- [ ] Edited the product name and description will sync to Facebook Catalog.
- [ ] Edited product price will sync to Facebook Catalog.
- [ ] Facebook price will sync to Facebook Catalog and overwrite the regular price.
- [ ] Zero stock quantity should remove a product from Facebook Catalog.
- [ ] Positive stock quantity should put the product back to Facebook Catalog.
- [ ] 'Do not sync' a product and confirm it is removed from Facebook Catalog.

### Details

#### Edited the product name and description will sync to Facebook Catalog.

<img width="1728" alt="Edit_product_“Default_placeholder_product”_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/194547361-7d79f3be-821d-47f2-bc12-9e76a647154d.png">

#### Edited product price will sync to Facebook Catalog.

<img width="1228" alt="Cursor_and_Edit_product_“Default_placeholder_product”_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/194550406-b4fdccf1-bfc1-4196-8bf5-dcd6a4c0189c.png">

#### Facebook price will sync to Facebook Catalog and overwrite the regular price.

Set Facebook Price and Update the product.

<img width="1227" alt="Edit_product_“Default_placeholder_product”_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/194551768-745b803c-c32c-41fe-beb0-a117fd5da2fc.png">

See the product price updated on Facebook.

<img width="972" alt="Default_placeholder_product___Facebook" src="https://user-images.githubusercontent.com/9010963/194551791-1e3350e0-8717-4a82-8065-4781c0a77e25.png">

#### Zero stock quantity should remove a product from Facebook Catalog.

After enabling stock management and setting stock to 0, updated product must be removed from Facebook Catalog.

<img width="1228" alt="Cursor_and_Edit_product_“Default_placeholder_product”_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/194551897-571f2698-58b2-4be5-81bc-3e692ade679b.png">

See the product missing from Facebook Catalog.

<img width="1728" alt="Facebook" src="https://user-images.githubusercontent.com/9010963/194553963-0a8a1966-28a3-4c98-9962-0e7e86d31975.png">

**NOTE** As of 1 August 2023, products appear to simple be listed as Out Of Stock / Sold:
<img width="492" alt="image" src="https://github.com/woocommerce/facebook-for-woocommerce/assets/228780/3985f169-f8a9-4686-8fbd-71b5210ce923">


And Facebook product Sync box change from 

<img width="294" alt="Edit_product_“Default_placeholder_product”_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/194554582-3279056f-93a2-43b2-91c5-4af283c57ad0.png">

To

<img width="292" alt="Edit_product_“Default_placeholder_product”_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/194554678-172969d6-44c3-4638-b1b2-14e40c8fffd0.png">

#### Positive stock quantity should put the product back to Facebook Catalog.

<img width="1227" alt="Edit_product_“Default_placeholder_product”_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/194554159-63113e6f-0407-4995-bf65-3c6db564a8da.png">

And Facebook product Sync box change from 

<img width="292" alt="Edit_product_“Default_placeholder_product”_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/194554678-172969d6-44c3-4638-b1b2-14e40c8fffd0.png">

To

<img width="294" alt="Edit_product_“Default_placeholder_product”_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/194554582-3279056f-93a2-43b2-91c5-4af283c57ad0.png">

Clicking Facebook ID link will open Facebook Product page with the product present on it. Keep in mind when you change stock quantity from 0 to some positive number and Update the product the product Facebook ID changes.

#### 'Do not sync' a product and confirm it is removed from Facebook Catalog.

Edit a product and choose 'Do not sync' the product to Facebook.

<img width="1226" alt="Edit_product_“Default_placeholder_product”_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/194581658-ebc698cc-3e5f-4f98-9fc4-3701e9fe11da.png">

You should see a popup

<img width="1728" alt="Edit_product_“Default_placeholder_product”_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/194581837-fb5ed329-daec-44b7-a082-8d9897d328e2.png">

Clicking 'Remove from sync and delete' and updating the product after should make the product missing from Facebook Catalog Items.

<img width="1728" alt="WooCommerce_Account" src="https://user-images.githubusercontent.com/9010963/194582726-de337b6b-ebbc-4855-96c0-e67d46bd150a.png">

## Simple Virtual Product

### Test

- [ ] Sync virtual product will sync and hide the product on Facebook.

### Details

#### Sync virtual product will sync and hide the product on Facebook.

Check virtual product, select Include in Facebook sync bulk action and hit Apply.

<img width="1728" alt="Products_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/195016597-469d9b3d-2405-4ebf-a33f-6bf918093ff6.png">

You should see a message with a reference to Facebook Commerce Policies saying virtual products are not allowed to be sold on Facebook. But the product was still synced but hidden to Facebook.

<img width="1728" alt="Products_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/195017054-8b4c96e3-40d8-43cc-be6b-33bf9961c013.png">

## Variable Product

### Prerequisites

- [ ] Facebook synced Variable Product.

### Test

- [ ] Adding product variations from multiple product attributes should sync to Facebook.
- [ ] Managing stock for a variation and setting stock quantity to zero should remove the product from Facebook.
- [ ] [FAILING] Managing stock for a variation and setting stock quantity to a positive non-zero value should add the product variation to Facebook Catalog Items.
- [ ] Managing stock for variable product at product level should remove the product and all its variations from Facebook.
- [ ] [FAILING] Managing stock for variable product at product level with a positive `Stock quantity` should add an out of stock product back into Facebook Catalog.

### Details

#### Adding product variations from multiple product attributes should sync to Facebook.

Add multiple product attributes e.g. Size and Colour.

<img width="1233" alt="Cursor_and_Edit_product_“New_variable_product”_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/195431785-7a27f0c7-898a-4567-81b8-8cdba30d73de.png">

Map product to a Google Product Category e.g. Clothing. Just select the category, all the category specific attributes leave them as is.

<img width="1229" alt="Edit_product_“New_variable_product”_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/195431985-b0b1f974-6c1b-414e-ac8d-49eb890b576e.png">

Create some product variations. And set each variation a Regular price, so it could be synced to Facebook.

<img width="1233" alt="Cursor_and_Edit_product_“New_variable_product”_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/195432264-bce7ffae-10f8-4726-bd7b-a64a973da10c.png">

Update the product and note Facebook Product Sync box.

<img width="301" alt="Edit_product_“New_variable_product”_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/195432581-ad7dec47-4c83-4cd6-a28a-96ab91da5cee.png">

Check synced product have attributes synced and variations created.

<img width="1728" alt="New_variable_product___Facebook" src="https://user-images.githubusercontent.com/9010963/195432776-31bfdf10-c251-4008-92da-ea88c8c8b5ff.png">

#### Managing stock for a variation and setting stock quantity to zero should remove the product from Facebook.

Enable `Manage stock?` at one of the product variations and set `Stock quantity` to zero.

<img width="1231" alt="Edit_product_“New_variable_product”_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/195827356-4dbd6ebd-741f-4743-9442-663e39f02b58.png">

Update the product and watch out of stock variations removed from Facebook.

<img width="251" alt="image" src="https://github.com/woocommerce/facebook-for-woocommerce/assets/228780/63cf1da4-5ec8-4b45-943c-97cdbb9a4968">

#### Managing stock for a variation and setting stock quantity to a positive non-zero value should add the product variation to Facebook Catalog Items.

Make sure you have a variable product with some of its variations with `Out of stock` status.

<img width="300" alt="Edit_product_“New_variable_product”_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/196142527-b30193ea-3689-48a4-8354-55fe2826393c.png">

Facebook Commerce Manager Catalog Item have two corresponding variation of the product synced.

<img width="1728" alt="WooCommerce_Account" src="https://user-images.githubusercontent.com/9010963/196142868-6a69a738-a69d-4292-a866-e06022bd384c.png">

Enable stock for another product variation and Update the product.

[[TODO IMAGE]]

See the variation appear to Facebook Commerce Manager Catalog Item.

#### Managing stock for variable product at product level should remove the product and all its variations from Facebook.

Look at Facebook Product Sync box to see all the product synced.

<img width="299" alt="Edit_product_“New_variable_product”_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/196137631-fcb91c8b-9b6c-4d30-9999-0845409ea010.png">

Go to Facebook Commerce Manager Catalog Items to see all five product variations are synced.

<img width="1728" alt="WooCommerce_Account" src="https://user-images.githubusercontent.com/9010963/196137885-7b31765d-3d14-4396-8fe7-4c5653d2a964.png">

Enable stock management at product level. And set Stock quantity to zero. Update the product.

<img width="1232" alt="Edit_product_“New_variable_product”_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/195833974-412f0fe9-0200-4a2c-a8f7-2712d5a08305.png">

See the product removed from Facebook Catalog. Facebook Product Sync box it empty.

<img width="300" alt="Edit_product_“New_variable_product”_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/196138217-9e1a8e2d-6e1c-420c-b8ad-f06fd82e9b62.png">

And Facebook Commerce Manager Catalog Items has no variable product present.

<img width="1728" alt="WooCommerce_Account" src="https://user-images.githubusercontent.com/9010963/196138399-65688d81-1e92-4c4b-9c7a-2768e217a1ce.png">

#### Managing stock for variable product at product level with a positive `Stock quantity` should add an out of stock product back into Facebook Catalog.

Set a non zero Stock quantity for an Out of stock product which is not listed at Facebook Catalog.

<img width="1238" alt="Edit_product_“New_variable_product”_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/196139822-0fdf0ff5-6e9e-41d7-b35f-876630638d27.png">

Update the product and see Facebook Product Sync box with Facebook product IDs.

<img width="305" alt="Edit_product_“New_variable_product”_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/196140073-722450d3-49c7-440d-8bb9-00b74965d784.png">

If the box is empty and has no variation ids, please, refresh the page since variation ids are obtained in some async way and may not be immediately present.

Open Facebook Commerce Manager Catalog Items and see the product listed with all its variations which aren't individually excluded for Facebook sync or have out of stock individual settings. 

<img width="1728" alt="WooCommerce_Account" src="https://user-images.githubusercontent.com/9010963/196140612-a1843bce-e4f0-4b6a-8f93-424c2fa31b29.png">

## Product Set

### Prerequisites

- [ ] A Category with products synced to Facebook.
- [ ] A Category with produces not synced to Facebook.
- [ ] A Category with produces either synced, partially synced or not synced to Facebook.

### Test

- [ ] Facebook Set from a Category syncs to Facebook.
- [ ] Facebook Set from excluded Category does not sync to Facebook.
- [ ] Facebook Set from a Category with no products synced to Facebook. (Known issue that no longer seems to appear)

### Details

#### Facebook Set from a Category syncs to Facebook.

Make sure you have a Category with products.

<img width="1728" alt="FB_Product_Sets_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/195005291-482f7895-04d5-4d28-b80d-5eb626f70d31.png">

<img width="1728" alt="FB_Product_Sets_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/195005388-8b4b3e1a-8f86-4c00-863f-037e6bc74027.png">

Go to Facebook Commerce Manager and check Catalog Set to see if the set was synced to Facebook.

<img width="1728" alt="WooCommerce_Account" src="https://user-images.githubusercontent.com/9010963/195005677-05c6ca54-db58-4ba7-ba1c-eb8cf51a68f0.png">

#### Facebook Set from excluded Category does not sync to Facebook.

Exclude a Category from Product sync.

<img width="1728" alt="Facebook_for_WooCommerce_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/195006398-862a3fe0-f581-4979-8da3-d2475a3e53c2.png">

If you had product from the Category synced to Facebook you will see the prompt to Exclude them from sync while saving.

<img width="1728" alt="Facebook_for_WooCommerce_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/195006524-9b163be4-dc76-4e57-a3e5-cf2193473da2.png">

Successfully saved.

<img width="1728" alt="Facebook_for_WooCommerce_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/195006579-4e5d3364-b321-483f-a498-2b2d5959b15d.png">

Create a Set from the Category we have excluded.

<img width="1728" alt="FB_Product_Sets_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/195006775-c1157422-9f5f-437b-befa-4da6acc77323.png">

You should see an alert message on a page.

<img width="448" alt="wordpress-facebook_ddev_site_says" src="https://user-images.githubusercontent.com/9010963/195006875-e8abe23c-d93d-4bf4-afa7-937f836bf79f.png">

And the Set created.

<img width="1728" alt="FB_Product_Sets_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/195006938-2b2a85ca-0826-46ef-98aa-44e0f21939f3.png">

Make sure Facebook Commerce Manager does not have the set synced to Facebook.

<img width="1728" alt="WooCommerce_Account" src="https://user-images.githubusercontent.com/9010963/195007034-766dcaa3-359a-4c51-b3e9-d7d30dd91fa5.png">

## Messenger

### Test

- [ ] Enable Messenger and confirm the chat widget loads.
- [ ] Disable Messenger and confirm no chat widget present.

### Details

#### Enable Messenger and confirm the chat widget loads.

Check the box and Save changes.

<img width="1728" alt="Facebook_for_WooCommerce_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/195013218-a42b76e4-ea2e-4ae3-8910-106c173e4140.png">

Successfully enabled Messenger will show some details on a page.

<img width="1728" alt="Facebook_for_WooCommerce_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/195014284-6900f673-8c2d-48c8-b510-ece7b484f87b.png">

Open public store and check Messenger widget loads (bottom right).

<img width="1728" alt="Products_–_WordPress-Facebook" src="https://user-images.githubusercontent.com/9010963/195014641-72a594e8-4590-4702-a5c0-8ab33a64d3de.png">

#### Disable Messenger and confirm no chat widget present.

Uncheck the box and hit Save changes.

<img width="1728" alt="Facebook_for_WooCommerce_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/195015337-b9d1bfa5-25f3-40a7-9464-c66fcbefaf76.png">

You will see a page with settings saved and no Messenger details present on it.

<img width="1728" alt="Facebook_for_WooCommerce_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/195015538-4c872042-131a-41d9-865b-70c084e3714e.png">

Confirm public store pages do not have Messenger widget (bottom right).

<img width="1728" alt="Products_–_WordPress-Facebook" src="https://user-images.githubusercontent.com/9010963/195015686-bb3f9e04-a1e9-4049-beb2-bf5183ce7ec3.png">

## Product Feed

### Prerequisites

- [ ] At least one product synced to Facebook with a status of `Sync and show` or `Sync and hide`.

### Test

- [ ] Check Product feed file exists.
- [ ] Check Product Feed has all the products synced to Facebook.
- [ ] Update one of the products and check the changes populated to the feed file.

### Details

#### Check Product feed file exists.

Open WordPress folder `wp-content/uploads/facebook_for_woocommerce` and look for a file named `product_catalog_<random hash string>.csv` e.g. `wp-content/uploads/facebook_for_woocommerce/product_catalog_2b933dea049cb549c51110024d97d8c4.csv`

If file does not exist, run `wc_facebook_regenerate_feed` action to create it.

<img width="1728" alt="WooCommerce_status_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/195320548-b3569495-1e4a-4167-858b-760cd9dbd899.png">

#### Check Product Feed has all the products synced to Facebook.

Compare your products with the Product Feed file to make sure all the product were put into it.

<img width="1728" alt="Products_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/195321007-e0c21492-4941-4c78-b26e-8c67ec15f1bf.png">

Feed file must contain all the products with `Sync and show` and `Sync and hide` Facebook statuses.

<img width="1728" alt="wordpress-facebook_–_product_catalog_2b933dea049cb549c51110024d97d8c4_csv" src="https://user-images.githubusercontent.com/9010963/195311717-dd43bbef-3fd8-416a-bd77-36da9a4b80e6.png">

Feed file status column example.

<img width="728" alt="Cursor_and_wordpress-facebook_–_product_catalog_2b933dea049cb549c51110024d97d8c4_csv" src="https://user-images.githubusercontent.com/9010963/195321328-73074405-cf57-4a0f-ad7d-20d8e6696035.png">

Products status example. Note `Sync and hide` corresponds to `hide` in the feed file.

<img width="523" alt="Products_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/195321467-9292a9e4-201b-464d-835f-ed1b5779c05f.png">

#### Update one of the products and check the changes populate to the feed file.

Edit one of the products and change the description.

<img width="1728" alt="Edit_product_“New_product”_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/195354857-020c33e0-861e-4603-ac72-c68cd887f0ec.png">

Update the product, run `wc_facebook_regenerate_feed ` action and check the feed file again. You should see the corresponding product description changed.

<img width="1728" alt="wordpress-facebook_–_product_catalog_2b933dea049cb549c51110024d97d8c4_csv" src="https://user-images.githubusercontent.com/9010963/195355314-28b7b2e8-003e-4f97-bde2-1a33413133aa.png">

## Known Issues 

### Facebook Set from a Category with no products synced to Facebook syncs products to Facebook.

This known issue appears to no longer occur - 19 July 2023 (@krutidugade)

Having a Category with no products synced.

<img width="1728" alt="FB_Product_Sets_‹_WordPress-Facebook_—_WordPress" src="https://user-images.githubusercontent.com/9010963/195008575-9c62b0e7-57ef-4221-8694-7711c80d16dd.png">

You should see an alert message.

<img width="448" alt="wordpress-facebook_ddev_site_says" src="https://user-images.githubusercontent.com/9010963/195008632-983a4c44-40b3-43d5-8d62-ebf6c89fa23d.png">

But Facebook Product Set created and products synced to Facebook.

<img width="1728" alt="WooCommerce_Account" src="https://user-images.githubusercontent.com/9010963/195009600-41f0525e-33d2-4155-afc6-67c31f8e44df.png">