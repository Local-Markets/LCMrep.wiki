# 1. Architecture & Data 

## 1.1. Deployment Diagram

The most notable changes were adding 2 new devices, representing the relational database made using MySQL and the connection to the OpenAI servers through an API key. The relational database contains many tables, but our buyer and seller tables are the two most important, which is why they are the only ones shown in the deployment diagram. The connection to the OpenAI server is done through an API key, and its purpose is to generate an image and send it back to the DJANGO application for later storage. Within the cloud server device, where we employ DJANGO as an executable environment, there were changes to the visual flow. We added multiple artifacts to represent the relationship between the different Python files, as well as the core DJANGO functionalities such as settings.py or urls.py. 

![Deployment Diagram](https://github.com/Local-Markets/LCMrep/assets/91969320/ae34724b-4310-441e-b328-b53a7afb98d6)
## 1.2. Component Diagram

The updated component diagram introduces significant enhancements to enrich the software system's functionality. Key additions include "ChatGPT Integration" for advanced conversational features, "Payment Processing" for handling transactions within the product gallery, and a "Search Engine" to improve content discoverability. Additionally, a "Notification Service" manages alerts and a "Data Analytics" component is now integrated to analyze system-wide performance metrics. These changes aim to streamline operations and enhance user engagement across the platform.

![Component Diagram](https://github.com/Local-Markets/LCMrep/assets/91969320/43519d43-9d79-46c8-bcf3-3694fabd4f35)

## 1.3. Data Model

This diagram did not have any change with respect to the previous sprint, this is because it was validated and was accepted as a diagram that covers the necessary tables with which we are working for the project, those necessary for the realization of the different functionalities, it should be noted that this diagram was made in the GenMyModel tool which does not allow to establish relationships between entities of type 1 to 1, so we worked only with a relationship of 1 to many and many to many.


![ER Diagram](https://github.com/Local-Markets/LCMrep/assets/91969320/77279891-ffd8-4f44-b0e6-8a9cb9b6c1d3)

# 2. Corporate Image

### Brand logo

![Local Market Logo](https://github.com/Local-Markets/LCMrep/assets/91969320/b186c45e-a1f7-4444-b1da-9c5334935cfa)

We seek to bridge the gap between your local sellers and you.

### Web App Screenshoots 

![Main Page](https://github.com/Local-Markets/LCMrep/assets/91969320/b50e4f4b-ff59-4d87-a9c8-0a6483ca88e3)

![Product Details](https://github.com/Local-Markets/LCMrep/assets/91969320/31171844-cb44-4e47-b6d9-c0b27e97c926)

![Seller Profile](https://github.com/Local-Markets/LCMrep/assets/91969320/805594e8-8a38-4fa0-bc14-81f3bb713ab2)

# 4. Video

> ### [Our Video](https://youtu.be/Sh-V_QCuFgc)

# 5. Project Management

## 5.1. Backlog

### [It can be accessed here.](https://github.com/orgs/Local-Markets/projects/1/views/1)


## 5.2. Weekly Meetings

A long of this last delivery time, we had 2 meeting in total. 
Here we perform reviews and ourselves opinions about the development of each team member requeriment.
Both sessions were short but we ensured that each one of us had a requeriment and solved among us any problem in the project.

## 5.3. Retrospective

The work during the project development process has been fruitful because each of the team members have worked and we have focused on being responsible with the various activities that are part of our project, for this was of the most importance to strengthen skills such as communication, punctuality, responsibility and teamwork.

All of us are happiness with the current VMP, in genereal we thoungh that it represents correctly the ideas that we had since the start, but we would like to complete the project, developmenting all funcionalities setted in the backlog.


# 6. Sprint Review

In  general all sprint reviews were positives, our classmates said that the concept, design and functionalities of our project looking good for them.
Some classmates also gave us recomendatios like: Increase the Logo size in the Main Header, Improve the user experience by implementing text help in the Header buttons and adding a home page access througth the logo text.