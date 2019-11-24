# Twitter Sentiment Analysis & Fake News Detection
### Increment 2
### Team - 5 (charan, prudhvi, nikitha)

## Preview
The work presented in this document is an extension of our previous work (Increment 1 - Available in References). The previous work included in analysis of right set of data and architecting the whole solution and further implementing Map reduce to test the features available for building smart models for analysis of fake news detection and sentiment analysis. This phase of the project is heavily involved in implementations of our research performed in earlier increment. The work delivered as part of this increment is further discussed below in details.

**Introduction**

Internet has revolutionized many businesses, sectors for the past few years. It has been observed around 80% of data that’s collected by intelligent systems are from last 3-4 years. In observation of such huge hike in the data inflow, there exists also a need to safely capture the data with low cost and process them for a meaningful information. In the real world sense, a typical historic sales data could help us estimate the predictable growth and the factors around it. Inorder to perform such analysis with lost cost hardware and faster processing methods, one fundamental traditional frame work has been hadoop. Its has been successful echo system for big data management. 
 
This big data is hugely contributed by social media platforms like facebook, twitter, instagram and several others, where people express opinions and such information could be shared across world within few clicks and reads. In natural inclination towards the growth of data and opinions, it also open up scope for manipulation of content shared for personal and professional purposes. Our idea has been challenging this area of issues with two phases. The first phase heavily involved understanding sentiment of the people of a specific trending people in a nutshell also called sentiment analysis. Secondly, the sentiments shared or the news shared are also required to be genuine which brings us another challenge is fake news detection. 



 
## Dataset

	The initial data set used in increment is worth 100 MB which was used for feature extraction and analysis capabilities of the features presented. We wanted to test with huge amounts of data to understand the scalability of the application in the introduction of big data frameworks. This has resulted us in streaming of around 2.5 GB worth data for analysis. 
The data set can be found below:  
https://drive.google.com/open?id=1jk505J-mRSIBwCo430Ehs3KvADKgCZ-v  


## Limitations:
 
Limited by storage of the data files in Github due to restrictions around the amount of files to be used by github.
Only subset of the data has been considered for the training of the smart models, as the laptops we are using are limited by heavy use GPU to run the required capabilities. 
Lack of heavy computing PC and not having a central big data hadoop cluster, we have to run jobs in negotiated way in coordination of multiple PC’s

 
## Detail design of Features
### Data Extraction
	There are two attempts made to collect data via streaming. 

**Attempt1: Streaming with Apache SPARK.**
This attempt has seen an delay in streaming the tweets and they are returned using a micro batch process over a real time process, which doesn’t suit to get the real time analytics. 
 
**Attempt2: Streaming with Tweepy**
Using Tweepy has enabled us using the streaming real time processing, where we have dealt, sentiment analysis and fake new detection probability within the system. 

![](https://github.com/charantej224/Project_Big_Data_programming/blob/master/images/misc/Screenshot%20from%202019-11-18%2013-43-18.png)  

### Sentiment Analysis
**Training data**
	Training data for sentiment analysis with respect to Sentiment analysis has been a challenge as we found none of them really suitable for the scenario. So there was a need to extract features and label them within our ability. 

The streamed data using tweepy has been cleaned for any non printable characters, also junk data or no data streaming has been cleaned from the initial data set. 

Map Reduce from increment1 has been used with little modifications to change the way we can label the data, we have used a reference of words around 2.5K which helped to identify the intensity of the words. Such words in combination has been finally mapped with a score. This score can be from positive to negative or zero depending on the type of statement written. 
![](https://github.com/charantej224/Project_Big_Data_programming/blob/master/images/misc/Screenshot%20from%202019-11-18%2014-09-54.png)
![](https://github.com/charantej224/Project_Big_Data_programming/blob/master/images/misc/Screenshot%20from%202019-11-18%2014-10-08.png)  

**Model Build**  
After the map reduce run, a subset of the data is taken to run the flow. We are being limited by the GPU capability of the machine which would then help to build this model.
![](https://github.com/charantej224/Project_Big_Data_programming/blob/master/images/misc/Screenshot%20from%202019-11-18%2014-13-15.png)  
We have used deep learning model with three layered neural network to train the data with epochs of 20.

### Fake News Detector
**Training data**  
The training data for the fake news has been taken from the dataflair site, where an amazon s3 hosts the file for the reference data. This model has been used to train the system. 
We have TFIDF pattern to extract vectors from the sentences and then used part of the data to train the system. The accuracy has been noted at 94%. 
  
**Model Build**  
 We have used Passive Aggressive Classifier, to build the model. This model helps to get adjust the model when there is any mis classified example. 
![](https://github.com/charantej224/Project_Big_Data_programming/blob/master/images/misc/Screenshot%20from%202019-11-18%2014-18-39.png)  

### Live Streaming Analytics:
	Live streaming is enabled as a rest endpoint for streaming and generating the analytics for the app. When a rest endpoint is fired, a thread would be spawned to stream twitter for the amount of time given by the rest endpoint and then generate the response accordingly. The streamed text from the twitter would be fed to sentiment analysis and fake new detector model and then identifies which one falls into which category. The final report is generated with the name provided in the rest endpoint. 
  
**Request:**  
Request has been used to stream based on the time in the app and the final output would be stored with the file name mentioned in the request.
  
**Response:**  
As the response involves generating a report, this streamed request is handled by spawning new thread which will take care of the streaming process followed by the writing report.  The streamed text at real time would be fed to sentiment model and then fake news detection models which then performs the reports for the model and generates the final report onto disk in the form of a file. 


### Rest Enabled Server:
	These models have been tagged with rest server using a light weight rest server framework of flask. The model has been loaded and kept hot and ready, it would be possible to make it predictable with rest request response.

Three end points has been streamed to provide accurate response for the server.
* http://localhost:5000/sentiment-analyse
* http://localhost:5000/sentiment-analyse-stream
* http://localhost:5000/detect-fake-news


### Security Enhanced
In the first iteration, we have read the keys from the configuration without any protection. As we understand any solution that has been provided on an industrial scale has to be secured with using base64 encoded format. This based 64 encoded version of the string has been saved in the configurations for reading purposes.   
![](https://github.com/charantej224/Project_Big_Data_programming/blob/master/images/misc/Screenshot%20from%202019-11-18%2013-40-06.png)

## Analysis

A run of sample tests have been performed to observe the performance to be inline with the training set.
Performance analysed for Modes:
Sentiment Analysis Accuracy : 95.34
![](https://github.com/charantej224/Project_Big_Data_programming/blob/master/images/misc/Screenshot%20from%202019-11-18%2015-29-33.png)  
Fake new Detection : Accuracy: 93.05%
![](https://github.com/charantej224/Project_Big_Data_programming/blob/master/images/misc/Screenshot%20from%202019-11-18%2015-29-26.png)  
## Implementation

The implementation details are added to detailed features section and the highlights of the design and implementations are added as below. 

Below are the highlights of the implementation of the increment 2.
Map-Reduce Framework has been used within Java to apply the static sentiment analysis which has further helped in using the training set.
Flask light-weight rest server has been implemented to expose end points to understand sentiment analysis or fake news detector and to stream the data and report output after streaming certain amount of time.
Passive Aggressive Model for building the fake news detection API
Neural networks with scikit python API is used to understand sentiment analysis.
Postman testing tool for testing the rest endpoints. 
 
## Preliminary Results
  
## Project Management
* Increment 1 (Marked in Green)
* Increment 2 (Marked in Blue)

**Implementation status report**
* Work completed:
* Data Extraction
* Data Cleaning
* MapReduce Framework
* Static Sentiment Analysis
* Sentiment Analysis with Machine Learning Library
* Real time Streaming
* Fake news detection
* Performance with Data increase.
* Exposed as Rest Endpoint using Flask
* Analytics
* Project Report
* Description

Sentiment analysis has been completed in this increment by using scikit library with python. Main components in sentiment analysis included Data extraction, Model building, prediction. 
 
### Responsibility (Task, Person)

**Sentiment Analysis**
* Data Streaming & Extraction - Prudhvi, Charan
* Feature extraction - Nikitha, Charan
* Model build - Charan
* Documentation - Charan, Prudhvi, Nikitha (according to the above sections)

**Real time streaming**
* Using Spark (Removed later) - Charan, Prudhvi
* Using Tweepy - Charan, Nikitha
* Report generation - Charan
* Documentation - Charan, Prudhvi, Nikitha (according to the above sections)

**Fake news detection**
* Data Streaming & Extraction - Prudhvi, Charan
* Feature extraction - Nikitha, Charan
* Model build - Charan
* Documentation - Charan, Prudhvi, Nikitha (according to the above sections)

**Performance valuation**
* Comparison between 100 MB data & 2.5 GB Data - Charan, Nikitha

**Rest endpoints**
* End points build - Charan, Nikitha
* Integration with models -  Charan, Prudhvi
* Documentation  - Nikitha, Prudhvi

### Contributions (members/percentage)
**Sentiment Analysis**
* Data Streaming & Extraction - Prudhvi (80%), Charan (20%)
* Feature extraction - Nikitha (80%), Charan (20%)
* Model build - Charan (100%)
* Documentation - Charan 20% , Prudhvi 40%, Nikitha 40% (according to the above sections)

**Real time streaming**
* Using Spark (Removed later) - Charan( 40%), Prudhvi (60%)
* Using Tweepy - Charan (40%) , Nikitha (60%)
* Generate statistics of stream - Charan (70%), Prudhvi (15%), Nikitha (15%)
* Documentation - Charan 20% , Prudhvi 40%, Nikitha 40% (according to the above sections)

**Fake news detection**
* Data Streaming & Extraction - Charan( 50%), Prudhvi (50%)
* Feature extraction - Charan (50%) , Nikitha (50%)
* Model build - Charan - 100%
* Documentation - Charan 20% , Prudhvi 40%, Nikitha 40% (according to the above sections)

**Performance valuation**
* Comparison between 100 MB data & 2.5 GB Data - Charan 50% , Nikitha 50%

**Rest endpoints**
* End points build - Charan (70%), Nikitha(30%)
* Integration with models -  Charan (70%), Prudhvi (30%)
* Documentation - Charan 20% , Prudhvi 40%, Nikitha 40% (according to the above sections)

## Work to be completed
### Description
**Analytics**
* Loading map reduce resultant data to see how much tweets were supportive, negative and neutral.
* Analyse loading times of the HIVE and processing times of each query.

**Report**
* Final submission report with generating graph reports to see how performance can be visualized.
* Present betterment techniques applied (e,g, spark vs tweepy)

### Responsibility (Task, Person)
**Analytics**
* Loading map reduce resultant data to see how much tweets were supportive, negative and neutral. - Charan, Prudhvi
* Analyse loading times of the HIVE and processing times of each query. - Charan , Nikitha
**Report**
* Final submission report with generating graph reports to see how performance can be visualized. - Nikitha, Prudhvi
* Present betterment techniques applied (e,g, spark vs tweepy) - Charan
**Issues/Concerns**
* Issues were reported in the limitations section at was more representable there.

## References/Bibliography
* Increment 1 - https://docs.google.com/document/d/1M8b0C1t_acyihEUsasDQdKr0OvYWFZeTfB8g-wumQ2k/edit
* https://data-flair.training/blogs/advanced-python-project-detecting-fake-news/
* https://flask.palletsprojects.com/en/1.1.x/quickstart/
* https://developer.twitter.com/en/docs
