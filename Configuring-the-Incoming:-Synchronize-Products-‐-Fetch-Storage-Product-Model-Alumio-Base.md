# Description
In the Incoming section of data synchronization from the Alumio schema to the Shopify system, minimal setup is required. The key configuration to adjust is to make sure that the delta storage was empty inside this transformer "Akeneo to Shopify - Products - Filter By Previous storage entities".

* Navigate to Incoming and locate the  **“Synchronize Products - Fetch Storage Product Model Alumio Base”** configuration.

* Open the transformer inside the incoming configurations "Akeneo to Shopify - Products - Filter By Previous storage entities".

![image](https://github.com/user-attachments/assets/9dbea455-4351-4e0c-ba29-1508b39dbae8)

* Go to the storage “Akeneo to Shopify - Products - Delta Storage”.

* At the top right "..." button, select "Empty storage".

![image](https://github.com/user-attachments/assets/5087f037-329e-4d42-848b-a5a99f3f6cbc)

You only need to empty storage if this is the first sync of all products from Akeneo to Shopify.