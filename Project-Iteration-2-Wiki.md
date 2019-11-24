**Twitter Sentiment Analysis & Fake News Detection**

**Increment 2**

**Team - 5 (charan, prudhvi, nikitha)**

1. **Introduction**

Internet has revolutionized many businesses, sectors for the past few years. It has been observed around 80% of data that’s collected by intelligent systems are from last 3-4 years. In observation of such huge hike in the data inflow, there exists also a need to safely capture the data with low cost and process them for a meaningful information. In the real world sense, a typical historic sales data could help us estimate the predictable growth and the factors around it. Inorder to perform such analysis with lost cost hardware and faster processing methods, one fundamental traditional frame work has been hadoop. Its has been successful echo system for big data management. 

This big data is hugely contributed by social media platforms like facebook, twitter, instagram and several others, where people express opinions and such information could be shared across world within few clicks and reads. In natural inclination towards the growth of data and opinions, it also open up scope for manipulation of content shared for personal and professional purposes. Our idea has been challenging this area of issues with two phases. The first phase heavily involved understanding sentiment of the people of a specific trending people in a nutshell also called **sentiment analysis**. Secondly, the sentiments shared or the news shared are also required to be genuine which brings us another challenge is **fake news detection**. 

2. **Background
**

The work presented in this document is an extension of our previous work (Increment 1 - Available in References). The previous work included in analysis of right set of data and architecting the whole solution and further implementing Map reduce to test the features available for building smart models for analysis of fake news detection and sentiment analysis. This phase of the project is heavily involved in implementations of our research performed in earlier increment. The work delivered as part of this increment is further discussed below in details.
	

Phase 2 (iteration 2) has been implementing changes for understanding sentiment analysis and fake news detection. Given the political context of the use case chosen, we had to create features of our own. **Sentiment Analysis and Fake new Detection** has been identified as the areas of development in this phase. 

3. **Limitations:**

    * Limited by storage of the data files in Github due to restrictions around the amount of files to be used by github.

    * Only subset of the data has been considered for the training of the smart models, as the laptops we are using are limited by heavy use GPU to run the required capabilities. 

Lack of heavy computing PC and not having a central big data hadoop cluster, we have to run jobs in negotiated way in coordination of multiple PC’s

4. **Model Design:**

    * **Details of Flow:**


	The process starts from the twitter developer API which streams the twitter data source. The data then retrieved by using a python script using API tweepy. At this time of this data collection, some amounts of the data would be cleaned for the junk spaces and the non-printable characters.  The data collected would then be written to HDFS file system. A set of Map Reduce jobs would be executed in the HDFS to statically analyse the data streamed from the twitter and then rate them a score of how positive/negative and neutral the tweet. 
	
A python based script further executes on the data collected so far and then runs through the data to retrieve required columns. This is data is further trained by the model to build a positive, negative and neutral based tweets relating to the context of politics. 

    * **Flow Diagram:**

![image alt text](https://github.com/charantej224/Project_Big_Data_programming/blob/master/images/Increment%202%20Wiki/image_0.png)

    * Architecture Diagram:

        1. PreProcessing:

        2. Sentiment Analysis:

        3. Fake news detection

![image alt text](https://github.com/charantej224/Project_Big_Data_programming/blob/master/images/Increment%202%20Wiki/image_1.png)

5. **Dataset
	**

    * **Design of Data:**

	Below are the schema details of the tables. Twitter data has been designed in a way some details related to profile are also collected. The scope of this analysis is limited to tweet in the twitter. The analysis of the type of the author based on the details collected from twitter is not in the scope of this project. 

Reference Data: **[AFINN.tx**t](https://github.com/charantej224/Project_Big_Data_programming/blob/master/dataset/AFINN.txt)

<table>
  <tr>
    <td>Column name</td>
    <td>Description </td>
  </tr>
  <tr>
    <td>Predictable Word </td>
    <td>Words that are used commonly.</td>
  </tr>
  <tr>
    <td>Score of the word</td>
    <td>A word can be positive or negative, such words are used to understand a whole sentence. </td>
  </tr>
</table>


Training Data : [fake_or_real_news.csv](https://github.com/charantej224/Project_Big_Data_programming/blob/master/dataset/fake_or_real_news.csv)

<table>
  <tr>
    <td>Column name</td>
    <td>Description </td>
  </tr>
  <tr>
    <td>ID</td>
    <td>Words that are used commonly.</td>
  </tr>
  <tr>
    <td>Title</td>
    <td>Title of the topic </td>
  </tr>
  <tr>
    <td>Text</td>
    <td>Detailed text which would be used for training purposes to understand the genuinity of the data.</td>
  </tr>
  <tr>
    <td>Label</td>
    <td>Labeling the data Fake/Real</td>
  </tr>
</table>



Training Data : twitter stream data

<table>
  <tr>
    <td>Column name</td>
    <td>Description </td>
  </tr>
  <tr>
    <td>Author Name</td>
    <td>Name of the author from the twitter streamed data</td>
  </tr>
  <tr>
    <td>Author Location</td>
    <td>Location of the author from the twitter streamed data</td>
  </tr>
  <tr>
    <td>Author description</td>
    <td>Author description in his own words.</td>
  </tr>
  <tr>
    <td>Created </td>
    <td>Tweet created at the time</td>
  </tr>
  <tr>
    <td>Source</td>
    <td>Source from which tweet has been sent, web or mobile or any other means.</td>
  </tr>
  <tr>
    <td>Text</td>
    <td>The real tweet message. </td>
  </tr>
</table>





    * **Details of Data:**

	The initial data set used in increment is worth 100 MB which was used for feature extraction and analysis capabilities of the features presented. We wanted to test with huge amounts of data to understand the scalability of the application in the introduction of big data frameworks. This has resulted us in streaming of around 2.5 GB worth data for analysis. 

The data set can be found below:**
**[https://drive.google.com/open?id=1jk505J-mRSIBwCo430Ehs3KvADKgCZ-v](https://drive.google.com/open?id=1jk505J-mRSIBwCo430Ehs3KvADKgCZ-v)

The data set is used for reference purposes are placed here.

[https://github.com/charantej224/Project_Big_Data_programming/tree/master/dataset](https://github.com/charantej224/Project_Big_Data_programming/tree/master/dataset)

6. **Analysis of Data Set**

    * Data Processing through Hadoop Ecosystem

        4. **Hadoop File System (HDFS)**
	
	Hadoop File system is used to host the required streamed content of the file, The raw data streamed if further processed for the meaningful features using map reduce. The streamed data with the tweets that looks like below screen are placed in HDFS file system through which the Map reduce works on. The file size of streamed data is about 2.5 GB where its only focussed on the political issue which is leading in current affairs. 

![image alt text](https://github.com/charantej224/Project_Big_Data_programming/blob/master/images/Increment%202%20Wiki/image_2.png)

        5. **Map Reduce Process
**
	Map reduce framework works in two phases, firstly the data is properly mapped based on the computations executed post cleaning the data, the data in the second phase do the reduce is used to produce the final data which is mostly ironed out and ready for training and testing purposes.  The process of Map reduce is executed with java. 

![image alt text](https://github.com/charantej224/Project_Big_Data_programming/blob/master/images/Increment%202%20Wiki/image_3.png)![image alt text](https://github.com/charantej224/Project_Big_Data_programming/blob/master/images/Increment%202%20Wiki/image_4.png)![image alt text](https://github.com/charantej224/Project_Big_Data_programming/blob/master/images/Increment%202%20Wiki/image_5.png)

        6. **Streaming**
	
	Twitter has been streamed initially using spark streaming technique, where there was a real slow down in the streaming which did felt like out of time streaming and then have to conclude using the Tweepy API. Which has collected tweets by implementing a listener in python, This API is further also used to enable real time streaming and real time analytics analysis 


        7. **Analytics with HIVE (In Scope for next & final Iteration)**
	Analytics has to be extracted out of the 2.5 GB data to see how the politics affairs has been rated and accordingly reports to be generated. 

A run of sample tests have been performed to observe the performance to be inline with the training set.**
**

**Performance analysed for Modes:
**

Sentiment Analysis Accuracy : 95.34
![image alt text](https://github.com/charantej224/Project_Big_Data_programming/blob/master/images/Increment%202%20Wiki/image_6.png)

Fake new Detection : Accuracy: 93.05%
![image alt text](https://github.com/charantej224/Project_Big_Data_programming/blob/master/images/Increment%202%20Wiki/image_7.png)

7. **Implementation**

    * **Data Extraction
	**There are two attempts made to collect data via streaming. 

Attempt1: Streaming with Apache SPARK. **
**This attempt has seen an delay in streaming the tweets and they are returned using a micro batch process over a real time process, which doesn’t suit to get the real time analytics. 

Attempt2: Streaming with Tweepy**
**Using Tweepy has enabled us using the streaming real time processing, where we have dealt, sentiment analysis and fake new detection probability within the system. **

**![image alt text](https://github.com/charantej224/Project_Big_Data_programming/blob/master/images/Increment%202%20Wiki/image_8.png)

**
**

    * **Sentiment Analysis**

        8. Training data

	Training data for sentiment analysis with respect to Sentiment analysis has been a challenge as we found none of them really suitable for the scenario. So there was a need to extract features and label them within our ability. 

The streamed data using tweepy has been cleaned for any non printable characters, also junk data or no data streaming has been cleaned from the initial data set. 

Map Reduce from increment1 has been used with little modifications to change the way we can label the data, we have used a reference of words around 2.5K which helped to identify the intensity of the words. Such words in combination has been finally mapped with a score. This score can be from positive to negative or zero depending on the type of statement written. 
![image alt text](https://github.com/charantej224/Project_Big_Data_programming/blob/master/images/Increment%202%20Wiki/image_9.png)

        9. Model Build**
**After the map reduce run, a subset of the data is taken to run the flow. We are being limited by the GPU capability of the machine which would then help to build this model.

We have used deep learning model with three layered neural network to train the data with epochs of 20.

![image alt text](https://github.com/charantej224/Project_Big_Data_programming/blob/master/images/Increment%202%20Wiki/image_10.png)

    * **Fake News Detector**

        10. **Training data
**The training data for the fake news has been taken from the dataflair site, where an amazon s3 hosts the file for the reference data. This model has been used to train the system. 

We have TFIDF pattern to extract vectors from the sentences and then used part of the data to train the system. The accuracy has been noted at 94%.

        11. **Model Build
** We have used Passive Aggressive Classifier, to build the model. This model helps to get adjust the model when there is any mis classified example. **
**![image alt text](https://github.com/charantej224/Project_Big_Data_programming/blob/master/images/Increment%202%20Wiki/image_11.png)

    * **Live Streaming Analytics:
	**Live streaming is enabled as a rest endpoint for streaming and generating the analytics for the app. When a rest endpoint is fired, a thread would be spawned to stream twitter for the amount of time given by the rest endpoint and then generate the response accordingly. The streamed text from the twitter would be fed to sentiment analysis and fake new detector model and then identifies which one falls into which category. The final report is generated with the name provided in the rest endpoint. 


**Request:**

Request has been used to stream based on the time in the app and the final output would be stored with the file name mentioned in the request.

![image alt text](https://github.com/charantej224/Project_Big_Data_programming/blob/master/images/Increment%202%20Wiki/image_12.png)


**Response:
**As the response involves generating a report, this streamed request is handled by spawning new thread which will take care of the streaming process followed by the writing report.  The streamed text at real time would be fed to sentiment model and then fake news detection models which then performs the reports for the model and generates the final report onto disk in the form of a file. 
![image alt text](https://github.com/charantej224/Project_Big_Data_programming/blob/master/images/Increment%202%20Wiki/image_13.png)

    * **Rest Enabled Server:
	**These models have been tagged with rest server using a light weight rest server framework of flask. The model has been loaded and kept hot and ready, it would be possible to make it predictable with rest request response.

Three end points has been streamed to provide accurate response for the server.

[http://localhost:5000/sentiment-analyse](http://localhost:5000/sentiment-analyse)
[http://localhost:5000/sentiment-analyse-stream](http://localhost:5000/sentiment-analyse-stream)
[http://localhost:5000/detect-fake-news](http://localhost:5000/detect-fake-news)


![image alt text](https://github.com/charantej224/Project_Big_Data_programming/blob/master/images/Increment%202%20Wiki/image_14.png)![image alt text](https://github.com/charantej224/Project_Big_Data_programming/blob/master/images/Increment%202%20Wiki/image_15.png)

![image alt text](https://github.com/charantej224/Project_Big_Data_programming/blob/master/images/Increment%202%20Wiki/image_16.png)![image alt text](https://github.com/charantej224/Project_Big_Data_programming/blob/master/images/Increment%202%20Wiki/image_17.png)![image alt text](https://github.com/charantej224/Project_Big_Data_programming/blob/master/images/Increment%202%20Wiki/image_18.png)![image alt text](https://github.com/charantej224/Project_Big_Data_programming/blob/master/images/Increment%202%20Wiki/image_19.png)![image alt text](https://github.com/charantej224/Project_Big_Data_programming/blob/master/images/Increment%202%20Wiki/image_20.png)

    * **Security Enhanced
	**In the first iteration, we have read the keys from the configuration without any protection. As we understand any solution that has been provided on an industrial scale has to be secured with using base64 encoded format. This based 64 encoded version of the string has been saved in the configurations for reading purposes. 

![image alt text](https://github.com/charantej224/Project_Big_Data_programming/blob/master/images/Increment%202%20Wiki/image_21.png)**
**

8. **Results:**

    * **Sentiment Analysis with Rest Endpoint:
**
**Request: 
**A Request to analyse sentiment can be sent in the format below, the model with analyse option is hosted in the port 5000 in local host for the testing. 
**
**![image alt text](https://github.com/charantej224/Project_Big_Data_programming/blob/master/images/Increment%202%20Wiki/image_22.png)**

Response: 
**The response sent to the server is analysed further and then identified as positive response after feeding it to the model. 
**
**![image alt text](https://github.com/charantej224/Project_Big_Data_programming/blob/master/images/Increment%202%20Wiki/image_23.png)

    * **Fake new detection with Rest Endpoint:**
**Request: 
**A Request to analyse genuinity of the text, it has been tested with one the message that’s already sent to the app and it has resulted in proving to be real. 
**
**![image alt text](https://github.com/charantej224/Project_Big_Data_programming/blob/master/images/Increment%202%20Wiki/image_24.png)**

Response: 
**The response sent to the client after analyzing the fake new detection scenario and then came out as the message being real deal and not faked by the user.
![image alt text](https://github.com/charantej224/Project_Big_Data_programming/blob/master/images/Increment%202%20Wiki/image_25.png)**
****
**

    * **Streaming API and to generate Report**
**Request: 
**A Request is sent to analyse the stream of the data and sentiments and genuineness of tweet. The request do mention the time required to stream the app to generate the twitter feed and analyse for the sentiments and the fake new detection analysis. 
**
**![image alt text](https://github.com/charantej224/Project_Big_Data_programming/blob/master/images/Increment%202%20Wiki/image_26.png)**

Response: 
**Response would appear as immediately processed and the response would be returned back. Behind the scenes a thread is spawned to complete the analysis related to sentiment and new being fake or real. Once after the streaming is complete after specified amount of time in the request, then report is generated as below. 
![image alt text](https://github.com/charantej224/Project_Big_Data_programming/blob/master/images/Increment%202%20Wiki/image_27.png)

![image alt text](https://github.com/charantej224/Project_Big_Data_programming/blob/master/images/Increment%202%20Wiki/image_28.png)

9. **Project Management
**Increment 1 (Marked in Green)
Increment 2 (Marked in Blue)

    * **Implementation status report**

        12. **Work completed:**

            1. **Description**

                1. Sentiment analysis has been completed in this increment by using scikit library with python. Main components in sentiment analysis included Data extraction, Model building, prediction. 

                2. Data Extraction

                3. Data Cleaning

                4. MapReduce Framework

                5. Static Sentiment Analysis

                6. Sentiment Analysis with Machine Learning Library

                7. Real time Streaming

                8. Fake news detection

                9. Performance with Data increase.

                10. Exposed as Rest Endpoint using Flask

                11. Analytics

                12. Project Report

            2. **Responsibility (Task, Person)**

                13. Sentiment Analysis

                    1. Data Streaming & Extraction - Prudhvi, Charan

                    2. Feature extraction - Nikitha, Charan

                    3. Model build - Charan

                    4. Documentation - Charan, Prudhvi, Nikitha (according to the above sections)

                14. Real time streaming

                    5. Using Spark (Removed later) - Charan, Prudhvi

                    6. Using Tweepy - Charan, Nikitha

                    7. Report generation - Charan

                    8. Documentation - Charan, Prudhvi, Nikitha (according to the above sections)

                15. Fake news detection

                    9. Data Streaming & Extraction - Prudhvi, Charan

                    10. Feature extraction - Nikitha, Charan

                    11. Model build - Charan

                    12. Documentation - Charan, Prudhvi, Nikitha (according to the above sections)

                16. Performance valuation

                    13. Comparison between 100 MB data & 2.5 GB Data - Charan, Nikitha

                17. Rest endpoints

                    14. End points build - Charan, Nikitha

                    15. Integration with models -  Charan, Prudhvi

                    16. Documentation  - Nikitha, Prudhvi

            3. **Contributions (members/percentage)**

                18. Sentiment Analysis

                    17. Data Streaming & Extraction - Prudhvi (80%), Charan (20%)

                    18. Feature extraction - Nikitha (80%), Charan (20%)

                    19. Model build - Charan (100%)

                    20. Documentation - Charan 20% , Prudhvi 40%, Nikitha 40% (according to the above sections)

                19. Real time streaming

                    21. Using Spark (Removed later) - Charan( 40%), Prudhvi (60%)

                    22. Using Tweepy - Charan (40%) , Nikitha (60%)

                    23. Generate statistics of stream - Charan (70%), Prudhvi (15%), Nikitha (15%)

                    24. Documentation - Charan 20% , Prudhvi 40%, Nikitha 40% (according to the above sections)

                20. Fake news detection

                    25. Data Streaming & Extraction - Charan( 50%), Prudhvi (50%)

                    26. Feature extraction - Charan (50%) , Nikitha (50%)

                    27. Model build - Charan - 100%

                    28. Documentation - Charan 20% , Prudhvi 40%, Nikitha 40% (according to the above sections)

                21. Performance valuation

                    29. Comparison between 100 MB data & 2.5 GB Data - Charan 50% , Nikitha 50%

                22. Rest endpoints

                    30. End points build - Charan (70%), Nikitha(30%)

                    31. Integration with models -  Charan (70%), Prudhvi (30%)

                    32. Documentation - Charan 20% , Prudhvi 40%, Nikitha 40% (according to the above sections)

        13. **Work to be completed**

            4. **Description**

                23. Analytics 

                    33. Loading map reduce resultant data to see how much tweets were supportive, negative and neutral.

                    34. Analyse loading times of the HIVE and processing times of each query.

                24. Report

                    35. Final submission report with generating graph reports to see how performance can be visualized.

                    36. Present betterment techniques applied (e,g, spark vs tweepy)

            5. **Responsibility (Task, Person)**

                25. Analytics 

                    37. Loading map reduce resultant data to see how much tweets were supportive, negative and neutral. - Charan, Prudhvi

                    38. Analyse loading times of the HIVE and processing times of each query. - Charan , Nikitha

                26. Report

                    39. Final submission report with generating graph reports to see how performance can be visualized. - Nikitha, Prudhvi

                    40. Present betterment techniques applied (e,g, spark vs tweepy) - Charan

            6. **Issues/Concerns**

                27. Issues were reported in the limitations section at was more representable there.

10. **References/Bibliography**

    * Increment 1 - [https://docs.google.com/document/d/1M8b0C1t_acyihEUsasDQdKr0OvYWFZeTfB8g-wumQ2k/edit](https://docs.google.com/document/d/1M8b0C1t_acyihEUsasDQdKr0OvYWFZeTfB8g-wumQ2k/edit)

    * [https://data-flair.training/blogs/advanced-python-project-detecting-fake-news/](https://data-flair.training/blogs/advanced-python-project-detecting-fake-news/)

    * [https://flask.palletsprojects.com/en/1.1.x/quickstart/](https://flask.palletsprojects.com/en/1.1.x/quickstart/)

    * [https://developer.twitter.com/en/docs](https://developer.twitter.com/en/docs)

