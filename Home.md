# Description

**The Akeneo-Shopify Template** facilitates seamless product data retrieval from Akeneo and transfers it to Shopify.

The Template focuses on using Akeneo and Shopify as target applications with Alumio serving as the middleware to ensure structured data transfer and precise data mapping.

<img width="737" alt="Screenshot 2025-04-01 at 10 21 17" src="https://github.com/user-attachments/assets/e9a403bf-4141-45f6-adfa-3ea68b82578d" />

**Data mapping** includes the following structure:

<img width="776" alt="Screenshot 2025-04-03 at 11 25 36" src="https://github.com/user-attachments/assets/9520649a-9492-439b-abd1-fe2f3bfe3227" />

**Out of scope:**

**Akeneo:** Data mapping of Family, Family Variant, Family Variant (axes), Locales, Product Images, and Pricelists. The Shopify data model doesn’t include the functionalities described above to which data could be mapped.

**Shopify**: Product Images and Pricelists are excluded from the scope. Attributes don’t exist in Shopify so the data becomes metafield without definition mapping.

**API Documentation:**

Akeneo v1: https://api.akeneo.com/concepts/products.html 

Alumio v3.82-RC1: https://apidocs.alumio.com/ 

Shopify GraphQL v2025-01: https://shopify.dev/docs/api/admin-graphql  

# Business Rules and Assumptions

Users can import and export the Akeneo-Shopify Template via the Alumio UI. Additionally, the template can be imported into other Alumio Spaces.

The Akeneo-Shopify Template is designed for a one-time import and doesn't support repeated imports.


