# Description

Shopify Category can't be accessed through API that is why we need to use different approach using Collections.

This section will explain how to properly sync all categories from Akeneo into Shopify Collections.
The step to do this is by
1. [Fetching categories from Akeneo](https://github.com/alumio-int/akeneo-shopify-templates/wiki/Fetching-categories-from-Akeneo) by running the Incoming **"Akeneo - Fetch - Categories"**.
2. [Sending collection into Shopify](https://github.com/alumio-int/akeneo-shopify-templates/wiki/Sending-categories-to-Shopify) by running the Route **"Synchronize Categories - From Akeneo into Shopify Collections"** and the Outgoing **"Shopify - Send - Collection"**.

You can make this at once using scheduler in [Automatic categories synchronization setup
](https://github.com/alumio-int/akeneo-shopify-templates/wiki/Automatic-categories-synchronization-setup).