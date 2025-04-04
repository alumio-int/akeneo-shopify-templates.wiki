# Description

In the Route section of data synchronization from the Alumio schema to the Shopify, minimal setup is required. You can decide to setthe number of parallel jobs that will run simultaneously to speed-up the product sync process.

* Navigate to Routes and locate the configuration **“Synchronize Products - Akeneo to Shopify”** configuration.

* Open the configuration settings.

* Enable the “Enable parallel execution” checkbox.

* Locate the “Maximum parallel executions” field and set the value based on the number of parallel jobs you want to run.

![image](https://github.com/user-attachments/assets/a611c790-144e-45ef-9d36-06e6586c92fd)

**Important: Ensure that this value does not exceed the maximum number of data engines available in your environment.**


## List of Transformers

There're quite a list of transformers that used for the Outgoing part. You can check table below to see the descriptions and the purpose of the transformers.

| Transformer Name | Description |
| ------------- | ------------- |
| Transformers: Shopify - Products - Preparation - Convert from Alumio base  | This transformer will convert from Alumio Base schema into Full Shopify Product Structure (Product, Childrens & Variants) |
| Transformers: Shopify - Products - Preparation - Convert from Alumio base - Childrens mapping  | This transformer will convert from Alumio Base schema into Full Shopify Product Structure (Product Childrens - If any)
| Transformers: Shopify - Products - Preparation - Convert from Alumio base - Base mapping  | This transformer will convert from Alumio Base schema into Full Shopify Product Structure (Product), General Fields, Name, Description, Localization Custom Attributes, Custom Attributes, ProductOptions |
| Transformers: Shopify - Products - Preparation - Convert from Alumio base - Variants mapping  | This transformer will convert from Alumio Base schema into Full Shopify Product Structure (Variants) |
| Transformers: Shopify - Set - Base Information  | "This transformer is an input from the User, The parameter that can be set is : Publish (whether user want to publish the synchronized products into Shopify shops/channels/publications, Default Currentcy, this will define the default price for each product variants and put the other currencies into metafields, ProductOptions (Axes), this list will be used when Alumio can't get the correct Axes for variants." |
| Transformers: Shopify - Products - Preparation - Convert from Alumio base - Base mapping - General  | This transformer will convert from Alumio Base schema into Full Shopify Product Structure (Product) - General Fields, such as Identifier etc |
| Transformers: Shopify - Products - Preparation - Convert from Alumio base - Base mapping - Name  | This transformer will convert from Alumio Base schema into Full Shopify Product Structure (Product) - Name & Title |
| Transformers: Shopify - Products - Preparation - Convert from Alumio base - Base mapping - Description  | This transformer will convert from Alumio Base schema into Full Shopify Product Structure (Product) - Description |
| Transformers: Shopify - Products - Preparation - Convert from Alumio base - Base mapping - Localization Custom Attributes  | Mapping Localization Custom Attributes into Product Metafields |
| Transformers: Shopify - Products - Preparation - Convert from Alumio base - Base mapping - Custom Attributes  | This transformer will convert from Alumio Base schema into Full Shopify Product Structure (Product) - Custom Attributes |
| Transformers: Shopify - Products - Preparation - Convert from Alumio base - Base mapping - ProductOptions  | This transformer will convert from Alumio Base schema into Full Shopify Product Structure (Product) - ProductOptions |
| Transformers: Shopify - Products - Preparation - Convert from Alumio base - Base mapping - Finalize  | This transformer will convert from Alumio Base schema into Full Shopify Product Structure (Product) - Finalize the structure |
| Transformers: Shopify - Products - Preparation - Convert from Alumio base - Variants mapping - General  | This transformer will convert from Alumio Base schema into Full Shopify Product Structure (Variants) - SKU, Barcode |
| Transformers: Shopify - Products - Preparation - Convert from Alumio base - Variants mapping - Price  | This transformer will convert from Alumio Base schema into Full Shopify Product Structure (Variants) - Price |
| Transformers: Shopify - Products - Preparation - Convert from Alumio base - Variants mapping - OptionsValue  | This transformer will convert from Alumio Base schema into Full Shopify Product Structure (Variants) - OptionValues |
| Transformers: Shopify - Products - Preparation - Convert from Alumio base - Variants mapping - Finalize  | This transformer will convert from Alumio Base schema into Full Shopify Product Structure (Variants) - Finalize the structure |
| Transformers: Shopify - Send Products  | This Transformer will Transform products and variant including children, send it into shopify, and archive important ID to use before sending. |
| Transformers: Shopify - Prepare Send - Products Children  | This Transformer will Change the format and Prepare Data for Children Product (if there are any) |
| Transformers: Shopify - Prepare Send - Products  | This Transformer will Prepare Products before sending into shopify, change collection into IDs, check existing product IDs, and filter unused key. |
| Transformers: Shopify - Prepare Send - Products - Collections - Get ID  | This transformer will Swap collections name into IDs and remove collections that are not listed in storage. |
| Transformers: Shopify - Prepare Send - Products - Get ID  | This Transformer will Get an exisitng Product ID from storage. |
| Transformers: Shopify - Prepare Send - Products - Filter Keys  | This Transformer will filter unused keys or any unaccepted keys on shopify. |
| Transformers: Shopify - Send Products - Products - Create or Update  | This Transformer will create or update Products and Product Variants, and store important IDs for future use. (This also include transforming data for Product Variants) |
| Transformers: Shopify - Send - Poducts - Create  | This Transformer will create Products and Product Variants, and store important IDs for future use. (This also include transforming data for Product Variants) |
| Transformers: Shopify - Post Create - Products - Archive Product  | This transformer will Store product IDs for use later |
| Transformers: Shopify - Send - Poducts - Create - Create and Update Variant  | This Transformer will create or update Product Variants (This also include transforming data for Product Variants) |
| Transformers: Shopify - Send - Poducts - Create - Archive Variants  | This Transformer will store important IDs for future use. |
| Transformers: Shopify - Send - Products - Update  | This Transformer will update Products and Create/Update Product Variants, and store important IDs for future use. (This also include transforming data for Product Variants) |
| Transformers: Shopify - Send - Poducts - Update - Create and Update Variant  | This Transformer will Create and/or Update Product Variants, and store important IDs for future use. (This also include transforming data for Product Variants) |
| Transformers: Shopify - Send - Poducts - Update - Archive Variants  | This Transformer will store important Product Variants IDs for future use. |
