## Facebook connect flow

### Onboarding

Clicking on `Get Starget` will open 

https://facebook.com/dialog/oauth

<img width="1280" alt="Facebook_for_WooCommerce_‹_WooCommerce_Facebook_—_WordPress" src="https://github.com/user-attachments/assets/f09be8e7-d964-44f9-9a8a-d4182c897d7d">

The `redirect_uri` parameter with the URI to the WooCommerce Connect Server at `https://api.woocommerce.com/integrations/v2/auth/facebook` must provide the user's website URI inside a `state` parameter to the Connect Server.

The aim of `https://api.woocommerce.com/integrations/v2/auth/facebook` is to display a page with a button to redirect.

After the onboarding is complete, hitting `THAT'S MY SITE - REDIRECT ME` will take the user to the URI provided inside the `state` parameter of the `redirect_uri`.

<img width="1280" alt="WooCommerce_Connect_-_Connecting_facebook" src="https://github.com/user-attachments/assets/83bf02a9-e3d3-43d9-9ce1-5340d0568e49">

### The `redirect_url`

The `redirect_url` is the URI of the user's website, which handles the authentication. The code behind this URI calls the WooCommerce Connect Server at `https://api.woocommerce.com/integrations/v2/exchange/facebook` using a `POST` request to exchange the Facebook `code` for the actual access token.

It was made so to hide the access token from being added to server access logs if sending the access token as a query parameter of the `state` URI at the `https://api.woocommerce.com/integrations/v2/auth/facebook` step.

At this step, if the exchange is successful, the user is redirected to the `Advertise` tab at `https://users.website/wp-admin/admin.php?page=wc-facebook&tab=advertise` and to the `Connection` tab (the initial screen), otherwise. 

<img width="1280" alt="Facebook_for_WooCommerce_‹_WooCommerce_Facebook_—_WordPress-2" src="https://github.com/user-attachments/assets/8176e99f-3eec-44e4-a653-c416af2befa5">


