# Description
This section explains how to customize the Akeneo-Shopify Template.

# Customization

### Customizing Akeneo - Fetch complete products

* Navigate to **"Transformer →  Akeneo - Prepare Convert - Localizations filter"**.

* Please add or remove channel code in the first Node Filter.

* Save the transformer.

![image](https://github.com/user-attachments/assets/e3a6fa06-20ef-41d2-aa3a-9a0b2c01d9cf)

### Customizing Akeneo Synchronize Products to Shopify - Set Base Information**

* Navigate to **Transformer → Shopify - Set - Base Information.**

* Go to the “Overview” tab to see what kind of information you can set.

![image](https://github.com/user-attachments/assets/53f29a21-7a9b-48fa-b779-9c5d735875b5)

* Go to each data transformer and make necessary adjustments.
* Publish setting. The default value for "published" is false. This mean, the synchronized products will not published into any stores. You'll need to set as true and make sure you put the Store names in the "Channels/Publications" values.
If you set it into true, then this route will be able to fetch the Products and Publish it to the defined channels/publications inside that transformer.

![image](https://github.com/user-attachments/assets/15134c9c-fc49-4ef5-8931-8cbc67a33f36)

![image](https://github.com/user-attachments/assets/000f85a2-0086-4bf4-87e0-717b46842af6)

* Save the transformer.
