# **Big Data Programming Hadoop/Pyspark**

## **Introduction**

Today we were supposed to do processing on a continuous input of data on run time.
There is two type of streaming.
### 1) Text File streaming
### 2) Server streaming.
Both of these streaming helps to acquire and process the data quickly. Spark/Pyspark is used to stream real-time data. 

## **Tasks**

1. In this ICP we had two tasks. The first task was to make to do the processing through textfile stream. The code will take one input file and makes the random copies of it and at the same time it will run the word count problem on each file.

2. In the second task we had to make a server and send a text file through the server and perform the word count operation on it.

3. In the bonus question we had to count the characters of the file through socket streaming.

### **First Task**

Create a code that will take an input text file and generate the random copies of it and save it in a folder called log.

_**sc = SparkContext(appName="PysparkStreaming")**_

_**lines = ssc.textFileStream('log')**_

![](https://user-images.githubusercontent.com/44099157/68603932-f0bc3000-046e-11ea-9634-ee1052ed6161.JPG)

At the same time run the textfile stream code and give the path of the log folder. It will give the following output.

![](https://user-images.githubusercontent.com/44099157/68603931-f0bc3000-046e-11ea-8902-749917106a18.JPG)


## **Second Task**

Install the netcat for making the server. After installing it give its path in the environment variable to run it in the command prompt. Use the following code to make the socket stream.

_**lines = ssc.socketTextStream("localhost", 9999)**_

run the following command on command prompt to run the server and send the file through it.

![](https://user-images.githubusercontent.com/44099157/68605167-91abea80-0471-11ea-96fd-13db8ecc67fb.JPG)

Run the socket stream code and it will give the following output.

![](https://user-images.githubusercontent.com/44099157/68605406-f6ffdb80-0471-11ea-9992-fda726f4841d.JPG)

For counting the number for words use the following code.

_**counts = lines.flatMap(lambda line: line.split(" ")).map(lambda x: (x, 1)).reduceByKey(lambda a, b: a + b)**_

3. Bonus Question

Run the above code with the same text file but now in this case we have to count the characters.

Use the following piece of code.

_**count_a = lines.flatMap(lambda x: x).map(lambda x: (x,1)).reduceByKey(lambda a,b: a+b )**_

The output will be as follows.

![](https://user-images.githubusercontent.com/44099157/68603928-f0bc3000-046e-11ea-9eb4-d1f4fe6e8933.JPG)
