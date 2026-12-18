# Flat Rate Shipping per Country for Magento 2

Flat Rate Shipping per Country adds a shipping method to Magento 2 that charges a flat rate set on each product, with a different rate for each destination country if you need one. You can also list the countries a product cannot be shipped to, and the cart and checkout tell the customer which product is the problem.

This repository holds the documentation and screenshots only. The extension is a commercial product from M-Connect Media and its code is not published here.

- Product page: https://www.mconnectmedia.com/flat-rate-shipping-per-country-magento-2.html
- User guide blog post: https://www.mconnectmedia.com/blog/magento-2-flat-rate-shipping-per-country/
- Package name: `mconnectsolutions/shippingperproductcountries`
- Module name: `Mconnect_CountryShipping`
- Current version: 2.4.9

![Restricted product notice in the cart](docs/08-cart-notice.png)

## What it does

- Adds one shipping method to the cart, the checkout and admin order creation. You set its title and method name.
- Each product gets a default shipping rate and, if you want, its own rate for each country.
- Per Product mode adds up the rate of every product in the cart, and can multiply it by the quantity.
- Per Order mode charges one rate for the whole order: the highest (Max) or the lowest (Min) product rate in the cart.
- A store wide default rate for products that have no rate of their own.
- Free shipping when the order subtotal is above an amount you set.
- Restricted countries per product. When a customer picks this method and a restricted country, the cart shows a notice under that product, and Proceed to Checkout and the checkout shipping step show a popup listing the products that cannot be shipped.
- Child products of configurable and bundle products, and products of a grouped product, use their own rate first and fall back to the parent product rate.
- Works with the standard Ship to Applicable Countries and Show Method if Not Applicable settings.

The extension adds one database table (`shippingperproduct_countries`) for the product rates. It makes no outside calls and has no license key step.

## Requirements

- Magento Open Source or Adobe Commerce 2.4.4 to 2.4.9.
- PHP 7.4 and 8.1 to 8.5, as supported by your Magento version.
- A Luma based storefront for the cart notice and the checkout popup.

## Installation

Take a backup of your code and database first.

### Option 1: Adobe Commerce Marketplace (Composer)

1. Buy the extension on the Adobe Commerce Marketplace with the account that holds your store's access keys.
2. Make sure `auth.json` in your Magento root has those Marketplace keys for `repo.magento.com`.
3. In the Magento root, run:

```
bin/magento maintenance:enable
composer require mconnectsolutions/shippingperproductcountries
bin/magento module:enable Mconnect_CountryShipping
bin/magento setup:upgrade
bin/magento setup:di:compile
bin/magento setup:static-content:deploy
bin/magento cache:flush
bin/magento maintenance:disable
```

Skip `setup:di:compile` and `setup:static-content:deploy` if the store runs in developer mode. In production mode the static content deploy is needed, because the cart notice and the popup use JavaScript files from the extension.

### Option 2: Zip file from mconnectmedia.com

1. Buy the extension on the [product page](https://www.mconnectmedia.com/flat-rate-shipping-per-country-magento-2.html) and download the zip from My Account > My Downloadable Products.
2. Create the folder `app/code/Mconnect/CountryShipping` in your Magento root.
3. Unzip the file into that folder, so that `registration.php` and `composer.json` sit directly in `app/code/Mconnect/CountryShipping`.
4. In the Magento root, run:

```
bin/magento maintenance:enable
bin/magento module:enable Mconnect_CountryShipping
bin/magento setup:upgrade
bin/magento setup:di:compile
bin/magento setup:static-content:deploy
bin/magento cache:flush
bin/magento maintenance:disable
```

### Check the install

```
bin/magento module:status Mconnect_CountryShipping
```

The answer should be "Module is enabled".

![Module status](docs/01-module-status.png)

### Upgrading from an older version

Older releases were copied into `app/code/Mconnect/CountryShipping`. For a zip upgrade, replace that folder with the new files. For a Marketplace install, remove that folder before you run `composer require`. The table `shippingperproduct_countries` and the rates saved on your products stay as they are.

Version 2.4.9 has no license key fields. During `setup:upgrade` it removes three old settings that older versions used for their license check: `carriers/active/licence_key`, `carriers/active/serial_key` and `advanced/modules_disable_output/Mconnect_CountryShipping`. No other table or setting is changed.

Older zip releases also copied files to `lib/internal/Mconnect`. Other older M-Connect Media extensions may use the same folder, so leave it in place unless you know that no other extension from us is installed from a zip.

## Configuration

Go to **Stores > Configuration > Sales > Delivery Methods** and open **M-Connect Media - Shipping Per Product Per Country**. Every setting can be saved for the default scope, a website or a store view.

![Settings group](docs/02-config-group.png)

| Setting | What it does |
|---|---|
| Enabled | Turns the shipping method on or off. It is off after install. |
| Title | Carrier name shown to the customer and on the order. |
| Method Name | Method name shown next to the title. |
| Method Type | Per Product: the sum of the product rates. Per Order: one rate for the whole order. |
| Max / Min | Per Order only. Max charges the highest product rate in the cart, Min the lowest. |
| Display Default Rate | Yes: products with no rate use the Default Product Shipping Cost. No: they count as 0. |
| Default Product Shipping Cost | The rate used for products with no rate when Display Default Rate is Yes. |
| Multiply Qty | Per Product only. Yes: rate x quantity. No: the rate is counted once per cart line. |
| Allow Free Shipping | Turns on free shipping above a subtotal. |
| Free Shipping Over Total | Shipping is free when the cart subtotal including tax is greater than this amount. Left empty, it counts as 0 and every order ships free, so always enter an amount. |
| Add Country Selection | Yes: shows the per country rate table on the product page and uses those rates. |
| Add Country Restriction | Yes: shows the Restricted Countries list on the product page and turns on the check in the cart and checkout. |
| Ship to Applicable Countries | All Allowed Countries, or only the countries you select in Ship to Specific Countries. |
| Ship to Specific Countries | The list of countries. The same list limits the countries offered on the product page. |
| Show Method if Not Applicable | Yes: for an address in a country you do not ship to, the method is shown with your message and cannot be chosen. No: the method is hidden. |
| Displayed Error Message | The message for the case above. |
| Sort Order | Position of the method in the list of shipping methods. Lower numbers come first. |

Click **Save Config** when you are done.

![Settings filled in](docs/03-config-filled.png)

## How to use

1. Open **Catalog > Products** and edit a product.
2. Scroll down and open the section **M-Connect Media - Shipping Per Product Per Country**.
3. Enter **Default Flat Rate Shipping**: the rate for this product when the destination country has no rate of its own.
4. If Add Country Selection is Yes, click **Add New** under Select Countries, pick a country and enter its rate. Repeat for more countries. The same country cannot be added twice: the page shows a message and clears the second choice. Click **Remove** to delete a row.
5. If Add Country Restriction is Yes, select the countries this product cannot be shipped to under **Restricted Countries**. Hold Ctrl (Cmd on a Mac) to select more than one. Do not add a rate for a restricted country.
6. Click **Save**.

![Product section](docs/04-product-section.png)

![Country rates on the product](docs/05-country-rates.png)

![Restricted countries on the product](docs/06-restricted-countries.png)

A product save only changes the lists shown on the page. If Add Country Selection or Add Country Restriction is off, or you save the product without opening the section, the saved rates and restricted countries stay as they were.

### How the rate is worked out

For each product line in the cart, the extension uses the first of these that is set and above 0:

1. The product rate for the destination country, if Add Country Selection is Yes.
2. The product default rate.
3. For a child of a configurable or bundle product, or a product of a grouped product: the parent product rate (country rate first, then default rate).
4. The Default Product Shipping Cost, if Display Default Rate is Yes.

Then:

- Per Product with Multiply Qty Yes: rate x quantity for each line, added up.
- Per Product with Multiply Qty No: one rate per line, added up.
- Per Order: the highest (Max) or the lowest (Min) line rate.
- Free shipping: 0 when the subtotal is greater than Free Shipping Over Total.

Virtual and downloadable products are skipped.

### Example

Per Product, Multiply Qty Yes, shipping to the United States:

| Product | Qty | United States rate | Default rate | Charged |
|---|---|---|---|---|
| Product A | 2 | 5 | 12 | 5 x 2 = 10 |
| Product B | 1 | none | 8 | 8 x 1 = 8 |
| Total | | | | 18 |

With Per Order and Max the same cart costs 8. With Min it costs 5.

### What the customer sees

The method shows in the cart's Estimate Shipping and Tax box and at checkout with its price.

![Cart shipping estimate](docs/07-cart-estimate.png)

When Add Country Restriction is Yes and the customer selects this method for a country that a product in the cart is restricted for, a notice appears under that product: "This product cannot be shipped to your country using selected method." If the customer clicks Proceed to Checkout, a "Restricted Product" popup lists the products, with a link back to the cart.

![Restricted product popup in the cart](docs/09-cart-popup.png)

On the checkout shipping step the same check runs for the shipping address country when the customer picks this method and clicks Next. If a product is restricted, the popup appears and the customer stays on the shipping step.

![Restricted product popup at checkout](docs/10-checkout-popup.png)

The order, invoice and order emails show the method as "Title - Method Name" with the shipping amount, like any other shipping method. You can also use the method when you create an order in **Sales > Orders > Create New Order**.

![Order view in the admin](docs/11-order-view.png)

## FAQ

**Can I give one product free shipping by entering a rate of 0?**
Not when Display Default Rate is Yes. A rate of 0 counts as no rate, so the product falls back to its parent rate or to the Default Product Shipping Cost. Turn off Display Default Rate if products without a rate should ship for free.

**Does turning a feature off delete my country rates?**
No. If Add Country Selection or Add Country Restriction is off, or the section was never opened, a product save keeps the saved values.

**Does the restriction stop orders placed in the admin or through the API?**
No. The restriction check runs in the storefront cart and checkout. Orders created in the admin or through the REST API are not checked.

**Are virtual and downloadable products charged?**
No. They are skipped when the rate is worked out.

**Is the free shipping limit compared with the subtotal before or after tax?**
With the base subtotal including tax. With a limit of 100, a subtotal of 100.00 still pays shipping and 100.01 ships free.

**The method does not appear in the cart. What should I check?**
Check that Enabled is Yes for the store, that the destination country is allowed in Ship to Applicable Countries, and that the cart has at least one product that is not virtual or downloadable. Then flush the cache.

**There is no notice or popup for a restricted product. What should I check?**
Add Country Restriction must be Yes and the customer must have this method selected. Flush the cache and deploy static content after install. Check the browser console for JavaScript errors from the theme.

**Do I need a license key?**
No. There is no license key or activation step, and the extension does not send data to any outside server.

## Uninstall

If you may install the extension again later, export the table `shippingperproduct_countries` first so that your product rates can be restored.

Marketplace (Composer) install:

```
bin/magento module:disable Mconnect_CountryShipping
composer remove mconnectsolutions/shippingperproductcountries
bin/magento setup:upgrade
bin/magento cache:flush
```

Zip install:

```
bin/magento module:disable Mconnect_CountryShipping
```

Then delete the folder `app/code/Mconnect/CountryShipping` and run:

```
bin/magento setup:upgrade
bin/magento cache:flush
```

The settings stay in the `core_config_data` table under paths that start with `carriers/mconnectship/`.

## Support

Email info@mconnectsolutions.com with your Magento version, PHP version, the extension version and the steps that lead to the problem. Screenshots and any error from `var/log/exception.log` or the browser console help.

Our team also offers [Magento module development](https://www.mconnectmedia.com/magento-module-development), [Magento security audits](https://www.mconnectmedia.com/magento-security-audit) and [Magento support](https://www.mconnectmedia.com/magento-support-services).

## License

Flat Rate Shipping per Country is a commercial extension by M-Connect Media. Buyers get it from the Adobe Commerce Marketplace or from mconnectmedia.com and can use it on their store without a license key. Terms: https://www.mconnectmedia.com/terms-and-conditions. This repository contains documentation and screenshots only, no source code. Copyright (c) M-Connect Media.
