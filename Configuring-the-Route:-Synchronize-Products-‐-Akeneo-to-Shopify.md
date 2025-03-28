# Description

In the Route section of data synchronization from the Alumio schema to the Shopify, minimal setup is required. You can decide to setthe number of parallel jobs that will run simultaneously to speed-up the product sync process.

* Navigate to Routes and locate the configuration **“Synchronize Products - Akeneo to Shopify”** configuration.

* Open the configuration settings.

* Enable the “Enable parallel execution” checkbox.

* Locate the “Maximum parallel executions” field and set the value based on the number of parallel jobs you want to run.

![image](https://github.com/user-attachments/assets/a611c790-144e-45ef-9d36-06e6586c92fd)

**Important: Ensure that this value does not exceed the maximum number of data engines available in your environment.**