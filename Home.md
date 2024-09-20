### Api - Order (**mos-order-api**)
 
&nbsp;  

![Order Api](https://github.com/user-attachments/assets/996c8b5c-c8aa-469a-95b6-11a12b183631)

&nbsp;

The Order Api provides functionality for order data.

The endpoints available are:

* Get - **/order/{id}**, gets the order based on id.  
* Post - **/order/add**, adds an order.  
* Post - **/order/completed**, sets an order to completed status and places order details on the Service Bus (**sbns-microservices-order-system**) queue **sbq-order-completed** 

Security is via jwt token.

The Order Api is based on .NET 8, uses the MediatR design pattern and runs on a docker container.

The Github repository is integrated with Azure to provide continuous integration and continuous deployment (CI/CD) to an Azure App Service.

The workflow that carries out the CI/CD also executes a Postman collection of tests on the deployed api.

### Order Microservice Database Design

<img src="https://github.com/user-attachments/assets/2954e36f-539d-461b-9499-d106510dda8d" width="60%"/>  

### Code

The code for **mos-order-api** can be found at [code](https://github.com/HammerheadShark666/mos-order-api)
