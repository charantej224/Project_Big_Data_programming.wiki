# Twitter Sentiment Analysis & Fake News Detection
### Increment 2
### Team - 5 (charan, prudhvi, nikita)

## Introduction

Internet has revolutionized many businesses, sectors for the past few years. It has been observed around 80% of data that’s collected by intelligent systems are from last 3-4 years. In observation of such huge hike in the data inflow, there exists also a need to safely capture the data with low cost and process them for a meaningful information. In the real world sense, a typical historic sales data could help us estimate the predictable growth and the factors around it. Inorder to perform such analysis with lost cost hardware and faster processing methods, one fundamental traditional frame work has been hadoop. Its has been successful echo system for big data management. 
 
This big data is hugely contributed by social media platforms like facebook, twitter, instagram and several others, where people express opinions and such information could be shared across world within few clicks and reads. In natural inclination towards the growth of data and opinions, it also open up scope for manipulation of content shared for personal and professional purposes. Our idea has been challenging this area of issues with two phases. The first phase heavily involved understanding sentiment of the people of a specific trending people in a nutshell also called sentiment analysis. Secondly, the sentiments shared or the news shared are also required to be genuine which brings us another challenge is fake news detection. 

## Background

The work presented in this document is an extension of our previous work (Increment 1 - Available in References). The previous work included in analysis of right set of data and architecting the whole solution and further implementing Map reduce to test the features available for building smart models for analysis of fake news detection and sentiment analysis. This phase of the project is heavily involved in implementations of our research performed in earlier increment. The work delivered as part of this increment is further discussed below in details.
    
Phase 2 (iteration 2) has been implementing changes for understanding sentiment analysis and fake news detection. Given the political context of the use case chosen, we had to create features of our own. Sentiment Analysis and Fake new Detection has been identified as the areas of development in this phase. 

## Limitations:
 
1.Limited by storage of the data files in Github due to restrictions around the amount of files to be used by github.
2.Only subset of the data has been considered for the training of the smart models, as the laptops we are using are limited by heavy use GPU to run the required capabilities. 
Lack of heavy computing PC and not having a central big data hadoop cluster, we have to run jobs in negotiated way in coordination of multiple PC’s

## Model Design:
 
   ## Details of Flow:

    The process starts from the twitter developer API which streams the twitter data source. The data then retrieved by using a python script using API tweepy. At this time of this data collection, some amounts of the data would be cleaned for the junk spaces and the non-printable characters.  The data collected would then be written to HDFS file system. A set of Map Reduce jobs would be executed in the HDFS to statically analyse the data streamed from the twitter and then rate them a score of how positive/negative and neutral the tweet. 
    
A python based script further executes on the data collected so far and then runs through the data to retrieve required columns. This is data is further trained by the model to build a positive, negative and neutral based tweets relating to the context of politics.

Flow Diagram:


 
 







 











































































































 
