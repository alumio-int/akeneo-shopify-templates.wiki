# Description

In the Route "Synchronize Products - Akeneo to Shopify - Publish Products to Shopify Channels".

This Route depends on the "published" and "channels" value inside this transformer [Shopify ‐ Base information setup
](https://github.com/alumio-int/akeneo-shopify-templates/wiki/Shopify-%E2%80%90-Base-information-setup).
The default value for "published" is false.

![image](https://github.com/user-attachments/assets/15134c9c-fc49-4ef5-8931-8cbc67a33f36)

![image](https://github.com/user-attachments/assets/000f85a2-0086-4bf4-87e0-717b46842af6)

When you set it into true, then this route will be active and be able to fetch the synchronized Products and then Publish it to the defined channels/publications inside that transformer.

## List of Transformers

There're quite a list of transformers that used for the Incoming and Outgoing part. You can check table below to see the descriptions and the purpose of the transformers.

### Transformers in the Incoming 

| Name | Description |
| ------------- | ------------- |
| Transformer: Shopify Products - Prepare Publishing - Branches | To branch the items into separated products ready to publish into publications |
| Transformers: Shopify - Set - Base Information  | "This transformer is an input from the User. The parameter that can be set is : Publish (whether user want to publish the synchronized products into Shopify shops/channels/publications, Default Currentcy, this will define the default price for each product variants and put the other currencies into metafields, ProductOptions (Axes), this list will be used when Alumio can't get the correct Axes for variants." |
| Transformers: Shopify - Products - Prepare publishing properties  | Prepare the Products publish properties (payload) |
| Transformers: Shopify - Products - Prepare publishing - Filter by previous stored entities  | Filter previously synchronized products that already processed |

### Transformers in the Outgoing 

| Name | Description |
| ------------- | ------------- |
| Transformers: Shopify - Products - Prepare publishing - Create Payload & Publish the Products | Prepare the payload and Publish the Synchronized Products into Shopify Channels/Stores/Publications |
