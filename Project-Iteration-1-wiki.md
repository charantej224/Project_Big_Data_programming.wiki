**Team - 5**

Charan Tej Thota-26

Prudhvi Reddy Malkapuram-18

Sai Bhavani Nikita Rayapareddy-21

**Twitter Sentiment Analysis**

**Increment 1**

**Dataset**

Twitter Developer API’s have been a great source of huge data set. We have taken into consideration of streaming API using Python Tweepy API to stream the data.

https://github.com/charantej224/Project_Big_Data_programming/tree/master/dataset

**Detail design of Features**

1.**Data Mining:** 

We have used Python Tweepy API to mine the data with filters involving politics. The data mining has held records of about 0.2 Million tweets.

2.**Data Cleaning:**

We have used Python inbuilt API to format the response from the raw format to in understandable format and comma separated values.

3.**Sentiment Analysis:** Map-Reduce

We have used about 2.5K records as a map to understand the result density of being positive, negative & neutral.

**Analysis**

**Data Mining:**

Tweepy application interface framework is a handy library that enables the twitter streaming seamless. API facilitates authentication, authorization, seamless connection, session maintenance, validating incoming messages and understanding retweets. 

**Sentiment Analysis:**

Sentiment analysis is the automated process that uses AI to identify positive, negative and neutral opinions from text. Sentiment analysis is widely used for getting insights from social media comments, survey responses, and product reviews, and making data-driven decisions.
Scope of this iteration 1 limits to the static sentiment analysis, each of the word has been rated with a degree of nature being exhibited by the person, so this will mean that a steam of words would eventually be rated with a person.

**Map Reduce Framework:**

    
A java based Map Reduce framework has been employed to perform the analysis required for the sentiment analysis. 

MapReduce helps to execute task at the distributed process and hence processing makes it faster and then works around huge amount of data. 

MapReduce program is composed of two steps 

1.**Mapping **

At this step, mapper would map the whole sentence into sentiment analysis module whereby analysis is carried to understand the sentiment of the statement. 

2.**Reducer**

At this step, reducer would reduce the similar tweets and sum-up the total to get the aggregate results. 

3.**Distributed Cache:**

Distributed Cache is about taking reference from hadoop file system. We can also consider this from local file system. Reference should be placed in HDFS system in distributed cache. In our case, we have 2500 type of words which would have graded category as neutral, negative, positive, highly negative & highly positive.

**Goal** 

In this project we are doing sentiment analysis on twitter data. For this we want to not only implement sentiment analysis on the tweets but also our goal is to detect fake tweets on the twitter data and also be able to do the detection on live tweets.

**Design**

To implement this we are using the following Frameworks in our project.

1.Python

2.Stream API

3.Tweepy

4.Java

5.Hadoop HDFS

6.Mapreduce
	
The design for our project implementation is we first use python, Tweepy and Stream  API to Collect the tweets for this we had collected all the tweets on the topic of “Trump impeachment”, “Politics” and then we Load the data into Hadoop HDFS and analyse if a tweet is either positive or negative.


**Implementation** 
	
The following are the phases that take place in the implementation of our project. 

**Data Mining** :

In this phase we are doing Data Streaming and Data Formatting.

![](https://github.com/charantej224/Project_Big_Data_programming/blob/master/images/DataExtraction/DataCleaning_1.png)


**Data Streaming :**

First during the data streaming phase we collected 40MB of tweets using Python and tweepy API to extract tweets on the topic of “Trump Impeachment”  and “Politics” we had extracted around 200 Thousand in total and used it as our data to do sentiment analysis on it.

![](https://github.com/charantej224/Project_Big_Data_programming/blob/master/images/DataExtraction/DataCleaning_2.png)

**Data Formatting :**

Data formatting is performed by using python code which does basic data formatting like removing type spaces, non-printable characters,blank spaces to use the formatted data to run our queries.

![](https://github.com/charantej224/Project_Big_Data_programming/blob/master/images/DataExtraction/DataCleaning_3.png)

![](https://github.com/charantej224/Project_Big_Data_programming/blob/master/images/DataExtraction/DataCleaning_4.png)
	
**Static Sentiment Analysis :**

Sentiment analysis is the measure of positive, negative, neutral thoughts about a particular topic.We perform sentiment analysis using map-reduce code. Each word is given a degree of intensity and ultimately a score is given. It is called static analysis as the overall context of the topic is not analysed.

**Main Class -** 

![](https://github.com/charantej224/Project_Big_Data_programming/blob/master/images/Map_Reduce/Screen%20Shot%202019-10-27%20at%201.54.16%20PM.png)

**Mapper -**

![](https://github.com/charantej224/Project_Big_Data_programming/blob/master/images/Map_Reduce/Screen%20Shot%202019-10-27%20at%201.54.25%20PM.png)

**Reducer -**

![](https://github.com/charantej224/Project_Big_Data_programming/blob/master/images/Map_Reduce/Screen%20Shot%202019-10-27%20at%201.54.32%20PM.png)

**Reference File :**

The reference file contains the score for each word. Based on this score is assigned to each word in the tweet.

**Preliminary Results**

**Results generated:**

https://github.com/charantej224/Project_Big_Data_programming/blob/master/dataset/part-r-00000
           
**Output Analysis:**

The output is formatted tweets with the sentiment score.

**Sample Output with Score**

**Case 1:** In the tweet below the person who tweeted is not giving either a positive or a negative opinion. The words Let’s see depict that he wants to wait for the result. Hence it is a neutral opinion and has the score 0. It has been rightly evaluated.
          
 **Neutral :**

#FloridaGirl #BlueWave",2019-10-24 19:51:26,Twitter Web App,"RT @BJS_quire: Let's all see this for what it is.    0
         
**Case 2:**  Tweet below shows that some republicans stood in support of Trump.The words showing up for depict a positive sign. Providing support indicates positiveness but it is an average opinion thus it has been given the score as 2.
           
**Positive :**

TRUMP 2020",2019-10-25 01:37:51,Twitter for Android,"RT @CallingBSonU: People applauded Matt Gaetz &amp; 30 Republicans for finally showing up for President Trump.    2

**Case 3:** Case below represents an extreme negative opinion. Trump is being compared to Hitler who has a very bad reputation among the world. The word dead depicts extreme hatred.Therefore a score of -5 is justified.

**Negative :**
           
Twitter for Android,"RT @KillerTigger: Within the next 50 years, the Trump   family name will be as dead as the Hitler family name. His descendants will   abandon t…",,,    -5

**Case 4:** Highly Negative tweet:

This tweet has mentioned about trump mentioned about possible lies and threats of violence. This tweet has mentioned very negatively about trump. Keywords like “assault, threats of violence, cruelty, absolute, manipulation” adds to the negative sense. 
    
#ImpeachTrump #RESIST",2019-10-24 19:16:36,Twitter for iPhone,"RT @didikins4life: “Trump’s lies,his assault on reality,his threats of violence, his cruelty,his demand of absolute loyalty,his manipulatio…",,,    -6


**Testing -**
	
As we have already mentioned previously, we have done the testing on the topics of “Trump Impeachment” and also “Politics” and then on the data collected and used data formatting  to format and clean the date and un Hadoop HDFS to assign a score for the tweets. After the testing phase is done we get the following output.

**Deployment -**
		
We use Maven to generate the JAR file which runs on the single node server of local cluster. Deployed the files in hadoop HDFS File system to implement the required task.

**Project Management-**

Implementation status report:
    
1.Data Extraction

2.Data Cleaning

3.MapReduce Framework

4.Static Sentiment Analysis

5.Analytics

6.Sentiment Analysis with Machine Learning Library

7.Real time Streaming

8.Fake news detection

9.Performance with Data increase.
    
1.**Work completed:**
 
Data Extraction

Data Cleaning

Static Sentiment Analysis

2.**Description**
 
Data Extraction

Data Cleaning

MapReduce Framework

Static Sentiment Analysis
 
3.**Responsibility (Task, Person) & Contributions(members/percentages)**
 
**Data Extraction**

1.Analysing Streaming API and Twitter Developer Access - Charan (70%) & Prudhvi (30%)

2.Data Streaming Code with Tweepy - Charan (70%) & Prudhvi (30%)

3.Documentation: Prudhvi (100%)
 
**Data Cleaning**

1.Data Cleaning code with Python Framework - Prudhvi(20 %) & Nikitha( 80%)

2.Data reformatting to be a CSV separated file from the raw stream - Charan (20 %) & Nikitha (80%)

3.Documentation: Nikitha(100%)
 
**Static Sentiment Analysis**

1.Algorithm Analysis & Design - Charan(40%), Prudhvi(30%) & Nikitha(30%)

2.Algorithm code & pattern matching - Charan (20%), Prudhvi (40%) & Nikitha(40%)

3.Documentation - Charan (100%)
 
**MapReduce Framework**

1.Design for Mapper, Reducer, Main & Distributed Cache - Charan (50%), Prudhvi (25%) & Nikitha (25%)

2.Coding for Mapper - Charan (50%) & Nikitha (50%)

3.Coding for Reducer - Nikitha (50%) & Prudhvi (50%)

4.Coding for Distributed Cache - Charan (60%), Nikitha(20%), Prudhvi (20%)

5.Documentation - Nikitha (50%) & Prudhvi (50%)
 
**Work to be completed**
 
**Analytics :**

Load Sentiment Analysis Data into HIVE and look for metrics associated with the data.

**Sentiment Analysis with Machine Learning Library**

Sentiment Analysis using machine learning techniques to understand the differences with context aware analysis.

**Real time Streaming**

Apply for real time streaming techniques possible with Apache Spark and use the sentiment analysis with this data.

**Fake news detection**

Possibility of Fake news detection with latest machine learning libraries.

**Performance with Data increase.**

Analyse the performance and visualize the improvement in efficiency and processing time.

**Issues/Concerns**
 
1.Limitations with basic developer access will limit the ability of streaming seamlessly. 

2.Static Sentiment Analysis covered at this phase of the project doesn’t cover context aware analysis in machine learning.
 
3.Demonstration of the project is performed at local machine with a single node server. 

4.Streaming is not considered in this phase and will be attempted as future work.

**References:**

1.http://docs.tweepy.org/en/v3.5.0/streaming_how_to.html

2.https://acadgild.com/blog/mapreduce-use-case-sentiment-analysis-twitter-data

3.https://hadoop.apache.org/docs/r1.2.1/hdfs_design.html

4.https://monkeylearn.com/sentiment-analysis/

5.https://en.wikipedia.org/wiki/MapReduce

6.https://hadoop.apache.org/docs/r1.0.4/api/org/apache/hadoop/filecache/DistributedCache.html

7.https://hadoop.apache.org/docs/r1.0.4/api/org/apache/hadoop/filecache/DistributedCache.html



