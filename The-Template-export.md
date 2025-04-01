# Description
This guide provides step-by-step instructions on exporting the Akeneo-Shopify Template in Alumio.

# Guide

* Log in to your Alumio dashboard.

* Navigate to **Integrations > Schedulers**.

![image](https://github.com/user-attachments/assets/4c5ad4a7-3650-4f71-8450-1d7deaab39df)

* Pick up Scheduler for export. Currently, 7 Schedulers can be exported, as displayed below.

![image](https://github.com/user-attachments/assets/d1e16dde-20b5-41bc-af2d-22804ecbcddb)

* You can export single or multiple Scheduler. 

1. For a single Scheduler, navigate to one of the configurations in **Scheduler > … (Three dots on the top right) > Export.**

![image](https://github.com/user-attachments/assets/182f5f7b-c828-4e20-aaf3-732d3553c6b2)

2. To export multiple Schedulers,  mark checkbox **Scheduler > Export (top right).**

![image](https://github.com/user-attachments/assets/28f63c34-0f18-4310-ac1e-13120b762e22)

* A .ndjson file will be downloaded.

![image](https://github.com/user-attachments/assets/9f0e9275-ccf1-4f82-918f-ca5dab783262)

**Note: The values under "System > Environment Variable" are not included when exporting and must be entered manually. These variables are required because they are used in the HTTP (API) Client.**

* You can find the Environment Variable used in **Connections > HTTP (API) Client.**
* Here is the list of HTTP (API) Clients used.

![image](https://github.com/user-attachments/assets/b0cb0370-df1b-42a0-937c-e89148605699)

* Here is the list of Environment Variables used,  you can create it on **System > Environment Variables.**

![image](https://github.com/user-attachments/assets/74e03a3f-9122-4d80-a0d6-5c43f8b40db2)
