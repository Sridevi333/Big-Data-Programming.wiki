<h1 align="center">Lab Assignment 3</h1>
<b><h4>Introduction:</h4></b>
<p>The main core concept for executing the Lab 2 Assignment is to implement the MapReduce Algorithm for finding Facebook common friends problem and run the MapReduce job on Apache Spark. And also, to implement the Spark Data frames and including intuitive queries like pattern recognition, topic discussion, most important terms etc</p>
<b><h4>Objectives:</h4></b>
<p>To code for the 2 questions by implementing the below concepts.</p>
<br>
<ol>
<li>Map reduce Algorithm for Facebook common friend’s problem </li>
<li>Apache Spark </li>
<li>Labels extraction</li>
<li>Spark Data frames</li>
<li>Datasets -queries </li>	
</ol>
<b><h4>Approaches /Methods:</h4></b>
<p>Apache Spark </p>
<b><h4>Workflow &Datasets/Parameters and Evaluation:</h4></b>
<p>The below each question will follow different approaches to solve. Coding is done to perform the evaluation of each individual snippet to execute the datasets which are provided as the input parameters.
</p>
<b><h4>Question 1:</h4></b>
<img src="https://github.com/PragathiThammaneni/Bigdata-Programming--Hadoop-Spark/blob/master/Lab%203/Documentation/Question%201.PNG">
<br>
<b><h4>Solution:</h4></b>
<p>For solving the below question a map reduce algorithm is used to find out the face book common friend problem. Below is the sample use case for implementing the Map reduce.
</p>
<b><h4>Use Case Diagram:</h4></b>
<img src="https://github.com/PragathiThammaneni/Bigdata-Programming--Hadoop-Spark/blob/master/Lab%201/Documentation/Mapreduce%20use%20case.png">
<p>Below is the screen shot for the Map Reduce Algorithm </p>
<img src="https://github.com/PragathiThammaneni/Bigdata-Programming--Hadoop-Spark/blob/master/Lab%203/Documentation/CommonFriends.png">
<b><h4>Output Screenshot:</h4></b>
<img src="https://github.com/PragathiThammaneni/Bigdata-Programming--Hadoop-Spark/blob/master/Lab%203/Documentation/output.png">
<b><h4>Question 2:</h4></b>
<img src="https://github.com/PragathiThammaneni/Bigdata-Programming--Hadoop-Spark/blob/master/Lab%203/Documentation/Question%202.PNG">
<br>
<b><h4>Solution:</h4></b>
<b><h4>Queries Implemented:</h4></b>
<ol>
<li>Creation of Spark Data Frame using FIFA World Cup</li>
<li>Queries regarding pattern recognition, topic discussion and most important terms has been performed.</li>
<li>Performed queries using Spark RDD’s and Spark Data Frames</li>	
</ol>
<p>Please refer the source code folder for the queries description</p>
<b><h4>StructType:</h4></b>
<img src="https://github.com/PragathiThammaneni/Bigdata-Programming--Hadoop-Spark/blob/master/Lab%203/Documentation/a_CreatingDataFrame_StructType.png">
<b><h4>10 intuitive queries:</h4></b>
<b><h4>Query 1:Count of teams that reached different levels(stages) of the game</h4></b>
<img src="https://github.com/PragathiThammaneni/Bigdata-Programming--Hadoop-Spark/blob/master/Lab%203/Documentation/b_query1.png">
<b><h4>Query 2:Filtering the Home teams that scored goals >=3 and <=10</h4></b>
<img src="https://github.com/PragathiThammaneni/Bigdata-Programming--Hadoop-Spark/blob/master/Lab%203/Documentation/b_query2.png">
<b><h4>Query 3:Correlated subquery for finding attendance and max_attendance for a stadium</h4></b>
<img src="https://github.com/PragathiThammaneni/Bigdata-Programming--Hadoop-Spark/blob/master/Lab%203/Documentation/b_query3.png">
<b><h4>Query 4:Left outer join query</h4></b>
<img src="https://github.com/PragathiThammaneni/Bigdata-Programming--Hadoop-Spark/blob/master/Lab%203/Documentation/b_query4.png">
<b><h4>Query 5:Pattern recognization query for team that reached Finals</h4></b>
<img src="https://github.com/PragathiThammaneni/Bigdata-Programming--Hadoop-Spark/blob/master/Lab%203/Documentation/b_query5.png">
<b><h4>Query 6:Average goals scored by a team</h4></b>
<img src="https://github.com/PragathiThammaneni/Bigdata-Programming--Hadoop-Spark/blob/master/Lab%203/Documentation/b_query6.png">
<b><h4>Query 7:Count of rows after performing UNION ALL operation</h4></b>
<img src="https://github.com/PragathiThammaneni/Bigdata-Programming--Hadoop-Spark/blob/master/Lab%203/Documentation/b_query7.png">
<b><h4>Query 8:Number of times a country scores goals greater than or equal to 4</h4></b>
<img src="https://github.com/PragathiThammaneni/Bigdata-Programming--Hadoop-Spark/blob/master/Lab%203/Documentation/B_query8.png">
<b><h4>Query 9:Number of maximum number of goals scored by a country between years 2000 nd 2010</h4></b>
<img src="https://github.com/PragathiThammaneni/Bigdata-Programming--Hadoop-Spark/blob/master/Lab%203/Documentation/b_query9.png">
<b><h4>Query 10:Total number of goals scored by a country</h4></b>
<img src="https://github.com/PragathiThammaneni/Bigdata-Programming--Hadoop-Spark/blob/master/Lab%203/Documentation/b_query10.png">
<b><h4>Spark RDD’s: Apply the schema to the RDD:</h4></b>
<img src="https://github.com/PragathiThammaneni/Bigdata-Programming--Hadoop-Spark/blob/master/Lab%203/Documentation/c_Dataframecreation_RDD.png">
<b><h4>Query 1:Filtering the Home teams that scored goals >=3 and <=10</h4></b>
<img src="https://github.com/PragathiThammaneni/Bigdata-Programming--Hadoop-Spark/blob/master/Lab%203/Documentation/c_query1.png">
<b><h4>Query 2:Correlated subquery for finding attendance and max_attendance for a stadium</h4></b>
<img src="https://github.com/PragathiThammaneni/Bigdata-Programming--Hadoop-Spark/blob/master/Lab%203/Documentation/c_query2.png">
<b><h4>Query 3:Pattern recognization query for team that reached Finals</h4></b>
<img src="https://github.com/PragathiThammaneni/Bigdata-Programming--Hadoop-Spark/blob/master/Lab%203/Documentation/c_query3.png">
<b><h4>Query 4:Average goals scored by a team with RDD</h4></b>
<img src="https://github.com/PragathiThammaneni/Bigdata-Programming--Hadoop-Spark/blob/master/Lab%203/Documentation/c_query4.png">
<b><h4>Query 5:Number of times a country scores goals greater than or equal to 4 with RDD</h4></b>
<img src="https://github.com/PragathiThammaneni/Bigdata-Programming--Hadoop-Spark/blob/master/Lab%203/Documentation/C_query5.png">
<b><h4>Comparison between Spark RDD’s and the data frames:</h4></b>
<img src="https://github.com/PragathiThammaneni/Bigdata-Programming--Hadoop-Spark/blob/master/Lab%203/Documentation/Comparison.PNG">
<p>RDDs of Apache spark offers low-level functionality and control. Whereas datasets offer higher functionality. While data frame offers high-level domain-specific operations, saves space and executes at high speed. Therefore, it increases the efficiency of the system.</p>
<b><h4>Conclusion:</h4></b>
As stated the above workflow with certain set of parameters is followed in solving the execution by implementing the core and basic concepts of Apache Spark.<br>
<a href="https://github.com/PragathiThammaneni/Bigdata-Programming--Hadoop-Spark/tree/master/Lab%203">Source code link</a><br>
<a href="https://youtu.be/31C5DO0zQSE">Video link</a> <br>
<a href="https://github.com/PragathiThammaneni/Bigdata-Programming--Hadoop-Spark/blob/master/Lab%203/Documentation/Lab%203%20Assignemnt.pdf">Documentation link</a> <br>