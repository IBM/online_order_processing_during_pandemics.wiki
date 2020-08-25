Welcome to the online_order_processing_during_pandemics wiki!

# Short title

Online order processing during pandemics

# Long title

Use Watson Assistant to automate online order processing during pandemics

# Author

> Provide names and IBM email addresses.

* Sharath Kumar R K  <sharrkum@in.ibm.com>
* Manoj Jahgirdar  <manoj.jahgirdar@in.ibm.com>
* Srikanth Manne  <srikanth.manne@in.ibm.com>
* Rahul Reddy Ravipally <raravi86@in.ibm.com>
* Manjula G. Hosurmath  <mhosurma@in.ibm.com>

# URLs

### Github repo

* [Online order processing during pandemics](https://github.com/IBM/online_order_processing_during_pandemics)

### Other URLs

* Video Demo link: https://www.youtube.com/watch?v=vTwmCrSZr_k

# Summary

In this code pattern, we build an AI-powered backend system that can take the daily essentials orders through online mode. The system processes the incoming text request by converting it to formatted orders list. An effective way of processing the information quickly. This AI powered backend system can be later connected to the inventory database for optimising supply chain management. This solution will be applicable to various domains such as ordering medicines and ordering daily essentials (groceries), etc.

# Technologies

* [Python](https://developer.ibm.com/technologies/python/): An open-source interpreted high-level programming language for general-purpose programming.

* [Data science](https://developer.ibm.com/technologies/data-science/): Analyze structured and unstructured data to extract knowledge and insights.

* [Web development](https://developer.ibm.com/technologies/web-development/): Use open-standards technologies to build modern web apps.

# Description

How do we stop panic amongst people of hoarding essentials during lockdown? How do we enable people to procure essentials through digital mode? 

Nowadays, its a bit risky to visit a supermarket for grocery shopping given the social distancing factor. Our solution offers you online grocery shopping at your fingertips to manage your needs effortlessly. 

In this code pattern, we build an AI-powered backend system that can take the daily essentials orders through online mode. The system processes the incoming text request by converting it to formatted orders list. An effective way of processing the information quickly.

This AI powered backend system can be later connected to the inventory database for optimising supply chain management. This solution will be applicable to various domains such as ordering medicines and ordering daily essentials (groceries), etc.

# Flow

![](https://github.com/IBM/online_order_processing_during_pandemics/blob/master/doc/source/images/architecture.png)

1. Feed the data to Watson Assistant service.
2. Convert the text into Intents, Entities & enable conversation.
3. Extract the order & customer details from the text.
4. These extracted attributes gets stored on Db2 database on cloud.
5. Visualize the order and customer details from the input text on a dashboard.

# Instructions

> Find the detailed steps for this pattern in the [readme file](https://github.com/IBM/online_order_processing_during_pandemics/blob/master/README.md). The steps will show you how to:

1. Clone the repo
2. Setup Watson Assistant
3. Setup IBM Db2
4. Add the Credentials to the Application
5. Deploy the Application to Cloud Foundry
6. Analyze the results

# Components and services

* [Watson Assistant](https://cloud.ibm.com/catalog/services/watson-assistant)
* [Watson Studio](https://cloud.ibm.com/catalog/services/watson-studio)
* [Cloud Object Storage](https://cloud.ibm.com/catalog/services/cloud-object-storage)
* [IBM DB2](https://cloud.ibm.com/catalog/services/db2)

# Runtimes

* Python 3
* JavaScript

# Related IBM Developer content

> List any IBM Developer resources that are closely related to this pattern, such as other patterns, blog posts, tutorials, etc..

* [Offline order processing system during pandemic](https://developer.ibm.com/technologies/artificial-intelligence/patterns/ai-powered-backend-system-for-order-processing-during-pandemics)
* [Create an AI powered dashboard for realtime predictions & recommendations](url): <<**Content under progress**>>

