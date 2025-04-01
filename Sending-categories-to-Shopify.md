# Description 

In Alumio, go to **"Integrations → Route → Synchronize Categories - From Akeneo into Shopify Collections"**.

The task that was created through Incoming **"Akeneo - Fetch - Categories"** will then processed further by the Route **"Synchronize Categories - From Akeneo into Shopify Collections"** and will be send using the Outgoing **"Shopify - Send - Collection"**.

The sending in the Outgoing will be processed by the transformer
1. Shopify - Convert - Collection from Alumio Base Category.
2. Shopify - Check and send -  Collection.

### Shopify - Convert - Collection from Alumio Base Category
  * This is the transformer to convert Alumio category data inside the task into Shopify collection data.
  
### Shopify - Check and send -  Collection
  * This transformer will check current Shopify collections from previous iteration of this transformer to determine either we need to create or update the category in the Spryker System.
  * We use graphQl to connect with Shopify.

![image](https://github.com/user-attachments/assets/3932b9aa-17be-404e-9302-a3a18a9b0090)

  * The data Shopify returned when creation will be saved into storage for update future collection.

![image](https://github.com/user-attachments/assets/fca61219-3d7d-41f4-bb4e-71dacdecf74b)
