Application programming interface (API) is a set of rules and tools that allows different software applications to communicate with each other.
This section will help you understand what API documentation is and how it can be directly published using Postman application.

 APIs are used to enable the integration of different software systems, allowing them to work together and share data. In simpler terms, an API acts as a bridge between different software applications, allowing them to interact and exchange data in a standardized way.

![](https://github.com/ManasiNS/my-first-UA-dev-proj/blob/main/api.png)

# What is API documentation?

API documentation is like a user manual for software developers. It includes details on the available functions, the format of data you can send and receive, and any other rules or requirements for using the API.

# What is Postman?

Postman is a popular collaboration platform for API development which provides a user-friendly graphical interface that allows developers to create, test, and manage APIs more efficiently.

# Steps to create API documentation using Postman.

Make sure to have the latest desktop application version of Postman, else [click here](https://www.postman.com/downloads/) to download.

## 1. Create a new collection.

Postman collections serve as a convenient way to save, reuse, and share your API requests seamlessly. To create a new collection, click on the "+" icon as illustrated in the below image. Choose "Blank collection", and provide a meaningful name to the collection for future reference. Add a concise description to help the teammates understand the APIs better.

![fotor-202312181072](https://github.com/ManasiNS/my-first-UA-dev-proj/assets/85552254/f97eac09-6b40-4c1f-afc9-f771ba236fba)

## 2. Add requests to your collection.

Add the desired APIs in your collection. Click on "Add a request" to add an API request with your desired method. When initiating an API request, the client communicates with the API server through the HTTP protocol. This request includes information about the intended action, such as data retrieval or modification, along with any essential parameters or data needed to execute the request successfully. Postman offers an advantage wherein it allows user to validate and assess the requests before adding them into the documentation.

![3-fotor-20231218103158](https://github.com/ManasiNS/my-first-UA-dev-proj/assets/85552254/1c82041e-44f4-425f-82ad-8d574b87f74c)

## 3. Create requests with respective methods.
_**This documentation has been created with an example for better understanding purpose. The APIs used are taken from [https://fakestoreapi.com/](https://fakestoreapi.com/).**_

An API endpoint serves as a dedicated URL that functions as a gateway for accessing and manipulating data stored on a server. Usually, the base URL remains the same while the endpoints change corresponding to the desired action.

### > GET Request

When clicked on "Add a request", it will take you to the section where API can be entered, and subsequently desired method can be selected. Description can be added to API requests as well. On the right-hand side, documentation is available. Therefore, side-by-side, you can make changes to the documentation. GET Request retrieves the complete list of all the available products.

![4-fotor-202312181239](https://github.com/ManasiNS/my-first-UA-dev-proj/assets/85552254/368dad71-4eba-4981-bc7c-47b240756501)

On clicking "Send", the response, with 200 status is displayed at the bottom in JSON format. **Click "Save" to save the request**. You can change the format of the response as well. The same steps can be repeated while adding different requests to the collection.

### > POST Request

POST Request is used to add /create a record in the existing data, in this case, the product list. I have created an "id" here, other parameters can be sent in the body of the request, if required.

![5-fotor-20231218124516](https://github.com/ManasiNS/my-first-UA-dev-proj/assets/85552254/09cad0a1-9f6b-4c70-89fe-a8dc069610e4)

On clicking "Send", the response, with 200 status is displayed at the bottom in JSON format. This means that the new record has been successfully created. **Click "Save" to save the request**.

### > DELETE Request

DELETE Request is used to delete a particular record in the data. Enter the endpoint and click send.

![6-fotor-2023121813543](https://github.com/ManasiNS/my-first-UA-dev-proj/assets/85552254/2c9b2f9c-a8f6-4ff8-bdef-df79997cae93)

On clicking "Send", the response, with 200 status is displayed at the bottom in JSON format. This means that the record whose id=6, has been successfully deleted. **Click "Save" to save the request**. We have created a collection called "Product List". 

# Steps to publish the API documentation

## 1. View Documentation

Click on the three dots beside the collection (Product List) and select the "View documentation" option from the dropdown. This gives you an idea of how the documentation looks on publishing it and allows you to do some customizations.

![7-fotor-20231218142610](https://github.com/ManasiNS/my-first-UA-dev-proj/assets/85552254/22746de2-1b5b-49d9-aa68-528e8689da0a)

## 2. Thoroughly verify the documentation

The final documentation is displayed, view the documentation carefully before making further changes with respect to content of the documentation. If any changes are required, they can directly be edited on this page. There is a **Table of content** section on the right-hand side which allows you to jump to the particular section. On clicking "Open Request", you will be re-directed to the respective request page.

![8 1-fotor-20231218144411](https://github.com/ManasiNS/my-first-UA-dev-proj/assets/85552254/8763a515-10cd-46e0-9bc6-f7dc05d28330)

After reviewing the documentation, click "Publish" button, which is highlighted with a red on the image above. 

## 3. Decide how your publication is seen.

There are various options available on Postman to customize your documentation, to increase its availability and readability. It can be SEO-optimized to ensure its wide reach. The theme and appearance can be changed as per your requirements. URL can be under a custom domain as well. Once the documentation has been configured to your liking, click "Preview Documentation" for the final appearance before publishing.

![9 1-fotor-20231218145234](https://github.com/ManasiNS/my-first-UA-dev-proj/assets/85552254/02a93f5b-c366-4dca-b075-b5f3e1834d8d)

## 4. Publish

You can choose to either publish your documentation in a preferred environment or make it available as an open-source documentation through a public URL.
Click the "Publish" button. 

![10 1-fotor-2023121815319](https://github.com/ManasiNS/my-first-UA-dev-proj/assets/85552254/10001703-f4ac-407d-a379-3119aceb57bf)

## 5. URL of the API documentation

 On clicking Publish, you will be redirected to a page that lists your settings and states that the documentation has been published. It also provides the public URL for your API documentation. There are also options to unpublish and change your settings in case of any last-minute corrections.

![11-fotor-20231218151627](https://github.com/ManasiNS/my-first-UA-dev-proj/assets/85552254/8744a683-be01-4df9-8bcc-716f03167773)

The Publication is now available for the public and will look like this.

![12-fotor-20231218152040](https://github.com/ManasiNS/my-first-UA-dev-proj/assets/85552254/b04759cb-479d-4ae9-84a2-a0ffb4157c96)

### References

Visit this link to view the detailed video explanation in case you are completely new to Postman: 

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/X8ZWNuztB_E/0.jpg)](https://www.youtube.com/watch?v=X8ZWNuztB_E)





 



 












