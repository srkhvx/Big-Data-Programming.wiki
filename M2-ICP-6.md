# Big Data Prgramming Hadoop/Pyspark
## GraphFrames and GraphX
### Introduction
This ICP is the continuation of the ICP-12 of GraphFrame.
In this lab we extended our functionalities and implemented some complex algorithms using GraphFrame.

### Tasks
The tasks to perform in this lab are as follows.

### 1. Import the dataset as a csv file and create dataframes directly on import than create graph out of the data frame created.

### To load the csv files in the data frame use the following command.
df_station = sqlContext.read.csv("Datasets/201508_station_Data.csv", inferSchema = False, header = True)
df_trip = sqlContext.read.csv("Datasets/201508_trip_data.csv", inferSchema = False, header = True)

![](https://user-images.githubusercontent.com/47011583/69834285-18e1b800-11ff-11ea-98b0-404eb32091fc.JPG)

To make a graphframe for the above made dataframes use the following command.

g = GraphFrame(df_station, df_trip)

![](https://user-images.githubusercontent.com/47011583/69834287-197a4e80-11ff-11ea-887e-5bfa0657a814.JPG)

### Different Graphframes functions
## 1
![](https://user-images.githubusercontent.com/47011583/69834268-18492180-11ff-11ea-984c-13325db53156.JPG)
## 2
![](https://user-images.githubusercontent.com/47011583/69834267-17b08b00-11ff-11ea-9b5f-11ad5cb90b0a.JPG)
## 3
![](https://user-images.githubusercontent.com/47011583/69834266-17b08b00-11ff-11ea-850f-238d77969093.JPG)


2. Triangle Count

To use the Triangle Count algorithm use the following command.

result = g1.triangleCount()
![](https://user-images.githubusercontent.com/47011583/69834269-18492180-11ff-11ea-9937-2cdab808dbd9.JPG)

Results:
![](https://user-images.githubusercontent.com/47011583/69834270-18492180-11ff-11ea-9b53-604109e19acc.JPG)

3. Find Shortest Paths w.r.t. Landmarks

In order to use this algorithm make sure that all data type of 'id', 'src' and 'dst' are string type.

temp1 = df_station.withColumn("id", col("id").cast("string"))

![](https://user-images.githubusercontent.com/47011583/69834271-18492180-11ff-11ea-8c1b-044cb875ff6b.JPG)

![](https://user-images.githubusercontent.com/47011583/69834273-18492180-11ff-11ea-921e-0ccfec6baf99.JPG)

Result:
![](https://user-images.githubusercontent.com/47011583/69834274-18492180-11ff-11ea-80fa-69a50d69df1a.JPG)


4. Apply Page Rank algorithm on the dataset.

Use the following command for Page Rank.
![](https://user-images.githubusercontent.com/47011583/69834277-18492180-11ff-11ea-8b63-61051c89f1f5.JPG)

result = g.pageRank(resetProbability=0.15,tol=0.01)

![](https://user-images.githubusercontent.com/47011583/69834276-18492180-11ff-11ea-8cd4-62c8ef4fa4ce.JPG)

Page rank gives us a graphframe.

![](https://user-images.githubusercontent.com/47011583/69834278-18e1b800-11ff-11ea-8f85-2f24ac93675d.JPG)

5. Save graphs generated to a file.

In order to save the graphframes we have to save the vertices and edges seperately.

g3.edges.write.parquet('saved_vertices')

g3.edges.write.parquet('saved_edges')

![](https://user-images.githubusercontent.com/47011583/69834289-197a4e80-11ff-11ea-98c7-a6884d52fac0.JPG)

Results:
![](https://user-images.githubusercontent.com/47011583/69834288-197a4e80-11ff-11ea-96bd-dd8cac42e252.JPG)


Bonuse Questions
1. Apply Label Propagation Algorithm
![](https://user-images.githubusercontent.com/47011583/69834280-18e1b800-11ff-11ea-8cb2-c437b0923d02.JPG)

Use the following command for label propagation.
result = g.labelPropagation(maxIter=20)
![](https://user-images.githubusercontent.com/47011583/69834279-18e1b800-11ff-11ea-8f40-226d30f92eed.JPG)

Result:
![](https://user-images.githubusercontent.com/47011583/69834281-18e1b800-11ff-11ea-8455-7a9782b623fa.JPG)

2. Apply BFS algorithm
![](https://user-images.githubusercontent.com/47011583/69834282-18e1b800-11ff-11ea-99d2-5739d21ae61b.JPG)

Result:
![](https://user-images.githubusercontent.com/47011583/69834283-18e1b800-11ff-11ea-8ce1-bf58ad5f206a.JPG)