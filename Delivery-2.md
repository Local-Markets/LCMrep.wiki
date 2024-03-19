# 1. Architecture & Data 

## 1.1. Deployment Diagram

![.](https://github.com/Local-Markets/LCMrep/blob/US001/PNGfiles/deployment-diagram.jpeg)
The deployment diagram is meant to represent the physicality of our software solution. As can be seen in the image, the software can be divided into 2 parts: The client/pc and the server. We considered adding a modem to the diagram, but chose otherwise, as there is no specific type of modem and/or internet that you need to access LocalMarket.

The client side of the deployment diagram consists of multiple execution environments, such as the operating system(Windows) and the browser(N/a). Through an HTTP connection with the server, the client side will constantly be reading the style.css file for all the HTML files that we'll be sending their way.

The Server side contains the Django-made program, which we plan to store in the cloud alongside our relational DB. The connection between the DB and Django will be made using the ODBC protocol.


## 1.2. Component Diagram

### UML Component Diagram

![image](https://github.com/Local-Markets/LCMrep/assets/142354885/e72374c9-3efd-49f8-b149-8cc65ac09cbc)

The diagram is a simplified visualization of the general components the backend will have. It shows how each system interacts with one another. Keep in mind there will be other functions and sub-systems within each of these general components but this is just to showcase the overall structure of the system. 


## 1.3. Data Model

### Data persistence diagram (relational model)

![](https://github.com/Local-Markets/LCMrep/assets/130711255/16ed03a6-1492-4a35-9cef-22c85510ac3c)


This is the relational diagram of our project, a diagram which supports the structure of our database, which will be a database made in MySQL software. The realization of this diagram was done in GenMyModel, therefore, it is important to note that the program did not allow to establish 1 to 1 relationships between the different entities.

On the other hand, our diagram explains in a very clear way which are the entities (classes) that we are considering for the realization of our project, at the same time we are establishing which are the attributes that are taken into account for each entity, some private and others public.

Finally, it is important to clarify that this is the diagram that outlines the entire structure of our database, but even so this may change over time and the new needs that may arise.


# 2. Mockups

## Welcome view

![bienvenido](https://github.com/Local-Markets/LCMrep/assets/130711255/7d013126-90ca-4db8-ba87-61bcd212aaa5)

## Register view

![register](https://github.com/Local-Markets/LCMrep/assets/130711255/882219a3-8187-4008-86b6-7e2eaff66203)

## Community view

![comunidad de verdad](https://github.com/Local-Markets/LCMrep/assets/130711255/90897ad7-04fa-46f9-877f-641848b28048)

## Product entry view

![product](https://github.com/Local-Markets/LCMrep/assets/130711255/6276d2f4-56f8-47a5-bd26-cbf4cd1fb7c1)

## Seller view

![thiss](https://github.com/Local-Markets/LCMrep/assets/130711255/d75c9466-9397-47b8-b742-1692721da9a3)


# 3. Repository 

### Link to the repository where the requested file is located:

* https://github.com/Local-Markets/LCMrep
* Of note: the actual code is being stored in branch #US004.


# 4. Video

* [Local Market - Second Video](https://www.youtube.com/watch?v=4F7LGrum6uY&ab_channel=SantiagoBetancur)


# 5. Project management 

### Video retrospective:


The work during the project development process has been fruitful because each of the team members have worked and we have focused on being responsible with the various activities that are part of our project, for this was of utmost importance to strengthen skills such as communication, punctuality, responsibility and teamwork.

Throughout this second delivery we started directly with the architecture of the project and all the basic structure that it should have, for this we developed the diagrams requested that helped us to understand clearly and concisely all the fundamental elements to take into account in our project.

From this delivery onwards, we have as a goal and objective to advance much more with the physical part of our project, develop the code in a more efficient and productive way to be able to advance more with the project and not allow us to delay with the pending work, for that reason we have investigated with more frequencies diverse technologies that would help us and facilitate us with the development of the work.

We also have more responsibilities since we are entering a more advanced stage of software development where we have to allow the page to have main functionalities such as adding a product, visualizing a product and other functionalities that must be integrated to the platform.

On the other hand, each of the team members has been assigned a functionality belonging to one of the most important of the project, which is the one they will work with during this process.

Talking about the difficulties we have had, we have had some problems mainly with the organization and the time available for the development of the project due to other responsibilities either extracurricular or other university activities, and we are committed to be more organized in that aspect, but also each member is always at service and available to work or meet for issues related to the project.

We have also had some more specific doubts in relation to the code of the project, since some of us are first timers, some concepts can still cause doubts for not having the complete skill in projects of this type, but we always have the desire to learn and improve to forge us as better developers.

As best practices we consider holding casual meetings to talk, communicate changes in the project, problems by any of the members, etc.. in this way we get to get a comprehensive and more organized work based on mutual support.
