**Team - 5**

Charan Tej Thota-26

Prudhvi Reddy Malkapuram-18

Sai Bhavani Nikita Rayapareddy-21

**Twitter Sentiment Analysis**

**Increment 1**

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

**Input:**

The input is the 2,00000 tweets about Trump Impeachment.

**Output:**

The output is formatted tweets with the sentiment score.

**Sample Output with Score.**

**Neutral :**

#FloridaGirl #BlueWave",2019-10-24 19:51:26,Twitter Web App,"RT @BJS_quire: Let's all see this for what it is.	0

**Positive :**

TRUMP 2020",2019-10-25 01:37:51,Twitter for Android,"RT @CallingBSonU: People applauded Matt Gaetz &amp; 30 Republicans for finally showing up for President Trump.	2

**Negative :**

#WeWillNeverForget #2A KAG Resist the resisters.",2019-10-24 19:54:49,Twitter for Android,CNN plays fast and loose with the facts.,,,	-3

**Testing -**
	
As we have already mentioned previously, we have done the testing on the topics of “Trump Impeachment” and also “Politics” and then on the data collected and used data formatting  to format and clean the date and un Hadoop HDFS to assign a score for the tweets. After the testing phase is done we get the following output.

**Deployment -**
		
We use Maven to generate the JAR file which runs on the single node server of local cluster. Deployed the files in hadoop HDFS File system to implement the required task.

**Contributions**

**References**