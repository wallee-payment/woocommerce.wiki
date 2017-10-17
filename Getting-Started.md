## Prerequisites

1. If you don't already have one, create a [wallee](https://app-wallee.com/user/signup) account, set up a space and sign up for a WooCommerce account.
2. Create an application user that is allowed to access the space you want to link to the WooCommerce store. Navigate to your wallee account > application user and create your application user. The user ID and the authentication key will be shown to you.

![Application user configuration](images/application_user.png)

3. Make sure that you grant the application users the necessary rights (Account Admin) in order to configure the webhooks, payment methods etc. out of your WooCommerce store. 

4. Setup at least one each of processor, payment method and connector configuration. More information about the [processor concept](https://app-wallee.com/doc/payment) can be found in the documentation. 

## Installation

1. Upload the extension files to the store's wp-content/plugins directory using FTP/SSH.
2. The plugin will now be visible under **Plugins**. You can install the plugin directly from here. After the Plugin is installed, you can open the configuration. Make sure that you provide the user ID, application user key and the space ID. The user ID and the application user key are shown when creating the application user. 


![Application user configuration](images/plugin_configuration.png)

## Configuration

Once you stored the Application User ID, the space ID and the user Key the plugin will configure itself automatically. It will automatically set up the necessary webhooks and pull the payment method configuration including descriptions. If you have not already set them up you can also set them up later. They will also be configured automatically at a later stage. 

## Further Information

Have a look at our documentation to get to know wallee in more details there are a lot of very interesting features that could be beneficial to you and save you a lot of money and time in your daily operations. Below there is just a list of the most important and most used features. 

* [ESR Orange Einzahlungsscheine](https://wallee.com/features/esr.html)
* [Document Templates](https://wallee.com/features/document-handling.html)
* [Integrated Processors](https://app-wallee.com/en/processors)
* [E-Mail Templates](https://wallee.com/features/document-handling.html)
* [Cloud Printing](https://wallee.com/features/cloud-printing.html)
* [Payment Routing](https://wallee.com/features/intelligent-payment-routing.html)

## Demo

You can also test the integration by having a look at our [Demo WooCommerce Store](https://demo2.sellxed.com/woocommerce/wallee/).

## Support

If you have questions use the support form in your space or use the [online form](https://wallee.com/support.html). 