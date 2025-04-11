# Description
This section provides guidelines on installing the Akeneo-Shopify Template in your Alumio environment.

# Installation
To begin using the integration, you need to install the required template in Alumio.

**Step 1: Download the Integration Template**

* Go to the **GitHub Release Repository** [here](https://github.com/alumio-int/akeneo-shopify-templates/tags ).

* Ensure you have access to the required repository.

* Download the latest version of the integration template, by going to the latest tag page, scrolling down, finding the “Assets” section and clicking one of the file.
![image](https://github.com/user-attachments/assets/ef1e0d3f-ca48-4647-bc25-17ce7df9e18f)

* Extract it to your local directory.

* You'll get project structure as below 

![image](https://github.com/user-attachments/assets/ee6bcaa0-8301-4055-ba7f-e50bbbf7ab4c)

**Step 2: Import the Template into Alumio.**

* Log in to your **Alumio Dashboard**.

* Navigate to **System → Import / Export**.

![image](https://github.com/user-attachments/assets/7483ed55-72ee-4985-bbe4-12bc0a1ab79f)

* Go to each directory

* Make sure to import the entity.ndjson file first.

* Upload the downloaded template.

![image](https://github.com/user-attachments/assets/a47f26e0-88b6-442c-82ac-15b54f9be36d)

* You’ll see a list of the configurations ready to import. Select All and click the “Import configuration” button.

![image](https://github.com/user-attachments/assets/acdde544-988f-4600-993f-1e396006bbd9)

* Do the same for file **flow.ndjson**

![image](https://github.com/user-attachments/assets/666aa49a-8deb-45cb-b480-2aceff7a9716)

![image](https://github.com/user-attachments/assets/0f2b431a-f3ff-41cf-a3dd-db5bde405af1)

* Verify that all **Incoming, Routes, Outgoing, Transformers, and Schedulers** are correctly imported.

